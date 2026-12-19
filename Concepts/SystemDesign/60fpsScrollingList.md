# 60fps scrolling list in iOS

Let's build this completely. A 60fps scrolling list sounds like a UI problem. It isn't — it's a **systems problem**. Every dropped frame on a transaction list is caused by work that shouldn't be on the main thread, images that aren't decoded before they're needed, or cells that block layout with dynamic sizing. The fix requires designing every layer correctly.

---

## Phase 1 — Clarifying Questions

- How many transactions are in the list — 50, 500, or 50,000?
- What image types — merchant logos only (small, square), or also cheque images (large, full-width)?
- Are merchant logos served from a CDN with consistent URLs, or bank-generated signed URLs that expire?
- Must images display offline — cached only, or placeholder if not cached?
- What's the target device — iPhone 15 Pro, or must we support iPhone XS from 2018?
- Are transactions grouped by date with section headers — affects layout complexity?
- Must we support Dynamic Type — does the cell height change with font size preference?
- Is there a privacy mode where amounts are hidden — affects how we handle cell reuse?

---

## Phase 2 — Why 60fps Is Hard: The Frame Budget

Before any architecture, establish the constraint. This is what the interviewer wants to hear first:

**On a 60Hz display, iOS redraws the screen every 16.67 milliseconds.** On a 120Hz ProMotion display, it's every 8.33ms. Every operation that runs on the main thread during a scroll consumes part of this budget. When the budget is exceeded, a frame is dropped — the user sees a stutter.

The main thread budget breakdown for one frame:
- Layout calculation: ~2ms (fixed height cells help enormously)
- Rendering/compositing: ~4ms
- Your code (cell configuration, image assignment): must fit in remaining ~10ms

**What causes frame drops on a transaction list:**
- Decoding a JPEG on the main thread: 3–15ms per image → instant drop
- Loading from disk on the main thread: 5–50ms depending on file size
- Dynamic cell height requiring layout passes: 2–8ms per cell
- Creating new `UIImage` from data synchronously: blocks main thread
- `NSCache` miss requiring a network fetch inline: unpredictable block

---

## Phase 3 — The Image Pipeline Architecture

The pipeline has four tiers. The main thread only ever touches Tier 1. Everything else happens on background actors:

---

## Phase 4 — NSCache + Disk Tiering: The Full Implementation

