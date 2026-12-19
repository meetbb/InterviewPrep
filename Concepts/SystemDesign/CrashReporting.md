# How would you design a crash reporting and observability pipeline for a baking app?

 Let's build this completely. Observability in a banking app is not optional — it's the difference between knowing a payment flow is broken in 30 seconds versus finding out from a customer complaint 3 days later. And unlike most apps, banking observability has a hard constraint that shapes every decision: **you must never let sensitive financial data leave the device in a log.**

---

## Phase 1 — Clarifying Questions

- Are we building a custom solution or integrating a third-party (Firebase Crashlytics, Datadog, New Relic)?
- What's the data residency requirement — must logs stay in India (RBI mandate) or EU (GDPR)?
- Do we need real-time alerting — page the on-call engineer within 2 minutes of a payment failure spike?
- Must the pipeline handle both crashes (app termination) and non-fatal errors (payment timeout)?
- What's the retention policy — how long do we keep crash logs and performance traces?
- Do we need user-level debugging — can a support agent see one specific user's trace?
- What compliance certifications are required — SOC 2, ISO 27001, PCI-DSS?
- Must the observability system itself be observable — what happens if Crashlytics goes down?

---

## Phase 2 — Why This Is Different for Banking

Say this before drawing anything. It reframes the entire answer:

**Three constraints unique to banking observability:**

**1. PII and financial data in logs is a legal violation.** A standard crash report might capture a stack trace containing a variable like `accountBalance = 45231.50` or `accountNumber = "12345678"`. Under GDPR Article 5 and RBI's data localisation guidelines, this data cannot leave the device unredacted. A Crashlytics report uploaded to Google's servers with a balance figure in it is a regulatory breach — regardless of whether anyone ever reads it.

**2. Payment failures need a complete trace, not just a crash.** When a transfer fails, there's no crash. The app is running fine. But something went wrong — network timeout, idempotency key conflict, bank rejection, token expiry mid-flow. You need a structured trace of exactly what happened in the 60 seconds before and after the failure.

**3. The observability system must not degrade the user experience.** Logging, tracing, and crash reporting must be entirely async and off the main thread. A payment confirmation screen that stutters because the analytics SDK is writing a log is unacceptable.

---

## Phase 3 — The Full Observability Architecture

![Full Architecture](./images/observability_full_architecture.svg)
---

## Phase 4 — PII Scrubbing: The Most Important Component

This is the component that defines the entire pipeline. Everything downstream is only trustworthy if scrubbing is correct and comprehensive.

**The scrubbing must happen on-device, before any data is serialised for transmission.** Not server-side. If the data leaves the device unredacted, you've already violated GDPR — even if you delete it on the server later.

