# SwiftUI, Liquid Glass and SwiftData API fact-check (iOS 27 / macOS 27 SDK, Dec 2026)

How I checked: Apple's DocC JSON for each symbol (`developer.apple.com/tutorials/data/documentation/<path>.json`, the same data that drives `developer.apple.com/documentation/<path>`), Apple's "SwiftUI updates" and "SwiftData updates" pages, the WWDC26 SwiftUI guide, the session 278 page, and a community transcript of session 269. **open-meteo.com, api.open-meteo.com and 9to5mac.com are blocked in this session's network settings**, so item 16 and some of the slider details are not verified here. Labels used: CORRECT, WRONG, PARTLY WRONG, UNVERIFIED. Long-standing APIs I didn't re-fetch are marked "not re-checked".

## 1. Liquid Glass APIs and the transparency setting

### Takeaway
All the course's glass APIs are CORRECT and need iOS/macOS **26.0+** (also tvOS/watchOS 26, but the docs list no visionOS). iOS 27 replaced the iOS 26.1 Clear/Tinted choice with a continuous **Liquid Glass slider**. Apple confirms the slider exists; the details of what it does come only from press coverage.

### Cited Findings
- CORRECT: `glassEffect(_ glass: Glass = .regular, in shape: some Shape = DefaultGlassEffectShape()) -> some View`, iOS/iPadOS/Mac Catalyst/macOS/tvOS/watchOS 26.0. The docs say "SwiftUI uses the regular variant by default along with a Capsule shape", so `.glassEffect()` with no arguments gives a capsule — [Apple docs](https://developer.apple.com/documentation/swiftui/view/glasseffect(_:in:))
- CORRECT: `Glass.tint(_ color: Color?) -> Glass` and `Glass.interactive(_ isEnabled: Bool = true) -> Glass`, both 26.0. So `.glassEffect(.regular.tint(.orange).interactive(), in: .rect(cornerRadius: 16))` is valid — [Glass](https://developer.apple.com/documentation/swiftui/glass), [tint](https://developer.apple.com/documentation/swiftui/glass/tint(_:)), [interactive](https://developer.apple.com/documentation/swiftui/glass/interactive(_:))
- CORRECT: `GlassEffectContainer` (26.0) is "A view that combines multiple Liquid Glass shapes into a single shape that can morph individual shapes into one another". The `spacing:` initializer was not re-checked separately — [Apple docs](https://developer.apple.com/documentation/swiftui/glasseffectcontainer)
- CORRECT: `.buttonStyle(.glass)` (`GlassButtonStyle`) and `.buttonStyle(.glassProminent)` (`GlassProminentButtonStyle`), 26.0 on all platforms including macOS — [glass](https://developer.apple.com/documentation/swiftui/primitivebuttonstyle/glass), [glassProminent](https://developer.apple.com/documentation/swiftui/primitivebuttonstyle/glassprominent)
- WWDC26 (session 269): Liquid Glass "has a refined look" and "automatically responds to the new Liquid Glass slider to adjust its tint". "Apps gain this look without having to change a single line of code!" On macOS, custom glass can be marked interactive, and `appearsActive` can reduce opacity when the window is inactive — [session 269 transcript (community copy)](https://github.com/ivan-magda/wwdc26-notes/blob/main/sessions/269-what-s-new-swiftui/transcript.md); [Apple session page](https://developer.apple.com/videos/play/wwdc2026/269/)
- Slider (press reports only): Settings > Appearance > Liquid Glass. It is a continuous slider from very clear to fully tinted, with Apple's default at the midpoint, and it "replaces the older Clear and Tinted choice". It also appears during setup and on iPadOS 27. Beta 5 reportedly allowed more transparency — [MacRumors how-to](https://www.macrumors.com/how-to/ios-27-tone-down-liquid-glass-transparency/), [9to5Mac](https://9to5mac.com/2026/06/15/ios-27-adds-new-liquid-glass-slider-on-iphone-heres-what-it-lets-you-do/), [9to5Mac beta 5](https://9to5mac.com/2026/08/11/ios-27-beta-5-lets-you-make-liquid-glass-more-transparent-than-ever/), [Tom's Guide](https://tomsguide.com/phones/iphones/ios-27-has-a-hidden-liquid-glass-slider-here-is-how-to-find-and-use-it) (search snippets only; I couldn't fetch the pages)
- One article title says the slider is also on macOS 27: "How to change the Liquid Glass level in iOS 27 and macOS 27" — [iDownloadBlog](https://www.idownloadblog.com/2026/06/18/adjust-liquid-glass-ios-macos/) (title only)

### Inferences
- The course can say "standard controls adopt Liquid Glass automatically when you build with the iOS 26+ SDK (Xcode 26+)". Session 269 repeats this for the refined iOS 27 look.
- Course wording should be: "iOS 26.1 added a Clear/Tinted choice. iOS 27 replaced it with a slider." Do not say the setting is new in iOS 27 with nothing before it.
- Custom glass needs no extra code to follow the slider. The course should not hard-code opacity values to fake glass.

### Gaps
- I didn't re-fetch Apple's HIG / "Adopting Liquid Glass" guidance that glass belongs on the controls/navigation layer, not on content. It's widely documented, but not re-checked here.
- The exact iOS 26.1 menu path for Clear/Tinted (I believe Settings > Display & Brightness > Liquid Glass) was not verified. 9to5mac.com is blocked here.
- I didn't verify whether Apple's newsroom or release notes name the slider officially.

## 2–3. TabView/Tab and ContentUnavailableView

### Takeaway
All CORRECT. `Tab` needs iOS 18 / macOS 15. `ContentUnavailableView` and `.search(text:)` need iOS 17 / macOS 14.

### Cited Findings
- `struct Tab<Value, Content, Label>`: iOS 18.0, macOS 15.0, watchOS 11, tvOS 18, visionOS 2 — [Apple docs](https://developer.apple.com/documentation/swiftui/tab)
- New in iOS 27: `TabRole.prominent` places one tab in a separate trailing position. If no tab is marked `.prominent`, a `.search` tab may get the prominent look — [Apple docs](https://developer.apple.com/documentation/swiftui/tabrole/prominent); [SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui)
- `ContentUnavailableView<Label, Description, Actions>`: iOS 17.0, macOS 14.0 — [Apple docs](https://developer.apple.com/documentation/swiftui/contentunavailableview)
- `static func search(text: String)`: iOS 17 / macOS 14 — [Apple docs](https://developer.apple.com/documentation/swiftui/contentunavailableview/search(text:))

### Gaps
- The exact initializer spellings (`init(_:systemImage:description:)` and the `label:description:actions:` closure form) were not re-fetched. They have existed since iOS 17.

## 4. sensoryFeedback

### Takeaway
PARTLY WRONG if the course implies haptics on Mac. `.sensoryFeedback(.success, trigger:)` compiles on macOS 14+, but `.success` only plays on iOS and watchOS. On Mac it does nothing.

### Cited Findings
- `sensoryFeedback<T: Equatable>(_ feedback: SensoryFeedback, trigger: T)`: iOS 17, macOS 14, watchOS 10, tvOS 17, visionOS 26 — [Apple docs](https://developer.apple.com/documentation/swiftui/view/sensoryfeedback(_:trigger:))
- `.success` and `.impact`: "Only plays feedback on iOS and watchOS." `.alignment`: "Only plays feedback on iOS and macOS." — [success](https://developer.apple.com/documentation/swiftui/sensoryfeedback/success), [impact](https://developer.apple.com/documentation/swiftui/sensoryfeedback/impact), [alignment](https://developer.apple.com/documentation/swiftui/sensoryfeedback/alignment)

## 5. contentTransition and symbolEffect

### Takeaway
CORRECT.

### Cited Findings
- `contentTransition(_:)` and `ContentTransition.numericText(countsDown: Bool = false)`: iOS 16 / macOS 13 — [contentTransition](https://developer.apple.com/documentation/swiftui/view/contenttransition(_:)), [numericText](https://developer.apple.com/documentation/swiftui/contenttransition/numerictext(countsdown:))
- `symbolEffect(_:options:value:)` for discrete effects such as `.bounce`: iOS 17 / macOS 14 — [Apple docs](https://developer.apple.com/documentation/swiftui/view/symboleffect(_:options:value:))

### Gaps
- `.contentTransition(.symbolEffect(.replace))` (iOS 17 / macOS 14) was not re-fetched.

## 6. Shapes, backgrounds and clipping

### Takeaway
`.clipShape(.rect(cornerRadius:))` is CORRECT, and it is now the replacement for `.cornerRadius()`.

### Cited Findings
- `clipShape(_:style:)`: iOS 13 / macOS 10.15 — [Apple docs](https://developer.apple.com/documentation/swiftui/view/clipshape(_:style:))
- `cornerRadius(_:antialiased:)` is marked deprecated, with "Use clipShape(_:style:) or fill(style:)…" — [Apple docs](https://developer.apple.com/documentation/swiftui/view/cornerradius(_:antialiased:))

### Gaps
- These were not re-checked: `.background(_:in:)` with `.orange.gradient`, `.background(.background.secondary, in:)` and `ShapeStyle.opacity(_:)`. All are established iOS 15–17 / macOS 12–14 APIs (`.secondary` hierarchical styles on `BackgroundStyle` need iOS 17 / macOS 14).

## 7. horizontalSizeClass and ViewThatFits

### Takeaway
"horizontalSizeClass is unavailable on macOS" is WRONG per current docs. It is listed for macOS 10.15+ and back-deployed (`@backDeployed(before: macOS 14.0…)`). `ViewThatFits` is CORRECT: iOS 16 / macOS 13.

### Cited Findings
- `var horizontalSizeClass: UserInterfaceSizeClass?` lists macOS 10.15, iOS 13, watchOS 6, tvOS 13, visionOS 1, with `@backDeployed(before: macOS 14.0, tvOS 17.0, watchOS 10.0)` — [Apple docs](https://developer.apple.com/documentation/swiftui/environmentvalues/horizontalsizeclass)
- `ViewThatFits`: iOS 16 / macOS 13 — [Apple docs](https://developer.apple.com/documentation/swiftui/viewthatfits)
- Session 278 (WWDC26) tells developers to "Use size classes instead [of idiom] to handle sizing constraints" — [Apple session 278](https://developer.apple.com/videos/play/wwdc2026/278/)

### Gaps
- Which value macOS actually reports (nil or `.regular`) is not stated in the docs. Don't make the course depend on it on Mac; use `ViewThatFits` or geometry instead.

## 8. Resizable iPhone apps in iOS 27

### Takeaway
CORRECT with a precise scope. In iOS 27, iPhone apps become **fully resizable in two places: iPhone Mirroring on Mac, and iPhone-only apps running on iPad**. They still run with the phone idiom. On the iPhone itself apps stay full screen, and the foldable-iPhone angle is speculation.

### Cited Findings
- "When people use iPhone Mirroring on the Mac, they can fully resize the iPhone window… an iPhone-only app running on iPad will be fully resizable like any other iPad app… it will still run under the phone user interface idiom." — [WWDC26 session 278 "Modernize your UIKit app"](https://developer.apple.com/videos/play/wwdc2026/278/)
- "UIRequiresFullscreen is honored on iPhone in resizable environments starting in iOS 27… no longer opts your app fully out of resizing. Instead, it enables discrete resizing that honors your supported interface orientations." — [session 278](https://developer.apple.com/videos/play/wwdc2026/278/)
- Testing: there is a resizable simulator in the new **Device Hub** app, and Xcode 27 Previews have resize handles ("enter resize mode") — [session 278](https://developer.apple.com/videos/play/wwdc2026/278/); [session 269 transcript](https://github.com/ivan-magda/wwdc26-notes/blob/main/sessions/269-what-s-new-swiftui/transcript.md)
- MacRumors links this to a foldable iPhone. That is speculation, not an Apple statement — [MacRumors](https://macrumors.com/2026/06/08/ios-27-hints-at-foldable-iphone-with-app-resizability-push)

## 9. WWDC26 SwiftUI changes (names verified against Apple docs)

### Takeaway
Most of the course's names are right. One is WRONG: Apple's docs name the modifier **`toolbarMinimizationBehavior(_:for:)`**, not `toolbarMinimizeBehavior` (the WWDC guide and the speech used the shorter form). ViewBuilder is **not renamed**: `ContentBuilder` is a typealias for `ViewBuilder` and replaces the type-specific builders.

### Cited Findings
- **@State macro:** "Build your project in Xcode 27 or later so that the @State attribute uses the State() macro… This change only initializes and stores your property once when it's a class." `macro State()` lists iOS 13 / macOS 10.15, so it works with any deployment target when you build with Xcode 27. With Xcode 26 or earlier, the property wrapper is used — [SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui), [State() macro](https://developer.apple.com/documentation/swiftui/state()), [State](https://developer.apple.com/documentation/swiftui/state)
- Source break: if a `@State` var has a default value *and* is assigned in `init`, Xcode 27 shows a use-before-initialization error. The fix is to remove the default value — [session 269 transcript](https://github.com/ivan-magda/wwdc26-notes/blob/main/sessions/269-what-s-new-swiftui/transcript.md)
- **ContentBuilder:** `typealias ContentBuilder = ViewBuilder`, listed back to iOS 13 / macOS 10.15. It is the "unified replacement for type-specific builders like ToolbarContentBuilder and CommandsBuilder". The WWDC guide: "Build times in Xcode 27 improve significantly through changes to ViewBuilder, now exposed as ContentBuilder" — [ContentBuilder](https://developer.apple.com/documentation/swiftui/contentbuilder), [SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui), [WWDC26 SwiftUI guide](https://developer.apple.com/wwdc26/guides/swiftui/)
- **Toolbar minimization:** `toolbarMinimizationBehavior(_ behavior: ToolbarMinimizationBehavior, for bars: ToolbarPlacement...)`, iOS/macOS/etc. 27.0. Example: `.toolbarMinimizationBehavior(.onScrollDown, for: .navigationBar)` — [Apple docs](https://developer.apple.com/documentation/swiftui/view/toolbarminimizationbehavior(_:for:)). The WWDC26 guide and the session audio say "toolbarMinimizeBehavior" — [guide](https://developer.apple.com/wwdc26/guides/swiftui/). That name returns 404 in the docs.
- Other toolbar APIs: `ToolbarContent.visibilityPriority(_:)`, `ToolbarOverflowMenu`, `ToolbarItemPlacement.topBarPinnedTrailing` — [SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui)
- **Reordering in any container:** `DynamicViewContent.reorderable()` on `ForEach` plus `reorderContainer(for:isEnabled:move:)` on a List, stack, grid or custom layout. iOS/macOS/watchOS/visionOS 27.0, not tvOS. It also brings reordering to watchOS for the first time — [reorderable()](https://developer.apple.com/documentation/swiftui/dynamicviewcontent/reorderable()), [reorderContainer](https://developer.apple.com/documentation/swiftui/view/reordercontainer(for:isenabled:move:)), [guide](https://developer.apple.com/wwdc26/guides/swiftui/)
- **Swipe actions outside List:** `swipeActions(edge:allowsFullSwipe:content:onPresentationChanged:)` plus `swipeActionsContainer()`, 27.0, no tvOS — [swipeActionsContainer](https://developer.apple.com/documentation/swiftui/view/swipeactionscontainer()), [SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui)
- **Documents:** `ReadableDocument` / `WritableDocument` (URL-based, asynchronous, progress via Foundation `Subprogress`), `DocumentReader` / `DocumentWriter`, `FileWrapperDocumentReader/Writer`, `URLDocumentConfiguration`, `DocumentCreationSource` plus `NewDocumentButton` — [SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui), [guide](https://developer.apple.com/wwdc26/guides/swiftui/)
- **AsyncImage:** "now supports standard HTTP caching by default, respecting server cache headers without any code changes". New `asyncImageURLSession(_:)` and `AsyncImage(request:scale:…)` initializers — [guide](https://developer.apple.com/wwdc26/guides/swiftui/), [SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui)
- **Alerts and confirmation dialogs:** new `item:` and `error:` overloads, e.g. `alert(_:item:actions:)` and `alert(error:actions:)` — [SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui)
- Other: `NavigationTransition.crossFade` for sheets. Gesture input kinds (`GestureInputKinds`). Xcode 27 adds agent "skills" that apply SwiftUI conventions — [SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui), [guide](https://developer.apple.com/wwdc26/guides/swiftui/)

### Inferences — what a beginner course should include, by priority
1. @State is a macro: initialize classes in place, and don't give a default value *and* assign in `init`.
2. Liquid Glass comes for free with standard controls, and the user's slider affects how it looks.
3. Resizable iPhone apps: test with Preview resize handles and the Device Hub simulator, and use size classes or `ViewThatFits`, not the device idiom.
4. `toolbarMinimizationBehavior(.onScrollDown, for: .navigationBar)`.
5. `reorderable()` / `reorderContainer` and `swipeActionsContainer()` for non-List layouts.
6. AsyncImage now caches by default.
7. `alert(_:item:)`.
8. `TabRole.prominent`.
Mention ContentBuilder only briefly. Beginners rarely write builders, and existing `@ViewBuilder` code keeps working.

## 10. Navigation, scenes and Mac commands

### Takeaway
CORRECT. `Settings` is macOS-only (macOS 11). `NavigationView` is now marked deprecated in favor of `NavigationStack` / `NavigationSplitView`.

### Cited Findings
- `Settings` scene: macOS 11.0 only — [Apple docs](https://developer.apple.com/documentation/swiftui/settings)
- `defaultSize(width:height:)`: macOS 13, iOS/iPadOS 17, visionOS 1, no watchOS/tvOS — [Apple docs](https://developer.apple.com/documentation/swiftui/scene/defaultsize(width:height:))
- `onDelete(perform:)` (on `DynamicViewContent`/`ForEach`): available on macOS 10.15+ — [Apple docs](https://developer.apple.com/documentation/swiftui/dynamicviewcontent/ondelete(perform:))
- `NavigationView` is deprecated: "Use NavigationStack and NavigationSplitView…" — [Apple docs](https://developer.apple.com/documentation/swiftui/navigationview)

### Gaps
- These were not re-checked: `NavigationLink(value:)` / `.navigationDestination(for:)` (iOS 16 / macOS 13), `NavigationSplitView` collapsing to a stack on compact iPhone, `.commands { CommandMenu }`, `.keyboardShortcut("n")` (adds ⌘ by default), and `.contextMenu`.
- On Mac, `onDelete` has no swipe gesture. I didn't verify whether the Delete key triggers it automatically. Safer course advice: add a `contextMenu` Delete button.

## 11. SwiftData

### Takeaway
The basics haven't changed: iOS 17 / macOS 14. WWDC26 added sectioned queries, `.codable` attribute storage, `ResultsObserver` and `HistoryObserver`. Nothing in the course's list is deprecated.

### Cited Findings
- SwiftData framework: iOS 17, macOS 14, watchOS 10, tvOS 17, visionOS 1 — [Apple docs](https://developer.apple.com/documentation/swiftdata)
- `ModelConfiguration(_ name: String? = nil, schema: Schema? = nil, isStoredInMemoryOnly: Bool = false, allowsSave: Bool = true, groupContainer: .automatic, cloudKitDatabase: .automatic)`. So `ModelConfiguration(isStoredInMemoryOnly: true)` is CORRECT — [Apple docs](https://developer.apple.com/documentation/swiftdata/modelconfiguration/init(_:schema:isstoredinmemoryonly:allowssave:groupcontainer:cloudkitdatabase:))
- June 2026 changes: query macros take a `sectionBy` parameter (see `AdditionalQueryMacros`). `Schema.Attribute.Option.codable` (iOS/macOS 27) stores any `Codable` type, including types you don't control. `ResultsObserver` (iOS/macOS 27) gives Observable live results for a fetch from local, other-context and CloudKit changes. `HistoryObserver` observes remote changes — [SwiftData updates](https://developer.apple.com/documentation/updates/swiftdata), [codable](https://developer.apple.com/documentation/swiftdata/schema/attribute/option/codable), [ResultsObserver](https://developer.apple.com/documentation/swiftdata/resultsobserver)
- June 2025 (iOS 26): model inheritance through `@Model` — [SwiftData updates](https://developer.apple.com/documentation/updates/swiftdata)

### Gaps
- These were not re-checked this session, but they are standard since iOS 17: `@Model final class`, `[Date]` stored arrays, computed properties not persisted, `.modelContainer(for:)` / `inMemory: true`, `@Query(sort:order:)`, `@Query(filter: #Predicate…)`, `@Environment(\.modelContext)`, autosave on by default in the SwiftUI container, and `@Bindable var note: Note`.

## 12–15. Other APIs and outdated APIs to avoid

### Takeaway
`keyboardType` is iOS-family only, so wrap it in `#if os(iOS)` for Mac targets. `.foregroundColor` and `.cornerRadius()` are now marked deprecated. `ObservableObject`, `@Published` and `@StateObject` are **not** deprecated, but `@Observable` is the modern approach.

### Cited Findings
- `keyboardType(_:)`: iOS 13, iPadOS, Mac Catalyst, tvOS, visionOS. **No macOS, no watchOS** — [Apple docs](https://developer.apple.com/documentation/swiftui/view/keyboardtype(_:))
- `foregroundColor(_:)`: the DocC data lists `deprecatedAt: 27.3` on all platforms, `renamed: foregroundStyle(_:)` — [Apple docs](https://developer.apple.com/documentation/swiftui/view/foregroundcolor(_:)); replacement `foregroundStyle(_:)` iOS 15 / macOS 12 — [Apple docs](https://developer.apple.com/documentation/swiftui/view/foregroundstyle(_:))
- `cornerRadius(_:antialiased:)` and `NavigationView`: also listed `deprecatedAt: 27.3` — [cornerRadius](https://developer.apple.com/documentation/swiftui/view/cornerradius(_:antialiased:)), [NavigationView](https://developer.apple.com/documentation/swiftui/navigationview)
- `ObservableObject` (iOS 13) and `StateObject` (iOS 14 / macOS 11): no deprecation listed — [ObservableObject](https://developer.apple.com/documentation/combine/observableobject), [StateObject](https://developer.apple.com/documentation/swiftui/stateobject)
- `AsyncImage`: iOS 15 / macOS 12, with caching by default in the iOS 27 SDK — [Apple docs](https://developer.apple.com/documentation/swiftui/asyncimage)

### Inferences
- The same "27.3" value on three long-deprecated-in-spirit APIs suggests Apple formalized these deprecations in the 27.x SDK (these were previously "soft"/future deprecations). Warnings may appear only with a 27.3+ SDK. Treat the exact version as the docs' value, not independently confirmed.

### Gaps
- These were not re-checked: `@AppStorage`, `.task(id:)` cancel-and-restart, `.refreshable`, `.searchable(text:)`, `localizedStandardContains` inside `#Predicate`, `TextField(value:format: .currency(code:))`, `Text(_:format:)`, `Text("\(x, specifier: "%.2f")")`, and `Self._printChanges()` (underscored, so not in public docs; the doc pages return 404) and `.border(.red)`. All are long-standing and I expect them to be correct, but they were not verified this session.

## 16. Open-Meteo API

### Takeaway
UNVERIFIED this session: open-meteo.com and api.open-meteo.com are blocked by the session's network settings. From prior knowledge (not checked live), the course's parameter names match the current API.

### Cited Findings
- The official repo's README example uses `https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&hourly=temperature_2m`, confirming the endpoint and `temperature_2m` naming — [open-meteo GitHub](https://github.com/open-meteo/open-meteo)

### Gaps
- Not verified live (all from prior knowledge): `current=temperature_2m,weather_code,wind_speed_10m`; `daily=temperature_2m_max,temperature_2m_min,weather_code`; `timezone=auto` (resolves the local zone from the coordinates, so daily times are local); response top-level keys `latitude`, `longitude`, `utc_offset_seconds`, `timezone`, `current_units`, `current` (with `time`, `interval`, values), `daily_units`, `daily` (parallel arrays with `time`); default wind unit km/h; WMO groups 0 clear; 1–3 mainly clear / partly cloudy / overcast; 45, 48 fog; 51/53/55 drizzle; 56/57 freezing drizzle; 61/63/65 rain; 66/67 freezing rain; 71/73/75 snow; 77 snow grains; 80/81/82 rain showers; 85/86 snow showers; 95 thunderstorm; 96/99 thunderstorm with hail. Recheck against https://open-meteo.com/en/docs before publishing. Note that the older `weathercode` / `windspeed_10m` spellings without an underscore are legacy.