```swift
// The complete image cache — two tiers, thread-safe
actor ImageCache {

    // Tier 1: Memory — pre-decoded CGImages
    // NSCache auto-evicts under memory pressure
    // Key: canonical image URL string
    private let memoryCache: NSCache<NSString, UIImage> = {
        let cache = NSCache<NSString, UIImage>()
        cache.countLimit = 100           // max 100 images
        cache.totalCostLimit = 50 * 1024 * 1024  // 50MB
        return cache
    }()

    // Tier 2: Disk — compressed JPEG files
    private let diskCacheURL: URL = {
        let caches = FileManager.default.urls(
            for: .cachesDirectory, in: .userDomainMask
        )[0]
        let dir = caches.appendingPathComponent("ImageCache")
        try? FileManager.default.createDirectory(
            at: dir, withIntermediateDirectories: true
        )
        return dir
    }()

    private let diskCapacity = 50 * 1024 * 1024  // 50MB
    private var diskUsage: Int = 0

    // In-flight requests — prevents duplicate network calls
    // for the same URL requested simultaneously
    private var inFlightTasks: [String: Task<UIImage?, Never>] = [:]

    // MARK: — Main entry point

    func image(for url: URL) async -> UIImage? {
        let key = url.absoluteString

        // Tier 1: Memory hit — instant, no async needed
        if let cached = memoryCache.object(forKey: key as NSString) {
            return cached
        }

        // Deduplicate concurrent requests for same URL
        if let existing = inFlightTasks[key] {
            return await existing.value
        }

        let task = Task<UIImage?, Never> {
            defer { inFlightTasks.removeValue(forKey: key) }
            return await loadImage(url: url, key: key)
        }
        inFlightTasks[key] = task
        return await task.value
    }

    private func loadImage(url: URL, key: String) async -> UIImage? {
        // Tier 2: Disk cache
        if let diskImage = await loadFromDisk(key: key) {
            // Promote to memory cache
            let cost = diskImage.pngData()?.count ?? 0
            memoryCache.setObject(diskImage, forKey: key as NSString, cost: cost)
            return diskImage
        }

        // Tier 3: Network fetch
        guard let image = await downloadImage(from: url) else {
            return nil
        }

        // Write to both tiers
        await writeToDisk(image: image, key: key)
        let cost = image.pngData()?.count ?? 0
        memoryCache.setObject(image, forKey: key as NSString, cost: cost)
        return image
    }

    // MARK: — Disk operations (all off main thread via actor)

    private func loadFromDisk(key: String) async -> UIImage? {
        let fileURL = diskFileURL(for: key)
        guard FileManager.default.fileExists(atPath: fileURL.path),
              let data = try? Data(contentsOf: fileURL)
        else { return nil }

        // Update access time for LRU eviction
        try? FileManager.default.setAttributes(
            [.modificationDate: Date()],
            ofItemAtPath: fileURL.path
        )

        // Decode off main thread
        return await decodeImage(from: data)
    }

    private func writeToDisk(image: UIImage, key: String) async {
        guard let data = image.jpegData(compressionQuality: 0.85) else { return }
        let fileURL = diskFileURL(for: key)
        try? data.write(to: fileURL)
        diskUsage += data.count
        await evictIfNeeded()
    }

    private func evictIfNeeded() async {
        guard diskUsage > diskCapacity else { return }

        // LRU eviction — remove least recently accessed files
        let cacheDir = diskCacheURL
        guard let files = try? FileManager.default.contentsOfDirectory(
            at: cacheDir,
            includingPropertiesForKeys: [.contentModificationDateKey, .fileSizeKey]
        ) else { return }

        let sorted = files.sorted { a, b in
            let dateA = (try? a.resourceValues(forKeys: [.contentModificationDateKey]))?.contentModificationDate ?? .distantPast
            let dateB = (try? b.resourceValues(forKeys: [.contentModificationDateKey]))?.contentModificationDate ?? .distantPast
            return dateA < dateB  // oldest first
        }

        for file in sorted {
            let size = (try? file.resourceValues(forKeys: [.fileSizeKey]))?.fileSize ?? 0
            try? FileManager.default.removeItem(at: file)
            diskUsage -= size
            if diskUsage < diskCapacity * 3 / 4 { break }
        }
    }

    // MARK: — Network + decode

    private func downloadImage(from url: URL) async -> UIImage? {
        guard let (data, response) = try? await URLSession.shared.data(from: url),
              (response as? HTTPURLResponse)?.statusCode == 200
        else { return nil }

        return await decodeImage(from: data)
    }

    // The critical function — force-decodes on background thread
    // Eliminates the main thread decode stutter
    private func decodeImage(from data: Data) async -> UIImage? {
        return await Task.detached(priority: .utility) {
            guard let image = UIImage(data: data) else { return nil }

            // Force decompress — draw into a bitmap context
            // After this, the pixel buffer is ready in memory
            // Assigning to UIImageView will not trigger decode
            let renderer = UIGraphicsImageRenderer(size: image.size)
            return renderer.image { _ in
                image.draw(at: .zero)
            }
        }.value
    }

    // Stable file URL for a cache key
    private func diskFileURL(for key: String) -> URL {
        // Hash the URL to get a safe filename
        let hash = key.data(using: .utf8)
            .map { SHA256.hash(data: $0) }
            .map { $0.compactMap { String(format: "%02x", $0) }.joined() }
            ?? key.replacingOccurrences(of: "/", with: "_")

        return diskCacheURL.appendingPathComponent(hash)
    }

    // Explicit invalidation — called on logout
    func clearAll() {
        memoryCache.removeAllObjects()
        try? FileManager.default.removeItem(at: diskCacheURL)
        diskUsage = 0
    }
}
```