```swift
// The single entry point for all observability data
// Nothing bypasses this
struct PIIScrubber {

    // Patterns that identify sensitive data
    private static let patterns: [(pattern: NSRegularExpression, replacement: String)] = {
        let definitions: [(String, String)] = [
            // UK sort code: 12-34-56
            (#"\b\d{2}-\d{2}-\d{2}\b"#,          "[SORT_CODE]"),
            // UK account number: 8 digits
            (#"\b\d{8}\b"#,                        "[ACCOUNT_NUM]"),
            // Card number: 13-19 digits (with optional spaces/dashes)
            (#"\b(?:\d[ -]?){13,19}\b"#,           "[CARD_NUM]"),
            // Currency amounts: £/$/ followed by digits
            (#"[£$€₹]\s*[\d,]+\.?\d*"#,            "[AMOUNT]"),
            // IBAN
            (#"[A-Z]{2}\d{2}[A-Z0-9]{4}\d{7}([A-Z0-9]?){0,16}"#, "[IBAN]"),
            // Email addresses
            (#"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}"#, "[EMAIL]"),
            // UK phone numbers
            (#"(\+44|0)\s*\d{4}\s*\d{6}"#,         "[PHONE]"),
            // JWT tokens
            (#"eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+"#, "[JWT]"),
            // NatWest transaction IDs (internal format)
            (#"NW-TXN-[A-Z0-9]{16}"#,              "[TXN_ID]"),
        ]
        return definitions.compactMap { (pattern, replacement) in
            guard let regex = try? NSRegularExpression(pattern: pattern) else {
                return nil
            }
            return (regex, replacement)
        }
    }()

    static func scrub(_ input: String) -> String {
        var result = input
        for (pattern, replacement) in patterns {
            result = pattern.stringByReplacingMatches(
                in: result,
                range: NSRange(result.startIndex..., in: result),
                withTemplate: replacement
            )
        }
        return result
    }

    // For structured data — scrub specific fields by key
    static func scrub(_ dict: [String: Any]) -> [String: Any] {
        let sensitiveKeys: Set<String> = [
            "accountNumber", "sortCode", "balance",
            "availableBalance", "cardNumber", "cvv",
            "pin", "password", "token", "refreshToken",
            "accountId",  // Don't log even this — use a hashed version
            "userId",     // Use hashed userId, not real
        ]

        return dict.mapValues { value -> Any in
            if let key = dict.keys.first(where: { dict[$0] as AnyObject
                === value as AnyObject }),
               sensitiveKeys.contains(key) {
                return "[REDACTED]"
            }
            if let stringValue = value as? String {
                return scrub(stringValue)
            }
            return value
        }
    }

    // Safe user identifier — one-way hash, never reversible
    static func safeUserId(_ userId: String) -> String {
        let data = Data(userId.utf8)
        let hash = SHA256.hash(data: data)
        // First 8 chars of hash — enough for deduplication, not reversible
        return hash.compactMap { String(format: "%02x", $0) }
            .joined()
            .prefix(16)
            .description
    }
}
```

**Testing the scrubber — this is critical:**

```swift
// These tests must never be removed — they are compliance tests
class PIIScrubberTests: XCTestCase {

    func test_scrubs_UK_account_number() {
        let input = "Transfer to account 12345678 completed"
        let output = PIIScrubber.scrub(input)
        XCTAssertFalse(output.contains("12345678"))
        XCTAssertTrue(output.contains("[ACCOUNT_NUM]"))
    }

    func test_scrubs_balance_amount() {
        let input = "Available balance: £4,521.50 — transfer approved"
        let output = PIIScrubber.scrub(input)
        XCTAssertFalse(output.contains("4,521.50"))
        XCTAssertTrue(output.contains("[AMOUNT]"))
    }

    func test_scrubs_JWT_token() {
        let jwt = "eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJ1c2VyMTIzIn0.abc"
        let output = PIIScrubber.scrub(jwt)
        XCTAssertFalse(output.contains("eyJ"))
        XCTAssertTrue(output.contains("[JWT]"))
    }

    func test_safe_user_id_is_irreversible() {
        let userId = "natwest-user-98765"
        let safe = PIIScrubber.safeUserId(userId)
        // Cannot reconstruct userId from safe ID
        XCTAssertFalse(safe.contains("98765"))
        XCTAssertFalse(safe.contains("natwest"))
        // But same input always produces same output (for dedup)
        XCTAssertEqual(safe, PIIScrubber.safeUserId(userId))
    }
}
```

---

## Phase 5 — Crashlytics vs Custom: The Decision Framework

**The NatWest answer when asked "which would you choose?"**

Crashlytics for crash reporting — its symbolication is genuinely excellent and nothing else comes close for the crash-specific use case. But you wrap it completely behind your own logging facade so the SDK never sees raw data — only pre-scrubbed strings. For performance traces and business event tracking, you build a lightweight custom pipeline that sends to a self-hosted backend (satisfying RBI data residency). This hybrid approach gives you the best crash intelligence while maintaining regulatory compliance.

---

## Phase 6 — Performance Traces on Slow Screens

A performance trace measures the time between two points in the user journey. For banking, the critical traces are:

