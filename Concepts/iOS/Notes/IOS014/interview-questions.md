# IOS014 — Senior Engineer Interview Questions

Grouped by stage, then by the cross-cutting skills this concept actually tests: **reasoning from a threat model**, **explaining why a mechanism exists rather than naming it**, and **connecting boot architecture to a bug you would actually debug**.

## The shape of the problem

1. Walk me through what happens between pressing the power button and seeing the home screen. Name the stages and what each verifies.

2. Why does a phone need a different boot design from a laptop? Derive the differences from the threat model rather than listing them.

3. The boot process solves two unrelated problems with two unrelated mechanisms. Name both and say which mechanism solves which.

4. What is a "root of trust" and why must it be immutable? Make the argument rigorous.

5. What is the unavoidable cost of putting the root of trust in ROM? Name a real consequence.

## Boot ROM and the Secure Enclave

6. What exactly is stored in the Boot ROM? Be precise about whether it holds a key, a signature, or a hash.

7. `checkm8` is unpatchable. Explain why, and state precisely what it does and does not compromise.

8. If an attacker has kernel-level code execution, is the user's Keychain data exposed? Justify your answer architecturally.

9. Describe the Secure Enclave's relationship to the Application Processor at boot. What can the AP do to the SEP, and what can it not?

10. Why is "the AP can only post messages to the SEP" a security property rather than an inconvenience?

## Signing, Image4, and personalisation

11. What are the three parts of an Image4 file and what does each contribute?

12. A signature proves the code is Apple's. Why is that insufficient? Name the two additional properties required and the field that provides each.

13. Why can you not install an older iOS version that Apple previously signed? The binary is still validly signed — what is missing?

14. What is the role of the nonce in the boot manifest? Which attack does it defeat that the ECID does not?

15. What is an APTicket, and where in the flow is it produced?

## iBoot

16. What can iBoot do that the Boot ROM cannot, and why is the split necessary rather than merely convenient?

17. What state does iBoot hand to the kernel? Why does the kernel not probe for hardware the way a PC does?

18. What is KTRR/CTRR? Why is it a *hardware* mechanism, and what does it protect that secure boot does not?

19. Secure boot and KTRR defend different phases of execution. Name the phases and explain why both are needed.

20. What are PPL, SPTM and TXM, and what single design assumption do all three share?

21. Can you set a boot argument on a retail iPhone? Explain.

## Kernel initialisation

22. What is a kernelcache, and why is the kernel shipped prelinked rather than linked at boot?

23. Why does Mach initialisation strictly precede BSD initialisation in XNU? Give the dependency that forces the order.

24. Why must the VM subsystem come up before everything else?

25. What is the Signed System Volume, and how does it differ from "we verified the filesystem at boot"? Name the class of vulnerability it closes.

26. Modern jailbreaks are described as "rootless". What about the volume architecture makes that so?

27. Why are Sandbox and AMFI initialised inside `bsd_init` rather than later? What would go wrong if they loaded after the first `exec`?

28. What does AMFI do at `exec` time? What is a trust cache and why does it not weaken the security model?

29. iOS has no third-party kexts. What does that buy, and what does it cost?

## launchd

30. What is `launchd` and which five traditional Unix mechanisms does it replace?

31. Explain launch-on-demand precisely. What does launchd hold on behalf of a daemon that is not running?

32. How does on-demand launch eliminate startup *ordering*? Why is that better than a dependency graph?

33. Why is `launchd` not a performance bottleneck, given that every service look-up goes through it?

34. A client sends a message to a service that is not running. Trace what happens, including who ends up owning the port.

35. Name the launch triggers available to a launchd job. Which should be the default and which is a code smell? Defend it.

36. What is `ThrottleInterval` and what problem does it prevent? What is its default, and how would you recognise it in a log?

37. What is `EnableTransactions` for? Why does idle-exit need it to be safe?

38. What are launchd *domains*? Why does the `pid/<pid>` domain matter to an app developer specifically?

39. How is the bootstrap namespace a capability system rather than a name registry? What is a process's only entry into it?

40. How can the sandbox restrict which services a process can even see?

41. Why are `launchctl load`/`unload` deprecated in favour of `bootstrap`/`bootout`/`kickstart`?

42. What question does `launchctl blame` answer, and why is it the most instructive command for understanding launchd?

43. Sketch the states a launchd job moves through. Which state is the OS mostly in, and why is that the whole point?

## Process creation and app launch

44. Tap an icon — trace the full path to your app's `main()`. Name every process involved.

45. Who is your app's parent process? Why is that surprising, and why is it true?

46. What is `xpcproxy` and why does it exist? Why do you never see it alongside your process?

47. What does `runningboardd` own that `launchd` does not? Give a question each one answers.

48. Why can an iOS app not `fork`/`exec` a helper process? What are the sanctioned alternatives?

49. Why can you not ship a background daemon on iOS? What do you use instead, and what guarantees do you lose?

## Boot modes and recovery

50. Distinguish DFU from Recovery mode — in terms of *which code is running*.

51. Is DFU an "unlocked" mode? What does it still enforce?

52. Walk through a restore from DFU. Name the images involved and where personalisation happens.

## Consequences you will actually debug

53. What is Before First Unlock, and why do protected-data keys not exist in that state?

54. A silent push triggers a background sync. On some devices the auth token read fails. Diagnose it, then give a two-part fix.

55. Compare `WhenUnlocked`, `AfterFirstUnlock` and `WhenUnlockedThisDeviceOnly` for a token a background task must use. Which do you choose and what is the trade-off?

56. Crash reports cluster on recently restarted devices. What is your first hypothesis and how do you build a deterministic repro?

57. Your app's Core Data store fails to open during a reboot-triggered background launch. Explain the mechanism and the fix.

58. "Storage unavailable" during background execution — is that an error or a normal state? Defend your answer and say what it implies for code structure.

59. Why is "cold launch" about your process rather than the machine? What is already warm by the time you start?

60. A system daemon appears in device logs every ten seconds. What do you conclude immediately, and what does it localise the bug to?

61. The device shows the Apple logo and reboots repeatedly. Which stage, and how would you investigate?

## Judgement and architecture

62. Which facts about iOS boot are contractual and which are observed behaviour? Give two examples of each and say why the distinction matters commercially.

63. How would you inspect `launchd` on iOS? Answer honestly, then say how you would study the mechanism instead.

64. Describe the ten-year trend in where iOS enforces security. What assumption drives it, and cite evidence.

65. iOS boot progressively *removes* authority from each stage. Explain that framing and why it is a better model than "a sequence of loaders".

66. A client asks whether a jailbroken device can read data your app stored in the Keychain. Give an accurate, non-alarmist answer with the architectural reasoning.

67. You are asked to design a privilege-separated component in an app (risky parsing of untrusted input). What iOS machinery would you use, and how does it relate to what you have just described about boot?

68. If you could change one thing about this architecture, what would it be and what would it cost? (Expect this as a closing question — have a real opinion, e.g. the inability to patch ROM, or the developer cost of opaque launchd on iOS.)