---

## Phase 5 — Cancellation on Cell Reuse: The Critical Correctness Problem

This is the bug that causes **wrong images to appear in cells** — a merchant logo from cell 3 briefly flashes in cell 47 as the user scrolls fast. It happens when the image task from a reused cell completes after the cell has been configured for a new transaction.

```swift
// The transaction cell — handles its own image lifecycle
struct TransactionRowView: View {
    let transaction: Transaction
    @State private var logoImage: UIImage? = nil
    @State private var imageTask: Task<Void, Never>? = nil

    var body: some View {
        HStack(spacing: 12) {
            // Merchant logo — 40×40, rounded
            Group {
                if let image = logoImage {
                    Image(uiImage: image)
                        .resizable()
                        .scaledToFill()
                } else {
                    // Placeholder — letter avatar while loading
                    MerchantInitialView(name: transaction.merchantName)
                }
            }
            .frame(width: 40, height: 40)
            .clipShape(RoundedRectangle(cornerRadius: 8))

            VStack(alignment: .leading, spacing: 2) {
                Text(transaction.merchantName)
                    .font(.subheadline.weight(.medium))
                Text(transaction.formattedDate)
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
            Spacer()
            Text(transaction.formattedAmount)
                .font(.subheadline.weight(.medium))
                .foregroundStyle(transaction.isDebit ? .primary : .green)
        }
        .padding(.vertical, 8)
        // Load image when cell appears
        .onAppear {
            loadLogo()
        }
        // CRITICAL: cancel when cell scrolls off screen
        // Without this: wrong image appears in reused cells
        .onDisappear {
            cancelLoad()
        }
        // Also cancel and reload when transaction changes
        // (cell reuse with new transaction)
        .onChange(of: transaction.id) { _ in
            cancelLoad()
            logoImage = nil
            loadLogo()
        }
    }

    private func loadLogo() {
        guard let url = transaction.merchantLogoURL else { return }

        imageTask = Task {
            let image = await ImageCache.shared.image(for: url)

            // Check cancellation before touching UI state
            guard !Task.isCancelled else { return }

            // Check this task is still relevant
            // (transaction may have changed during async gap)
            guard task_url == transaction.merchantLogoURL else { return }

            await MainActor.run {
                withAnimation(.easeIn(duration: 0.15)) {
                    self.logoImage = image
                }
            }
        }
    }

    private func cancelLoad() {
        imageTask?.cancel()
        imageTask = nil
    }
}
```

**Why `onChange(of: transaction.id)` matters:**

In a `LazyVStack`, cells are recycled as you scroll. When a cell that was showing "Tesco" scrolls off and comes back configured with "Amazon", SwiftUI reuses the same view. Without the `onChange` handler, the Tesco image task may still be in-flight and deliver the Tesco logo into a cell now configured for Amazon. The `onChange` cancels the old task and starts a new one for the correct merchant.

---

## Phase 6 — Prefetching: Loading Images Before Cells Are Visible

Prefetching is how you eliminate the skeleton-to-image pop on cells that are about to scroll into view. The goal: by the time a cell becomes visible, its image is already in the memory cache.