```swift
// The trace wrapper — used throughout the app
final class PerformanceTracer {

    // Named trace — start/stop manually
    func trace(
        named name: TraceName,
        attributes: [String: String] = [:]
    ) -> ActiveTrace {
        ActiveTrace(name: name, attributes: attributes)
    }
}

enum TraceName: String {
    // Screen load times
    case dashboardLoad        = "dashboard_load"
    case transactionListLoad  = "transaction_list_load"
    case transferScreenLoad   = "transfer_screen_load"

    // Payment flow stages
    case transferSubmission   = "transfer_submission"
    case biometricAuth        = "biometric_auth"
    case otpVerification      = "otp_verification"

    // API calls
    case balanceFetch         = "api_balance_fetch"
    case transactionsFetch    = "api_transactions_fetch"
}

// Example: Tracing the dashboard load
struct DashboardView: View {
    @State private var loadTrace: ActiveTrace?

    var body: some View {
        content
            .onAppear {
                loadTrace = PerformanceTracer.shared.trace(
                    named: .dashboardLoad,
                    attributes: [
                        "account_count": "\(viewModel.accounts.count)",
                        "is_cold_start": "\(viewModel.isColdStart)",
                        // Never log: user ID, balance, account numbers
                    ]
                )
                loadTrace?.start()
            }
            .onChange(of: viewModel.loadState) { state in
                if state == .loaded {
                    loadTrace?.stop(success: true)
                    loadTrace = nil
                } else if case .failed(let error) = state {
                    loadTrace?.stop(
                        success: false,
                        attributes: ["error_category": error.category]
                    )
                }
            }
    }
}
```

**The `ActiveTrace` object — manages one trace:**

```swift
final class ActiveTrace {
    private let name: TraceName
    private var attributes: [String: String]
    private let startTime: Date
    private var checkpoints: [(name: String, elapsed: TimeInterval)] = []

    init(name: TraceName, attributes: [String: String]) {
        self.name = name
        self.attributes = attributes
        self.startTime = Date()
    }

    func start() { /* already started at init */ }

    // Record sub-steps within a trace
    func checkpoint(_ name: String) {
        let elapsed = Date().timeIntervalSince(startTime)
        checkpoints.append((name: name, elapsed: elapsed))
    }

    func stop(success: Bool, attributes: [String: String] = [:]) {
        let duration = Date().timeIntervalSince(startTime)

        // Emit to observability pipeline
        let event = PerformanceEvent(
            traceName: self.name.rawValue,
            durationMs: duration * 1000,
            success: success,
            checkpoints: checkpoints,
            attributes: self.attributes.merging(attributes) { $1 }
        )

        // This goes through PII scrubber before leaving device
        ObservabilityPipeline.shared.record(event)

        // Fire a local notification if this was suspiciously slow
        if duration > SlownessThreshold.threshold(for: name) {
            Logger.warning(
                "Slow trace: \(name.rawValue) took \(Int(duration * 1000))ms"
            )
        }
    }
}

// Thresholds per screen — exceeding these triggers alerts
enum SlownessThreshold {
    static func threshold(for trace: TraceName) -> TimeInterval {
        switch trace {
        case .dashboardLoad:       return 2.0   // 2 seconds
        case .transferSubmission:  return 5.0   // 5 seconds
        case .balanceFetch:        return 1.0   // 1 second
        case .biometricAuth:       return 0.5   // 500ms
        default:                   return 3.0
        }
    }
}
```

---

## Phase 7 — Triaging a Payment Failure in Production

This is the most practical part of the question. The interviewer wants to see that you can go from "payment failure spike on the dashboard" to "root cause identified" in a structured way.

**The structured event log that makes triage possible:**

Every step of the payment flow emits a structured event. These events form a complete funnel you can query:

