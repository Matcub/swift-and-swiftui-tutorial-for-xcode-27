# Swift language version & features for Xcode 27 (as of Dec 2026) — fact check of beginner course claims

Legend: **CORRECT / WRONG / PARTLY / UNVERIFIED**. "Verified this session" = fetched a primary page during this research. "Stable, not re-fetched" = long-standing language behavior documented in a primary source whose URL is given, but the page was not re-opened in this session (two blog hosts — nilcoalescing.com and donnywals.com — were blocked by the network, so they could not be read).

## 1. Which Swift version ships with Xcode 27, and what's new since Swift 6.2?

### Takeaway
**Swift 6.4** ships with Xcode 27 (Xcode 27 GA: 27A266a, Sept 14 2026; Swift 6.4 announced on swift.org Sept 15 2026). It is **not** 6.3 or 7. Swift 6.3 (March 2026) and 6.4 have almost nothing a beginner meets. The main 6.2-era items (Approachable Concurrency, default MainActor isolation, `@concurrent`, InlineArray, Span) are still the ones beginners notice.

### Cited Findings
- Xcode 27 (27A266a) released September 14, 2026 — [Apple Developer News](https://developer.apple.com/news/releases/release-20260914h/) (verified this session; that page doesn't name the Swift version).
- Search snippet of Apple's release text: "Xcode 27 includes Swift 6.4 and SDKs for iOS 27, iPadOS 27, tvOS 27, watchOS 27, macOS 27, and visionOS 27." Xcode 27.1 (27A9275, Oct 15 2026) also includes Swift 6.4 — [Apple Developer News, Xcode 27.1](https://developer.apple.com/news/releases/?id=10152026a); [MacObserver](https://www.macobserver.com/news/xcode-27-1-swift-6-4-release/). (The full Xcode 27 release notes page didn't render, so the exact wording comes from a search snippet.)
- "Swift 6.4 is now available." Dated September 15, 2026 — [Swift.org: Swift 6.4 Released](https://swift.org/blog/swift-6.4-released/) (verified this session).
- Swift 6.3 released March 24, 2026. Features: `@c` attribute, `@c @implementation`, module selectors (`Module::Name`), `@specialize`, `@inline(always)`, `@export(implementation)`, first official Swift SDK for Android — [Swift.org: Swift 6.3 Released](https://swift.org/blog/swift-6.3-released/) (verified this session).
- Swift 6.4 features (from swift.org post): no parentheses needed for optional `some`/`any` (SE-0521); `@diagnose` warning-control attribute (SE-0522); `await` allowed inside `defer` (SE-0493); `withTaskCancellationShield` (SE-0504); continuous change notifications for `@Observable` types (SE-0506); `borrow`/`mutate` accessors (SE-0507); `Ref`/`MutableRef` (SE-0519); `UniqueBox` (SE-0517); `UniqueArray` (SE-0527); `Iterable` protocol (SE-0516); noncopyable types can conform to Equatable/Comparable/Hashable — [Swift.org: Swift 6.4 Released](https://swift.org/blog/swift-6.4-released/).
- WWDC26 "What's new in Swift" (session 262) items closest to beginners: **a new warning when a `Task` silently ignores a thrown error**, `async` calls now allowed in `defer`, `weak let`, `~Sendable`, `withTaskCancellationShield`, `@available(anyAppleOS 27, *)`, and `[256 of Int]` InlineArray type sugar in examples — [WWDC26 session 262](https://developer.apple.com/videos/play/wwdc2026/262/) (verified this session).
- Swift 6.2 released September 15, 2025: Approachable Concurrency, opt-in default MainActor isolation, `@concurrent`, InlineArray, Span, raw identifiers (SE-0451) — [Swift.org: Swift 6.2 Released](https://www.swift.org/blog/swift-6.2-released/) (verified this session).
- **Conflict:** The page summary for the 6.4 post listed module selectors (SE-0491) under 6.4, but the 6.3 post and the WWDC26 transcript ("Swift 6.3 introduces double-colon module selector syntax") both put it in **6.3** — [Swift 6.3 post](https://swift.org/blog/swift-6.3-released/); [WWDC26 262](https://developer.apple.com/videos/play/wwdc2026/262/). Treat it as 6.3.

### Inferences
- The course should say "Swift 6.4 (Xcode 27)". The one 6.4 change a beginner will definitely hit is the warning for ignored errors in `Task { try ... }`. Everything else from 6.3/6.4 (ownership, `Ref`, `UniqueArray`, `@c`, `@diagnose`, module selectors) is advanced and can be skipped.
- The SE numbers 0516–0532 came from a summarizer reading the swift.org post. The feature names are confirmed by the WWDC transcript, but check the individual SE numbers before printing them.

### Gaps
- Couldn't read the body of the Xcode 27 release notes. Xcode 27.3 RC (27C47) appears in search results, but I couldn't confirm whether it bundles Swift 6.4.x or 6.5. No evidence was found of any Swift 6.5 or 7 release by Dec 2026.

## 2. `if`/`switch` expressions; implicit return

### Takeaway
**CORRECT** (Swift 5.9+, SE-0380). Both examples are valid, and a function whose whole body is a single `if` or `switch` expression can omit `return`.

### Cited Findings
- SE-0380 "if and switch expressions", implemented in Swift 5.9, allows `let x = if … { } else { }` and `switch` as an expression, and allows them as the implicit return of single-expression functions/closures/getters. Each branch must be a single expression, and an `if` expression needs an `else` — [SE-0380](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0380-if-switch-expressions.md) (stable, not re-fetched).
- Apple's WWDC26 sample uses an `if` expression as an implicit function return: `func makeInts(randomized: Bool) -> [256 of Int] { if randomized { InlineArray {…} } else { InlineArray(repeating: 0) } }` — [WWDC26 session 262](https://developer.apple.com/videos/play/wwdc2026/262/) (verified this session).

### Inferences
- `case ..<15:` in the emoji switch is valid (a one-sided range pattern). The switch must be exhaustive, so `default:` is required for Int/Double. If `t` is a `Double`, `..<15` works through literal inference.

### Gaps
- None material.

## 3. Integer overflow traps; `&+`; Int is 64-bit

### Takeaway
Overflow trapping and `&+`: **CORRECT**. "Int is 64-bit on all current Apple platforms": **PARTLY WRONG / UNVERIFIED**. `Int` is the platform word size. It's 64-bit on iPhone, iPad, Mac and Vision Pro, but Apple Watch's `arm64_32` architecture gives a 32-bit `Int`.

### Cited Findings
- Swift's arithmetic operators don't allow overflow by default. Overflow is reported as an error (a runtime trap), and the overflow operators `&+`, `&-` and `&*` wrap — [TSPL: Advanced Operators – Overflow Operators](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/advancedoperators/#Overflow-Operators) (stable, not re-fetched).
- "On a 32-bit platform, Int is the same size as Int32. On a 64-bit platform, Int is the same size as Int64." — [TSPL: The Basics – Integers](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/thebasics/#Int) (stable, not re-fetched).
- WWDC26 transcript: "on a 64-bit device, that's gonna be a two-kilobyte struct", describing `[256 of Int]` — [WWDC26 262](https://developer.apple.com/videos/play/wwdc2026/262/).

### Inferences
- Safer course wording: "Int is 64-bit on iPhone, iPad and Mac (it matches the device's word size)."
- Overflow in a literal or constant expression, like `let x: Int8 = 200`, is a compile-time error, not a runtime crash.

### Gaps
- Didn't verify whether watchOS 27 devices still run `arm64_32` (32-bit Int) or whether newer watches use full arm64. Search didn't cover this.

## 4. `"👋🏽".count == 1`; no Int subscript on String

### Takeaway
**CORRECT** (all modern Swift).

### Cited Findings
- `String.count` counts extended grapheme clusters (`Character`s), so an emoji plus a skin-tone modifier counts as 1. Strings are indexed with `String.Index` (`startIndex`, `index(_:offsetBy:)`), not integers — [TSPL: Strings and Characters](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/stringsandcharacters/) (stable, not re-fetched).
- The WWDC26 transcript describes the new Subprocess `strings()` API as respecting "grapheme cluster boundaries", which reflects the same model — [WWDC26 262](https://developer.apple.com/videos/play/wwdc2026/262/).

### Gaps
- None.

## 5. `if let name { }` / `guard let name else { }` shorthand

### Takeaway
**CORRECT**: Swift 5.7+ (SE-0345).

### Cited Findings
- SE-0345 "if let shorthand for shadowing an existing optional variable", implemented in Swift 5.7. It covers `if let`, `if var`, `guard let`, `guard var` and `while let` — [SE-0345](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0345-if-let-shorthand.md) (stable, not re-fetched).

### Gaps
- None.

## 6. `Int("abc")` → nil; `Int(9.99)` → 9

### Takeaway
**CORRECT**.

### Cited Findings
- `Int(_: String)` is a failable initializer that returns `Int?` (nil for "abc"). `Int(_: Double)` truncates toward zero, so `Int(9.99) == 9` and `Int(-9.99) == -9`. It traps if the value is NaN/infinite or out of range — [TSPL: The Basics – Integer and Floating-Point Conversion](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/thebasics/#Integer-and-Floating-Point-Conversion); [Apple docs: Int init(_:) from Double](https://developer.apple.com/documentation/swift/int/init(_:)-3ixnq) (stable, not re-fetched).

### Inferences
- Worth teaching `Int(exactly: 9.99)`, which returns nil, as the safe alternative. `Int(9.99.rounded())` gives 10.

## 7. Enums without associated values are automatically Equatable and Hashable

### Takeaway
**CORRECT**. Simple enums get Equatable and Hashable implicitly, with no declaration needed. Enums *with* associated values have to declare the conformance, and then it's synthesized if all payloads conform.

### Cited Findings
- TSPL "Adopting a Protocol Using a Synthesized Implementation": enums without associated values get Equatable (and Hashable) automatically, without declaring conformance. Enums with associated values get synthesis only when they declare conformance — [TSPL: Protocols](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/#Adopting-a-Protocol-Using-a-Synthesized-Implementation) (stable, not re-fetched).

### Inferences
- Comparable synthesis for enums without associated values also exists (SE-0266, Swift 5.3), but it must be declared.

## 8. `Identifiable, Hashable, Codable` with `var id = UUID()` vs `let id = UUID()`

### Takeaway
**CORRECT**. With `let id = UUID()`, the compiler warns: *"Immutable property will not be decoded because it is declared with an initial value which cannot be overwritten."* The property is still **encoded**, but on decode it gets a **fresh UUID**, so identity is lost after a save/load round trip. `var id = UUID()` decodes fine.

### Cited Findings
- Exact warning text: "Immutable property will not be decoded because it is declared with an initial value which cannot be overwritten" — [Apple Developer Forums thread 760533](https://developer.apple.com/forums/thread/760533); [SR-11996 (request that led to the warning)](https://bugs.swift.org/browse/SR-11996).
- The warning was added around Xcode 12 after SR-11996. Usual fixes are to make it `var` or set the value in an initializer — [SR-11996](https://bugs.swift.org/browse/SR-11996); [Swift Forums](https://forums.swift.org/t/decodable-warning-unexpectedly-silenced-by-codingkeys-presence/81098).
- Adding an explicit `CodingKeys` enum that includes `id` silences the warning, but the property **still won't be decoded** — [Swift Forums: "Decodable warning unexpectedly silenced by CodingKeys presence"](https://forums.swift.org/t/decodable-warning-unexpectedly-silenced-by-codingkeys-presence/81098).

### Inferences
- In app targets that use default MainActor isolation (Q9), the same `struct Reminder: Codable` can also trigger isolated-conformance errors if it's decoded off the main actor.

### Gaps
- The exact wording of the attached fix-it notes ("Set the initial value via the initializer or explicitly define a CodingKeys enum…", "Make the property mutable instead") is from memory and wasn't confirmed this session.

## 9. Approachable Concurrency, default MainActor isolation, `nonisolated`, `@concurrent`, isolated conformances

### Takeaway
**CORRECT in substance; version details matter.** SE-0466 (default isolation), SE-0461 (`nonisolated(nonsending)` / `@concurrent`) and SE-0470 (isolated conformances) were all implemented in **Swift 6.2**, not 6.4. The compiler default is still **nonisolated**. MainActor-by-default is a per-module/per-target setting that Xcode's new **app** templates turn on (reported from Xcode 26 onward). The classic beginner error is **"Main actor-isolated conformance of 'X' to 'Decodable' cannot be used in nonisolated context."**

### Cited Findings
- SE-0466 (implemented in Swift 6.2): `-default-isolation MainActor|nonisolated`. "If no `-default-isolation` flag is specified, the default isolation for the module is `nonisolated`." SwiftPM has a per-target `defaultIsolation(MainActor.self)` setting. Under MainActor default, unannotated top-level functions, classes, structs and static vars are inferred `@MainActor`. Actors' contents, declarations with explicit isolation, and conformances that inherit `SendableMetatype` aren't — [SE-0466](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0466-control-default-actor-isolation.md) (verified this session).
- SE-0461 (implemented in Swift 6.2; upcoming feature flag `NonisolatedNonsendingByDefault`): "Async functions annotated with `nonisolated(nonsending)` will always run on the caller's actor." "Async functions can be declared to always switch off of an actor to run using the `@concurrent` attribute." — [SE-0461](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md) (verified this session).
- Swift 6.2 post: Approachable Concurrency "lowers the barrier to concurrent programming". Default MainActor isolation is "ideal for scripts, UI code, and other executable targets". `async` functions "run in the caller's execution context, even when called on the main actor" (opt-in upcoming feature) — [Swift 6.2 Released](https://www.swift.org/blog/swift-6.2-released/) (verified this session).
- SE-0470 (implemented in Swift 6.2): isolated conformances are written `extension C: @MainActor Q`, and a conformance can be opted out with `nonisolated Q`. Upcoming flag `InferIsolatedConformances`, recommended alongside MainActor default isolation. Errors quoted: "main-actor-isolated static function '==' cannot satisfy non-isolated requirement 'Equatable.=='"; "cannot use main-actor-isolated conformance of 'MyModelType' to 'Equatable' in [a nonisolated context]" — [SE-0470](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0470-isolated-conformances.md) (verified this session).
- Community reports: the Xcode 26 app template sets default actor isolation to MainActor. The common error is "Main actor-isolated conformance of 'X' to 'Decodable' cannot be used in nonisolated context". Fixes are to mark the type (or its conformance) `nonisolated`, or keep it `@MainActor` and decode on the main actor — [Apple Developer Forums 823570](https://developer.apple.com/forums/thread/823570); [Swift Forums: Approachable Concurrency & Default Actor Isolation](https://forums.swift.org/t/swift-6-2-approachable-concurrency-default-actor-isolation-with-core-data-transformable-type/82323); [Swift Forums: global-actor isolated conformance inference](https://forums.swift.org/t/help-understand-global-actor-isolated-conformance-inference/85043).
- Swift 6.4 / WWDC26 concurrency additions: a warning when a Task's thrown error is silently ignored, `await` in `defer`, `weak let` for Sendable classes, `~Sendable`, `withTaskCancellationShield` — [WWDC26 262](https://developer.apple.com/videos/play/wwdc2026/262/).

### Inferences
- What beginners see in an Xcode 27 app project: everything is implicitly `@MainActor`, so most UI code compiles with no annotations. Problems start when a model type is decoded or used inside a `@concurrent` function, `Task.detached`, an actor, or a background `URLSession`/JSON-decoding helper. A simple fix to teach is to mark pure data models `nonisolated struct Reminder: Codable { … }`.
- The course should call this a **project build setting** ("Default Actor Isolation = MainActor", "Approachable Concurrency = Yes"), not a language-wide default. Swift packages and command-line targets stay nonisolated unless configured.

### Gaps
- Couldn't confirm from Apple's Xcode 27 release notes (page didn't render) that Xcode 27 templates still default to MainActor + Approachable Concurrency. The evidence comes from Xcode 26 reports. Also unconfirmed which upcoming features "Approachable Concurrency" enables in Xcode 27; from memory it includes NonisolatedNonsendingByDefault and InferIsolatedConformances.

## 10. `async let`, `Task {}`, `Task.sleep(for:)`, actors, `try await (a, b)`, `Task.isCancelled`

### Takeaway
**CORRECT.** New for Xcode 27: `Task { try … }` that drops its error now gives a warning (Swift 6.4).

### Cited Findings
- `async let` (SE-0317, Swift 5.5): `async let a = f(); async let b = g(); let (x, y) = try await (a, b)` — [SE-0317](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0317-async-let.md); [TSPL: Concurrency](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/) (stable, not re-fetched).
- `Task.sleep(for: .seconds(1))` uses the Clock/Duration API (SE-0329, Swift 5.7; iOS 16+). It's `try await` because it throws on cancellation — [SE-0329](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0329-clock-instant-duration.md) (stable, not re-fetched).
- `Task.isCancelled` (static) and `Task.checkCancellation()`. WWDC26 mentions `Task.isCancelled` checks and adds `withTaskCancellationShield`, inside which cancellation checks return false — [WWDC26 262](https://developer.apple.com/videos/play/wwdc2026/262/) (verified this session).
- WWDC26: "You'll now get a warning if you silently ignore an error thrown from a Swift Concurrency task…" — [WWDC26 262](https://developer.apple.com/videos/play/wwdc2026/262/) (verified this session).

### Inferences
- Under default MainActor isolation, `Task { }` created from UI code inherits MainActor. It's not a background thread, which beginners often get wrong.

## 11. `@Observable`; SwiftUI `@State` became a macro with lazy class initialization

### Takeaway
**CORRECT (confirmed by Apple).** "Classes stored in @State are now initialized lazily — only once per view lifetime — thanks to State becoming a macro." This is an Xcode 27 / iOS 27-cycle SwiftUI change. Back-deployment is **UNVERIFIED** (secondary sources only).

### Cited Findings
- Apple's WWDC26 SwiftUI guide: "Classes stored in @State are now initialized lazily — only once per view lifetime — thanks to State becoming a macro." — [Apple: What's new in SwiftUI (WWDC26)](https://developer.apple.com/wwdc26/guides/swiftui/) (verified this session; the page gives no back-deployment info).
- Before Xcode 27, an `@Observable` default value's initializer ran every time the view struct was recreated, although SwiftUI kept the first instance — search summary of [DEV Community WWDC26 breakdown](https://dev.to/arshtechpro/wwdc26-whats-new-in-swiftui-a-developers-breakdown-1333) and [Apple Developer Forums 775793](https://developer.apple.com/forums/thread/775793).
- Claimed: back-deployed to iOS 17 / macOS 14 / watchOS 10 / visionOS 1 as long as the app is built with Xcode 27. A possible new diagnostic when a property has a default value *and* is assigned in `init` — secondary only ([nilcoalescing.com article, couldn't be fetched: host blocked](https://nilcoalescing.com/blog/InitializingObservableClassesWithTheStateMacroInXcode27); [DEV Community](https://dev.to/arshtechpro/wwdc26-whats-new-in-swiftui-a-developers-breakdown-1333)).
- `@Observable` macro (Observation, SE-0395, Swift 5.9; iOS 17+). Swift 6.4 adds continuous change notifications for `@Observable` types (SE-0506) — [Swift 6.4 Released](https://swift.org/blog/swift-6.4-released/).

### Inferences
- For beginners, `@State private var model = MyModel()` with an `@Observable` class is now the safe, idiomatic pattern. The "init runs many times" caveat goes away when building with Xcode 27.

### Gaps
- Exact back-deployment and the exact new diagnostic weren't verified from a primary source (the session 269 / 8006 transcripts weren't fetched).

## 12. Typed throws; `try?` returns optional

### Takeaway
**CORRECT.** Typed throws `throws(MyError)` has been available since **Swift 6.0** (Xcode 16), SE-0413. `try?` yields an Optional and flattens nested optionals (SE-0230, Swift 5).

### Cited Findings
- SE-0413 "Typed throws", implemented in Swift 6.0: `func f() throws(MyError)`, `do throws(MyError) { }`. Plain `throws` equals `throws(any Error)` — [SE-0413](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0413-typed-throws.md) (stable, not re-fetched).
- WWDC26 code uses typed throws in the new `Iterable` protocol: `mutating func nextSpan(maximumCount: Int) throws(Failure) -> Span<Element>` — [WWDC26 262](https://developer.apple.com/videos/play/wwdc2026/262/).
- `try?` flattening: SE-0230 (Swift 5) — [SE-0230](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0230-flatten-optional-try.md) (stable, not re-fetched).

### Inferences
- The Swift book still recommends untyped `throws` for most code. Typed throws can be mentioned briefly.

## 13. ARC and `weak`

### Takeaway
**CORRECT.** New in Swift 6.4: `weak let` is allowed (immutable weak reference), which helps Sendable classes.

### Cited Findings
- ARC, `weak` and `unowned` references, and strong reference cycles in closures — [TSPL: Automatic Reference Counting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/) (stable, not re-fetched).
- "you can now change that property to weak let so it's immutable…": `final class Spacecraft: Sendable { weak let dockedAt: SpaceStation? }` — [WWDC26 262](https://developer.apple.com/videos/play/wwdc2026/262/) (verified this session).

### Inferences
- Older course text saying "`weak` must always be `var`" is now outdated for Swift 6.4.

## 14. InlineArray, Span, `@abi`, raw identifiers, etc.: mention or ignore?

### Takeaway
**Ignore for beginners**, or at most give one sentence. All of these are Swift 6.2+ performance/systems features, except raw identifiers, which appear mostly in Swift Testing names.

### Cited Findings
- Swift 6.2: `InlineArray` (fixed-size, inline storage, no heap allocation), `Span` ("safe, direct access to contiguous memory"), raw identifiers (SE-0451) "to customize the names of test functions and suite types" — [Swift 6.2 Released](https://www.swift.org/blog/swift-6.2-released/) (verified this session).
- Swift 6.4 builds on these: `[256 of Int]` InlineArray sugar in examples, borrow/mutate accessors, `Iterable`, `Ref`/`MutableRef`, `UniqueBox`, `UniqueArray`, C/C++ span bridging — [Swift 6.4 Released](https://swift.org/blog/swift-6.4-released/); [WWDC26 262](https://developer.apple.com/videos/play/wwdc2026/262/).
- Swift 6.3: `@c`, module selectors `Module::Name`, `@specialize`, `@inline(always)` — [Swift 6.3 Released](https://swift.org/blog/swift-6.3-released/).
- Small 6.4 syntax change beginners might see: `some P?` / `any P?` without parentheses (SE-0521) — [Swift 6.4 Released](https://swift.org/blog/swift-6.4-released/).

### Inferences
- Recommended mentions for a beginner course: (a) raw identifiers, if the course covers Swift Testing (``@Test func `adds two numbers`()``); (b) the Task ignored-error warning; (c) optionally `weak let`. Skip InlineArray, Span, `@abi` (SE-0476, Swift 6.2, ABI tooling), ownership types, `@c` and `@diagnose`.

### Gaps
- `@abi` wasn't covered by any page read this session. Its SE-0476 / Swift 6.2 attribution is from memory and wasn't verified.