```swift
// SwiftUI equivalent of UITableViewDataSourcePrefetching
struct TransactionListView: View {
    @State private var transactions: [Transaction]
    private let prefetchWindow = 5  // prefetch 5 rows ahead

    var body: some View {
        ScrollView {
            LazyVStack(spacing: 0) {
                ForEach(Array(transactions.enumerated()), id: \.element.id) { index, transaction in
                    TransactionRowView(transaction: transaction)
                        .onAppear {
                            // When row at index N appears,
                            // prefetch images for rows N+1 to N+prefetchWindow
                            prefetchImages(around: index)
                        }
                }
            }
        }
    }

    private func prefetchImages(around index: Int) {
        let endIndex = min(index + prefetchWindow, transactions.count - 1)
        let startIndex = max(0, index - 2)  // also warm up above

        for i in startIndex...endIndex {
            guard let url = transactions[i].merchantLogoURL else { continue }

            Task(priority: .background) {
                // This populates the cache tiers
                // The actual cell load will be a cache hit
                _ = await ImageCache.shared.image(for: url)
            }
        }
    }
}

// For UIKit list — the native prefetch API
extension TransactionListViewController: UITableViewDataSourcePrefetching {

    func tableView(
        _ tableView: UITableView,
        prefetchRowsAt indexPaths: [IndexPath]
    ) {
        for indexPath in indexPaths {
            let transaction = transactions[indexPath.row]
            guard let url = transaction.merchantLogoURL else { continue }

            Task(priority: .background) {
                _ = await ImageCache.shared.image(for: url)
            }
        }
    }

    // When prefetch is cancelled — user scrolled back
    // Cancel the in-flight prefetch to save bandwidth
    func tableView(
        _ tableView: UITableView,
        cancelPrefetchingForRowsAt indexPaths: [IndexPath]
    ) {
        for indexPath in indexPaths {
            let transaction = transactions[indexPath.row]
            guard let url = transaction.merchantLogoURL else { continue }
            ImageCache.shared.cancelPrefetch(for: url)
        }
    }
}
```

---

## Phase 7 — Lazy Decoding Off the Main Thread: The Detail That Matters

Most engineers think `UIImage(data:)` decodes immediately. It doesn't. iOS uses **lazy decoding** — the actual JPEG-to-pixel-buffer conversion happens the first time the image is drawn. If that's in `cellForRowAt` when you assign to `imageView.image`, the decode happens on the main thread mid-scroll. This is the invisible frame drop that's very hard to diagnose without Instruments.

The fix is **force decoding** before promoting to the memory cache:

```swift
// This is the function that eliminates the lazy-decode stutter
// Must be called on a background thread
func forceDecodeImage(_ image: UIImage) -> UIImage {
    // Creates a new bitmap context and draws the image into it
    // This forces the JPEG/PNG to decompress into raw pixels
    // The resulting UIImage has no deferred work left

    let format = UIGraphicsImageRendererFormat()
    format.scale = UIScreen.main.scale
    format.opaque = false  // preserve transparency for logos

    let renderer = UIGraphicsImageRenderer(
        size: CGSize(width: 40, height: 40),  // target display size
        format: format
    )

    return renderer.image { context in
        image.draw(in: CGRect(origin: .zero,
                              size: CGSize(width: 40, height: 40)))
    }
}
```

**Why you scale to display size during decode:**

You downloaded a merchant logo that might be 200×200 pixels. The cell shows it at 40×40 points × 3x scale = 120×120 pixels. If you store the 200×200 image in cache and let UIKit scale it on the main thread during render, that's extra work per frame. Pre-scaling to exactly the display size means UIKit's compositing has nothing to do — it copies pixels directly into the frame buffer.

---

## Phase 8 — Fixed Height Cells: The Layout Win

Dynamic cell height requires Auto Layout to calculate every cell's height before the scroll view knows its content size. With 1,000 transactions, this is 1,000 layout passes on the main thread before the first frame renders.

**The banking transaction cell has a natural fixed height:**

```swift
// Every cell is exactly this height — no exceptions
// This is enforced at design time, not measured at runtime
struct TransactionRowView: View {
    static let height: CGFloat = 72  // merchant logo 40px + padding 16px top + 16px bottom

    var body: some View {
        HStack(spacing: 12) {
            // 40×40 logo — fixed
            merchantLogo
                .frame(width: 40, height: 40)

            // Text stack — fixed to available width, no word wrap
            VStack(alignment: .leading, spacing: 2) {
                Text(transaction.merchantName)
                    .font(.subheadline.weight(.medium))
                    .lineLimit(1)  // NEVER allow wrap — would break fixed height
                Text(transaction.formattedDate)
                    .font(.caption)
                    .lineLimit(1)
            }

            Spacer()

            // Amount — always fits in one line for banking amounts
            Text(transaction.formattedAmount)
                .font(.subheadline.weight(.medium))
                .lineLimit(1)
        }
        .padding(.horizontal, 16)
        .frame(height: TransactionRowView.height)  // enforce the contract
    }
}
```