```swift
// Events emitted at every stage of the payment flow
// No PII — only outcome codes and durations
enum PaymentEvent {
    case started(mode: PaymentMode)               // User opened transfer screen
    case beneficiarySelected                       // Payee chosen
    case amountEntered                             // Amount typed
    case biometricInitiated                        // Face ID prompt shown
    case biometricCompleted(success: Bool)         // Face ID result
    case submissionStarted(idempotencyKeyHash: String) // POST fired
    case submissionSucceeded(durationMs: Int)      // 200 OK
    case submissionFailed(
        errorCategory: ErrorCategory,              // network/auth/business/client
        httpStatus: Int?,
        businessErrorCode: String?,                // INSUFFICIENT_FUNDS etc
        durationMs: Int,
        attemptNumber: Int
    )
    case confirmed                                 // User saw confirmation screen

    enum ErrorCategory: String {
        case network, authentication, businessLogic, client, timeout
    }
}

// Usage — emit at each step
func submitTransfer() async {
    analytics.record(.submissionStarted(
        idempotencyKeyHash: PIIScrubber.hash(idempotencyKey)
    ))

    let startTime = Date()
    do {
        let result = try await apiClient.transfer(request)
        let duration = Int(Date().timeIntervalSince(startTime) * 1000)
        analytics.record(.submissionSucceeded(durationMs: duration))

    } catch let error as APIError {
        let duration = Int(Date().timeIntervalSince(startTime) * 1000)
        analytics.record(.submissionFailed(
            errorCategory: error.observabilityCategory,
            httpStatus: error.httpStatus,
            businessErrorCode: error.businessCode?.rawValue,
            durationMs: duration,
            attemptNumber: retryCount
        ))
    }
}
```

**The funnel query — what the on-call engineer sees:**

```sql
-- Payment funnel for last 1 hour
SELECT
    step,
    COUNT(*) as count,
    COUNT(*) * 100.0 / LAG(COUNT(*)) OVER (ORDER BY step_order) as conversion_pct
FROM payment_events
WHERE timestamp > NOW() - INTERVAL '1 hour'
GROUP BY step, step_order
ORDER BY step_order

-- Result:
-- started              → 45,231   (100%)
-- biometric_completed  → 44,891   (99.2%)  ← healthy
-- submission_started   → 44,823   (99.8%)  ← healthy
-- submission_failed    →  3,210   (7.2%)   ← SPIKE: was 0.3% yesterday
-- confirmed            → 41,613   (92.8%)

-- Drill into failures
SELECT business_error_code, COUNT(*) as count
FROM payment_events
WHERE step = 'submission_failed'
  AND timestamp > NOW() - INTERVAL '1 hour'
GROUP BY business_error_code
ORDER BY count DESC

-- Result:
-- DAILY_LIMIT_EXCEEDED  → 2,980
-- INSUFFICIENT_FUNDS    →   230
-- (this tells you: NatWest changed daily limits today)
```

This query tells the on-call engineer in 30 seconds: the failure is at submission, the dominant error is `DAILY_LIMIT_EXCEEDED`, and it's a backend rule change — not a client bug. No code fix needed — contact the backend team.

---

## Phase 8 — The Complete Observability SDK Facade

The most important architectural decision: wrap every third-party SDK behind your own facade. This means:
1. You can swap Crashlytics for something else without touching 200 call sites
2. The PII scrubber sits in one place — the facade — not in every call site
3. You can disable observability in testing without #if DEBUG scattered everywhere

```swift
// The single interface the entire app uses
// Nothing calls Crashlytics, Datadog, or Firebase directly
protocol ObservabilityProtocol {
    func recordCrash(_ error: Error, context: [String: Any])
    func recordNonFatal(_ error: Error, context: [String: Any])
    func recordEvent(_ event: AnalyticsEvent)
    func startTrace(_ name: TraceName) -> TraceToken
    func stopTrace(_ token: TraceToken, success: Bool)
    func setUserContext(_ context: SafeUserContext)
}

// Safe user context — never contains PII
struct SafeUserContext {
    let hashedUserId: String    // SHA-256 of real userId
    let accountType: String     // "personal", "business"
    let appVersion: String
    let osVersion: String
    let deviceModel: String     // "iPhone14,2" — no serial number
    // NO: name, email, account number, balance
}

// The real implementation — routes to appropriate backends
final class ObservabilityService: ObservabilityProtocol {
    private let crashReporter: CrashlyticsWrapper
    private let performanceTracer: PerformanceTracerImpl
    private let eventPipeline: EventPipeline

    func recordCrash(_ error: Error, context: [String: Any]) {
        // Scrub ALL context before it leaves this function
        let scrubbed = PIIScrubber.scrub(context)
        crashReporter.recordFatal(error, context: scrubbed)
    }

    func recordNonFatal(_ error: Error, context: [String: Any]) {
        let scrubbed = PIIScrubber.scrub(context)

        // Non-fatal errors: don't send to Crashlytics (too much noise)
        // Send to our own pipeline instead
        eventPipeline.emit(ErrorEvent(
            error: error,
            context: scrubbed
        ))
    }

    func recordEvent(_ event: AnalyticsEvent) {
        // Business events go to our custom pipeline
        // Never to Firebase Analytics (data residency)
        eventPipeline.emit(event)
    }
}

// Test double — used in unit tests and previews
final class MockObservabilityService: ObservabilityProtocol {
    var recordedEvents: [AnalyticsEvent] = []

    func recordEvent(_ event: AnalyticsEvent) {
        recordedEvents.append(event)  // Capture for assertions
    }
    // ... other methods no-op
}
```