**For Dynamic Type support without losing fixed height:**

The challenge is that the user might set a very large text size. Two approaches:

```swift
// Approach 1: Cap Dynamic Type at a maximum
Text(transaction.merchantName)
    .font(.subheadline.weight(.medium))
    .dynamicTypeSize(...DynamicTypeSize.accessibility2)  // cap at ~27pt
    .lineLimit(1)

// Approach 2: Increase row height proportionally
static func height(for sizeCategory: ContentSizeCategory) -> CGFloat {
    switch sizeCategory {
    case .accessibilityExtraExtraExtraLarge: return 96
    case .accessibilityExtraExtraLarge, .accessibilityExtraLarge: return 88
    default: return 72
    }
}
```

---

## Phase 9 — The Complete SwiftUI Transaction List

Putting all pieces together:

```swift
struct TransactionListScreen: View {
    @State private var viewModel = TransactionListViewModel()

    var body: some View {
        ScrollView {
            LazyVStack(spacing: 0, pinnedViews: [.sectionHeaders]) {
                ForEach(viewModel.sections) { section in
                    Section {
                        ForEach(Array(section.transactions.enumerated()),
                                id: \.element.id) { index, transaction in

                            VStack(spacing: 0) {
                                TransactionRowView(transaction: transaction)
                                    .frame(height: TransactionRowView.height)
                                    .onAppear {
                                        viewModel.rowAppeared(at: index,
                                                              in: section)
                                    }

                                Divider()
                                    .padding(.leading, 68)  // align with text
                            }
                        }
                    } header: {
                        // Section headers: date + daily total
                        TransactionSectionHeader(section: section)
                            .background(.background)
                    }
                }

                // Load more trigger — cursor pagination
                if viewModel.hasMore {
                    ProgressView()
                        .padding()
                        .onAppear { viewModel.loadNextPage() }
                }
            }
        }
        .task { await viewModel.loadInitial() }
    }
}

@Observable
class TransactionListViewModel {
    var sections: [TransactionSection] = []
    var hasMore = true
    private var cursor: String?
    private var isLoading = false

    func rowAppeared(at index: Int, in section: TransactionSection) {
        // Prefetch images 5 rows ahead
        let allTxns = sections.flatMap { $0.transactions }
        guard let globalIndex = allTxns.firstIndex(where: {
            $0.id == section.transactions[index].id
        }) else { return }

        let prefetchEnd = min(globalIndex + 5, allTxns.count - 1)
        for i in globalIndex...prefetchEnd {
            guard let url = allTxns[i].merchantLogoURL else { continue }
            Task(priority: .background) {
                _ = await ImageCache.shared.image(for: url)
            }
        }
    }

    func loadNextPage() {
        guard !isLoading, hasMore else { return }
        isLoading = true
        Task {
            let page = try? await apiClient.fetchTransactions(
                after: cursor, limit: 20
            )
            let newSections = groupByDate(page?.items ?? [])
            mergeSections(newSections)
            cursor = page?.nextCursor
            hasMore = page?.hasMore ?? false
            isLoading = false
        }
    }
}
```

---

## Phase 10 — Cheque Image Loading: Special Case

Cheque images are fundamentally different from merchant logos:
- **Much larger** — typically 1000×500px scans
- **Accessed rarely** — user taps to expand, not shown inline
- **Sensitive** — contain handwritten amounts, signatures, account details
- **One-time access** — rarely viewed twice