---

## Phase 9 — Alerting Rules: From Metrics to Pages

The observability pipeline is only useful if it alerts the right people at the right time:

```yaml
# Alerting rules — configured in monitoring backend

alerts:
  - name: PaymentFailureSpike
    condition: |
      payment_failure_rate > 0.02  # 2% failure rate
      AND rate_change_pct > 200    # 3x increase from baseline
      AND sample_count > 100       # Enough data to be significant
    window: 5 minutes
    severity: critical
    notify: [on-call-engineer, payments-slack-channel]
    runbook: "https://wiki.natwest/runbooks/payment-failures"

  - name: CrashRateSpike
    condition: |
      crash_free_rate < 0.998      # Below 99.8% crash-free
      AND affected_users > 50
    window: 10 minutes
    severity: critical
    notify: [on-call-engineer, ios-team-slack]

  - name: SlowDashboardLoad
    condition: |
      p95_dashboard_load_ms > 3000  # 3 seconds
      AND sample_count > 200
    window: 15 minutes
    severity: warning
    notify: [ios-performance-slack]

  - name: TokenRefreshFailures
    condition: |
      token_refresh_failure_rate > 0.005  # 0.5%
    window: 5 minutes
    severity: critical
    notify: [on-call-engineer]
    # This one is especially dangerous — users silently logged out
```

---

## Phase 10 — What to Say When Asked "How Would You Scale This?"

**Event volume at NatWest scale.** Millions of users, each emitting dozens of events per session. The on-device buffer batches events into 30-second windows before transmission. The backend uses a Kafka-based ingestion pipeline — events land in Kafka topics, stream processors compute aggregates (failure rate, P95 latency) in near-real-time, and the raw events land in a data warehouse (BigQuery or Snowflake) for historical querying. The alerting system queries the stream processor output, not the warehouse — this gives sub-minute alert latency.

**Crash symbolication pipeline.** Every app release uploads the dSYM file to a secure internal store. When a crash report arrives with an obfuscated stack trace, the symbolication service dereferences it against the matching dSYM. This means developers see `TransferViewModel.submitTransfer() line 142` not `0x00000001004a3b21`. The dSYM files are stored in a private artifact registry — never in Firebase's infrastructure.

**The compliance audit trail.** Every scrubbing decision is logged — not the original data, but the fact that a field was scrubbed and which pattern matched. This creates an auditable trail for GDPR Data Protection Impact Assessments. The DPO can show regulators: "here is our evidence that account numbers never leave the device in logs."

---

The complete answer: three banking-specific constraints that reshape every decision, the full pipeline from signal to alert with PII scrubbing as the mandatory on-device boundary, the Crashlytics vs custom decision framework with a hybrid recommendation, the `PIIScrubber` with compliance test suite, the `PerformanceTracer` measuring named stages within user flows, the payment funnel event model that makes triage a 30-second query rather than a 3-hour investigation, the observability facade that wraps every third-party SDK, and alerting rules with specific thresholds for each failure mode. Every piece connects back to the core principle: you must know what's wrong in your app in under 2 minutes, and you must never learn it by accidentally exposing your users' financial data. Shall we move to the next question?