```swift
// Cheque images use a different strategy:
// 1. Never pre-fetched or prefetched — too large, too sensitive
// 2. Downloaded on explicit tap only
// 3. Shown in full-screen, NOT in the list cell
// 4. Not stored in the standard image cache
// 5. Written to a separate encrypted cache, purged on background

struct ChequeImageViewer: View {
    let transaction: Transaction
    @State private var chequeImage: UIImage?
    @State private var isLoading = false
    @State private var loadError = false

    var body: some View {
        Group {
            if let image = chequeImage {
                // Pinch-to-zoom
                ZoomableImage(image: image)
            } else if isLoading {
                ProgressView("Loading cheque image...")
            } else if loadError {
                VStack {
                    Image(systemName: "exclamationmark.triangle")
                    Text("Could not load cheque image")
                    Button("Try again") { loadChequeImage() }
                }
            } else {
                Button("View cheque image") { loadChequeImage() }
            }
        }
        .onDisappear {
            // Purge from memory immediately — sensitive
            chequeImage = nil
        }
    }

    private func loadChequeImage() {
        isLoading = true
        Task {
            do {
                // Signed URL — expires in 60 seconds
                let signedURL = try await apiClient.chequeImageURL(
                    for: transaction.id
                )
                let image = await ImageCache.shared.image(
                    for: signedURL,
                    cachePolicy: .neverCache  // Don't cache cheque images
                )
                chequeImage = image
                isLoading = false
            } catch {
                loadError = true
                isLoading = false
            }
        }
    }
}
```

---

## Phase 11 — Instruments: How You Diagnose Frame Drops

The interviewer may ask how you'd actually find what's causing drops in production. Three Instruments tools:

**Time Profiler** — captures the call stack at every CPU sample. Sort by "Self Time" on the main thread. If you see `UIImage decompress` or `Data read` on the main thread, your pipeline has a bug.

**Core Animation** — shows the frame rate graph in real time. Red bars are dropped frames. Tap a red bar to see which operation caused it. The "Color Blended Layers" option shows where the GPU is doing extra compositing work.

**Memory Graph Debugger** — check `NSCache` is actually evicting. If the cache grows without bound, you have a retain cycle or a cost calculation bug. Memory pressure from a leaking image cache causes the OS to kill your app.

---

## Phase 12 — What to Say When Asked "How Would You Scale This?"

**CDN strategy for merchant logos:** Logos are served from a CDN with a consistent URL pattern — `https://cdn.natwest.com/logos/{merchantId}/40x40.webp`. The `merchantId` part never changes for a given merchant. This means the disk cache key is stable — once a Tesco logo is cached, it's valid across all future app sessions until the TTL expires. Using WebP instead of JPEG reduces file size by ~30% at equivalent quality.

**Adaptive quality based on network:** On Wi-Fi, request `40x40@3x.webp` (full resolution). On cellular, request `40x40@1x.webp` (1/9th the file size). The cache key includes the resolution suffix — they're stored as separate entries. This alone can reduce background data usage by 85% for users on cellular.

**Cache warming on login:** After the user logs in, the first API response includes the top 20 merchant IDs from their recent transactions. Before the transaction list even loads, you fire background prefetch tasks for all 20 logos. By the time the user navigates to the transaction list, the memory cache is pre-populated. First scroll is entirely stutter-free.

---

The complete answer: 16.67ms frame budget that defines every constraint, four-tier pipeline where the main thread only ever reads pre-decoded images from memory, `NSCache` with explicit cost limits and LRU disk eviction, cancellation via `Task.cancel()` on `onDisappear` and `onChange`, prefetching 5 rows ahead as cells appear, force-decoding to target display size on a background actor before caching, fixed 72px cell height eliminating all layout passes, cheque images treated as a separate privacy-sensitive special case, and Instruments as the diagnostic tool for finding what's actually causing drops. Every decision traces back to one constraint: the main thread must never block, and the only way to guarantee that is to design every image operation to be complete before the main thread ever asks for it. Shall we move to the next question?