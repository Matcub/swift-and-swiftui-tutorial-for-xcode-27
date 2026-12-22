# Xcode 27 beginner workflow — fact check (state as of 21 Dec 2026)

Source key (all Apple primary unless marked):
- RN27 = Xcode 27 Release Notes — https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes (text read via https://developer.apple.com/tutorials/data/documentation/xcode-release-notes/xcode-27-release-notes.md). This page covers 27.0 and still contains some beta-cycle wording (e.g. "Xcode 27 Beta 5 adds a preview…"); items listed under "Resolved Issues" are bugs from the beta that are fixed in the shipping release.
- RN27.3 = Xcode 27.3 Release Notes — https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes (text read via https://developer.apple.com/tutorials/data/documentation/xcode-release-notes/xcode-27_3-release-notes.md)
- REL = Apple Developer Releases — https://developer.apple.com/news/releases/
- DOC-* = Xcode documentation articles on developer.apple.com/documentation/xcode/… (current 2026 versions)

## 1. Installation, first launch, Components, minimum macOS, current version

### Takeaway
The current shipping release is **Xcode 27.3 (27C47), released 14 Dec 2026**. Xcode 27 needs **macOS Tahoe 26.6 or later** and runs **only on Apple silicon Macs**. Components settings is still the place for platforms. The Mac App Store install route and the first-launch platform picker were NOT confirmed this round (UNVERIFIED).

### Cited Findings
- Release timeline: Xcode 27.0 (27A266a) 14 Sep 2026; 27.1 (27A9275) 15 Oct 2026; 27.2 (27B52) 29 Oct 2026; **27.3 (27C47) 14 Dec 2026**, the latest non-beta. Betas 1–6 ran 8 Jun to 24 Aug 2026. — [REL](https://developer.apple.com/news/releases/)
- "Xcode 27 requires a Mac running macOS Tahoe 26.6 or later." The 27.3 notes say the same. — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes); [RN27.3](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes)
- "Xcode 27 will only install and run on Apple silicon Macs." — [RN27, Intel Deprecation](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Xcode 27 includes Swift 6.4 and supports on-device debugging on iOS 17 and later, tvOS 17+, watchOS 10+ and visionOS. — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- The Components settings pane still exists. The notes mention "Xcode Settings > Components". Docs say to install a missing platform with the **Get** button on the new-project banner or next to the "Any [Platform] Device" run destination, "Otherwise, manage downloads in the Components settings later." — [RN27, Interface Builder](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes); [DOC Creating an Xcode project](https://developer.apple.com/documentation/xcode/creating-an-xcode-project-for-an-app); [DOC Running your app](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices)
- Agents (Claude Agent, Codex and others) are also downloads managed through Components. — [DOC Setting up coding intelligence](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence)
- Command-line or developer-site download: "Xcode is now available as an Apple Encrypted Archive (.aea)… Xcode 27.3 is the final release supporting the .xip format." — [RN27.3](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes)

### Inferences
- Course fix: "Requires macOS Tahoe 26.6 or later on an Apple silicon Mac (Intel Macs cannot run Xcode 27). Current version: Xcode 27.3 (Dec 2026)." The course should not hard-code a point version. Apple ships x.y updates about every 1–2 months; iOS/macOS 27.4 betas started 15 Dec 2026.

### Gaps
- I did not fetch the Mac App Store listing (apps.apple.com does not resolve from this session), so "install from the Mac App Store" is UNVERIFIED for 27.x. It has historically been correct.
- The exact first-launch platform-selection dialog for Xcode 27 is UNVERIFIED. No 2026 doc describing it was read.

## 2. Sign-in: Accounts pane name; "Apple Account" vs "Apple ID"

### Takeaway
**Partly WRONG.** Current Apple docs call the settings pane **"Apple Accounts"** (Xcode > Settings > Apple Accounts), not "Accounts". The wording is "Apple Account", not "Apple ID".

### Cited Findings
- "First, sign in with your Apple Developer Program or personal Apple Account in Xcode > Settings > Apple Accounts." — [DOC Running your app on simulated or physical devices](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices)
- New-project sheet: "If your account doesn't appear, choose Add an Account to enter your credentials in Apple Accounts settings." — [DOC Creating an Xcode project for an app](https://developer.apple.com/documentation/xcode/creating-an-xcode-project-for-an-app)

### Inferences
- Course fix: "Xcode → Settings → Apple Accounts → + (add) → sign in with your Apple Account." The Team pop-up's "Add an Account…" item is a shortcut to the same pane.

### Gaps
- The exact label of the account-type choice after clicking + in Xcode 27 was not seen in a primary source (UNVERIFIED).

## 3. New project flow and options

### Takeaway
**Changed / partly WRONG.** Xcode 27 has a quick path: choose **App** from the Welcome window's New Project pop-up, or **File > New > Project** and select **App**. This creates the project immediately. You name it later with **File > Save Project**. The classic template sheet (Multiplatform tab → App → options) now sits behind **"Choose Template"**. Apple's options sheet documents Product Name, Team, Organization Identifier and "other options… such as SwiftUI for the interface and Swift for the language". Storage and Testing System were not confirmed for 27.

### Cited Findings
- "On the Welcome to Xcode window… choose App from the New Project pop-up menu or choose File > New > Project and select App from anywhere in Xcode." Then: "To save your code changes, choose File > Save Project, and in the sheet that appears, enter the project name in the Save As field and click Save. To use a different name for the app, toggle off Rename Target." — [DOC Creating an Xcode project](https://developer.apple.com/documentation/xcode/creating-an-xcode-project-for-an-app)
- Template path: "choose Choose Template from the New Project pop-up menu or choose File > New > Project and then click Choose Template… select Multiplatform for an app that runs on all platforms or a specific platform, such as iOS or macOS. Then select a template under Application." — [same](https://developer.apple.com/documentation/xcode/creating-an-xcode-project-for-an-app)
- "Choose options for your new project" sheet: product name; "Optionally, choose an account from the Team pop-up menu"; organization identifier, used to build the bundle identifier; "Choose other options from pop-up menus below depending on the template you select, such as SwiftUI for the interface and Swift for the language." — [same](https://developer.apple.com/documentation/xcode/creating-an-xcode-project-for-an-app)
- Xcode 27.2 reportedly introduced a JSON-based project format (.xcproj). — search-result summary only; my direct fetch of the 27.2 release notes returned no body text (https://developer.apple.com/documentation/xcode-release-notes/xcode-27_2-release-notes). Treat as UNVERIFIED.

### Inferences
- The ⇧⌘N shortcut for File > New > Project is long-standing, but I did not re-confirm it for 27.
- For beginners, the course should show both paths: (a) quick "App" plus Save Project, and (b) Choose Template → Multiplatform → App when they want to set Product Name, Team and Organization Identifier up front.

### Gaps
- Whether "Storage (None/SwiftData/Core Data)" and "Testing System (Swift Testing / XCTest + UI tests / None)" are still the exact labels in Xcode 27 is UNVERIFIED. No 2026 primary source lists them. They were the Xcode 16/26 labels.

## 4. Default actor isolation = MainActor and Approachable Concurrency in new projects

### Takeaway
**UNVERIFIED for Xcode 27.** No Xcode 27 Apple source says the template defaults changed or stayed the same. One blog says the defaults carry over unchanged. One related Apple fix: code inside #Preview now explicitly runs on the main actor.

### Cited Findings
- "Fixed: Code inside #Preview now explicitly runs on the main actor, so it can call main-actor-isolated APIs without producing concurrency warnings or runtime check failures." — [RN27, Previews](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- (Blog, secondary) A search summary says Xcode 27 templates keep the Xcode 26 defaults (Default Actor Isolation = MainActor, Approachable Concurrency = Yes). — [blakecrosley.com, Xcode 27 Is Out](https://blakecrosley.com/blog/xcode-27-release) (not opened directly; blog only)
- Xcode 26 baseline (secondary): new projects default to MainActor isolation plus approachable concurrency, set under Build Settings → Swift Compiler – Concurrency. — [Donny Wals](https://www.donnywals.com/setting-default-actor-isolation-in-xcode-26/); [SwiftLee](https://www.avanderlee.com/concurrency/default-actor-isolation-in-swift-6-2/)

### Inferences
- The RN27 notes list no template concurrency change, which suggests the 26 defaults continue. This is inference only. Ask the course author to check Build Settings in a fresh 27.3 project.

### Gaps
- No Apple primary source for the Xcode 27 template defaults.

## 5. Window areas and keyboard shortcuts

### Takeaway
**Mostly UNVERIFIED** (no 2026 shortcut reference was read). One layout change is confirmed: the coding assistant moved out of the navigator into the editor area. Shortcuts that depended on a navigator slot for the assistant may have shifted.

### Cited Findings
- "The coding assistant has moved out of the navigator into the editor area, with a completely redesigned conversation transcript." There is also a toolbar "New Conversation" button. — [RN27, Coding Intelligence](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Canvas: holding Command now sends zoom and scroll to the canvas. You can switch this off with "Send Command-Modified Input to Canvas" in the Editor > Canvas menu. "If the canvas isn't open, choose Editor > Canvas." — [RN27, Previews](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes); [DOC Playground macro](https://developer.apple.com/documentation/xcode/running-code-snippets-using-the-playground-macro)
- Main window areas are still named toolbar, navigator area, editor area, canvas area, debug area and inspector area, and there is a "Hide or show the Inspectors" toolbar button. — [DOC Creating an Xcode project](https://developer.apple.com/documentation/xcode/creating-an-xcode-project-for-an-app)
- "Use Selection for Find (Cmd-E)" is still referenced. — [RN27, Source Editor](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)

### Inferences
- In Xcode 26 the coding assistant took the first navigator slot, which shifted ⌘1…⌘9. In Xcode 27 the assistant has left the navigator, so the old numbering may have returned. **Do not publish the ⌘1/⌘4/⌘5 mapping without checking the View > Navigators menu in 27.3.**

### Gaps
- None of ⌘0, ⌘1, ⌘4, ⌘5, ⌥⌘↩, ⌥⌘0, ⇧⌘Y, ⌥⌘P, ⇧⌘L, ⇧⌘O, ⌃I, ⇧⌘K, ⌘U or ⌘I was confirmed from an Xcode 27 source. Apple's keyboard-shortcut help page was not fetched.

## 6. Device Hub

### Takeaway
**New in Xcode 27 (CORRECT that it exists).** Device Hub is the app that manages and displays both simulators and paired physical devices. Simulators "run within Device Hub", replacing the separate Simulator app window. Open it with **Xcode > Open Developer Tool > Device Hub** or **Manage Devices…** in the run-destination pop-up. It opens automatically in a compact window when you run on a simulator. It has a **resize mode** for apps built with the iOS 27 SDK, and it handles device pairing, including wireless pairing for iOS 27 devices.

### Cited Findings
- "Use Device Hub to add specific simulator configurations and pair physical devices… To open Device Hub from Xcode without running your app, choose Manage Devices… from the run destination pop-up menu or choose Xcode > Open Developer Tool > Device Hub. Otherwise, when you run your app on a simulator, Device Hub opens a compact window that you can expand to show the sidebar." — [DOC Managing your simulated and physical devices in Device Hub](https://developer.apple.com/documentation/xcode/managing-your-simulated-and-physical-devices-in-device-hub)
- "Be aware that simulators run within Device Hub on your Mac…" To add physical devices to the run-destination menu, "choose Manage Devices and then use Device Hub to pair devices." For a physical device you can mirror its screen: "select the device in the sidebar and click View Screen." — [DOC Running your app](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices)
- Adding a simulator: click + at the top of the sidebar → choose a device under Simulators → name, OS version, model → Create. Remove a simulator by Control-clicking it → Remove. — [DOC Device Hub](https://developer.apple.com/documentation/xcode/managing-your-simulated-and-physical-devices-in-device-hub)
- Resize mode exists. Entering it with an app linked against iOS 26 or an earlier SDK "is unsupported" (fixed during the beta so it is now blocked). — [RN27, Device Hub Resolved Issues](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Wireless pairing: "click the + button in Device Hub's sidebar then select 'Pair Nearby Device…'" (iOS/iPadOS/watchOS 27+). — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Screenshots: Device Hub honors a saved Simulator screenshot location (com.apple.dt.devices screenCaptureLocation, then com.apple.iphonesimulator ScreenShotSaveLocation, then the system default). — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Limits in 27.0: no two-finger touch (27.3 adds Option-drag to simulate two-finger gestures on iPhone/iPad). Input interactions need iOS 18+ or macOS 15+ and similar. Device Hub supports simulators for iOS 17 and later (forum report). — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes); [RN27.3](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes); [Apple Developer Forums](https://developer.apple.com/forums/thread/841723)
- 27.3 adds drag-and-drop: drop a .app or .ipa to install it, drop a link to open it, or drop a file to save it to Files on iOS simulators. — [RN27.3](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes)
- Mac mouse and trackpad scrolling, pinching and rotating now drive UIKit on devices and simulators. — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- (Blog) Device Hub replaces Simulator.app, and tools that opened "Simulator.app" by name broke. — [Expo blog](https://expo.dev/blog/xcode-27-device-hub-expo-device-hub); [Michael Tsai](https://mjtsai.com/blog/2026/06/25/xcode-27s-device-hub/) (WWDC beta era); WWDC26 session 260 — https://developer.apple.com/videos/play/wwdc2026/260

### Inferences
- Pairing, run destinations, device info and screen viewing, the jobs of the old Window > Devices and Simulators window and Simulator.app, are now documented in Device Hub. Course fix: replace "Window → Devices and Simulators" and "Simulator app" with Device Hub.

### Gaps
- Whether the Window > Devices and Simulators menu item still exists in 27.3 (removed, or redirects to Device Hub) was not confirmed directly.
- The ⌘S screenshot shortcut inside Device Hub was not confirmed (see #12).

## 7. Running on a personal iPhone with a free account

### Takeaway
**Mostly CORRECT, with updates.** Pairing now happens in Device Hub, and iOS 27 devices can pair over Wi-Fi with no cable. Developer Mode is at **Settings > Privacy & Security > Developer Mode** (under Security) and appears only after pairing has started. Signing goes through **Signing & Capabilities → "Set Up Signing"** (new sheet) or "Automatically manage signing" + Team. Free-account limits confirmed: **profiles expire after 7 days; 3 apps per device; 3 devices; 10 App IDs**.

### Cited Findings
- Cable pairing: "Connect the device… If a Trust This Computer dialog appears on the device, tap Trust. In Device Hub, select the device… If a Pair button appears, click it. Pairing turns on access to Developer Mode." After that you can disconnect the cable and run over Wi-Fi with IPv6 on the same network. — [DOC Device Hub](https://developer.apple.com/documentation/xcode/managing-your-simulated-and-physical-devices-in-device-hub)
- Wireless pairing without a cable needs iOS/iPadOS 27 or later: "+ → Pair Nearby Device…". — [same](https://developer.apple.com/documentation/xcode/managing-your-simulated-and-physical-devices-in-device-hub)
- "Developer Mode only appears in Settings if you initiate pairing or if you previously paired the device to a Mac." "In the Privacy & Security settings on the device, turn on the Developer Mode switch under Security," then tap Restart. After restart, swipe up, tap Enable and enter the passcode. — [DOC Enabling Developer Mode](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
- Signing: sign in at Xcode > Settings > Apple Accounts. Then in Signing & Capabilities "click Set Up Signing under Signing if it appears", choose Team, enter a unique Bundle Identifier and click Set Up. "If the Set Up Signing button doesn't appear, toggle 'Automatically manage signing' on, assign your project to a team, and enter a bundle ID." If a Register button appears, click it. — [DOC Running your app](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices)
- Personal Team (free) limits: up to 10 App IDs, which expire after 7 days; up to 3 devices; up to 3 apps per device; provisioning profiles expire 7 days from issuance, so you must rebuild and reinstall. — [Apple: Choosing a Membership](https://developer.apple.com/support/compare-memberships/)

### Inferences
- Course fix: replace the Window → Devices and Simulators steps with Device Hub. Mention that iOS 27 devices can pair wirelessly from the start.

### Gaps
- The "trust the developer in Settings → General → VPN & Device Management" step was not confirmed in a 2026 Apple doc. It is long-standing behaviour for free-account apps; mark UNVERIFIED for iOS 27.

## 8. Coding intelligence and agents

### Takeaway
**Configured at Xcode > Settings > Intelligence (CORRECT).** Settings has an **Agents** section (downloadable agents such as **Claude Agent** and Codex, plus "Add an Agent" for any **Agent Client Protocol** agent), a **Chat** section (**ChatGPT in Xcode**, **Claude Sonnet & Opus**, "Add a Chat Provider" for internet- or locally-hosted Chat Completions APIs), and a **Model Context Protocol** section. **Google Gemini** was added in 27.0 and **GitHub Copilot** in 27.3. Agents can build, test, render previews, boot simulators, tap, screenshot, debug and edit build settings, and they can be extended with plugins (skills, MCP servers, ACP configs).

### Cited Findings
- "Choose Xcode > Settings and select Intelligence in the sidebar or click 'Get Started with Agents' in the coding assistant sidebar." The settings screenshot shows "Agents and Model Context Protocol setting sections". — [DOC Setting up coding intelligence](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence)
- Enabling an agent: "click Get next to the agent… click Install". To sign in: "click the More button (…) in the Account row", then sign in through the browser. A screenshot is captioned "Claude Agent settings". "When you choose an agent… it automatically has access to Xcode capabilities, such as building and testing your app." — [same](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence)
- ACP: "To enable an agent that doesn't appear in Intelligence settings and supports the Agent Client Protocol (ACP), click Add an Agent." "Xcode adds support for the Agent Client protocol." — [same](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence); [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Chat: ChatGPT in Xcode works "with or without an account" (free or paid ChatGPT sign-in). "Claude Sonnet & Opus" needs sign-in. Other providers must support the Chat Completions API (/v1/models, /v1/chat/completions). — [DOC Setting up coding intelligence](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence)
- "Google Gemini is now available in the coding assistant." (27.0) "GitHub Copilot is now available in the coding assistant." (27.3) — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes); [RN27.3](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes)
- Capabilities (27.0):
  - "Agents can now boot simulators, install and launch apps, synthesize touch events, and capture screenshots to verify UI behavior."
  - The Xcode MCP server can manipulate run state, read the debugger console, switch schemes and destinations, and inspect or modify build settings, entitlements and Info.plist.
  - The Preview Snapshot / RenderPreview MCP tool renders previews, including variants.
  - Agents get project insights (crashes, hangs, energy, launch).
  - Plans appear as editable Markdown that you approve before the agent continues.
  - Apple-built "specialists" (localization, accessibility…).
  - Plugins with skills (as slash commands), MCP servers and ACP agents.
  - An optional filesystem-access security layer for agents.
  - [RN27, Coding Intelligence](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- External agents (e.g. a CLI agent) can use Xcode through its MCP server. Docs: "Giving external agents access to Xcode". Beta 5 previewed a workspace-less MCP server (`sudo xcrun mcp-server enable`), labelled an "early preview". — [DOC](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence); [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- LLDB ships an MCP server (lldb-mcp). — [RN27, Debugging](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Selecting a symbol → coding-tools popover → "Generate a Playground" (uses the coding assistant's model). — [DOC Playground macro](https://developer.apple.com/documentation/xcode/running-code-snippets-using-the-playground-macro)
- (Secondary, beta 4) A tutorial says you need a paid subscription or API key for Claude, Codex or Gemini, and Apple Intelligence enabled on the Mac. — [Kodeco](https://www.kodeco.com/ios/paths/ai-assisted-ios-dev/53684496-getting-started-with-ai-augmented-coding-in-ios/01-getting-started/03)

### Inferences
- Apple's UI name is **"Claude Agent"**, not "Claude Code". The course should use Apple's label and say an Anthropic (Claude) account sign-in is needed. Plan or API requirements come from the provider, not Apple.

### Gaps
- Exact account tier requirements for Claude Agent, Codex and Gemini (free vs paid) are not stated in Apple's doc.
- Whether Apple Intelligence must be enabled is only a beta-era secondary claim (UNVERIFIED).

## 9. #Playground macro and classic .playground files

### Takeaway
**CORRECT that #Playground continues in 27.** `import Playgrounds`, wrap code in `#Playground { … }`, results show in the canvas (Editor > Canvas, then Resume). New in 27: each #Preview and #Playground tab can be pinned independently. Classic **File > New > Playground** was NOT confirmed (UNVERIFIED).

### Cited Findings
- "First, import the Playgrounds framework in your Swift file. Then wrap the code snippet… in the #Playground macro." "If the canvas isn't open, choose Editor > Canvas… Then click the Resume button." Playground tabs have a beaker icon and previews an eye icon. — [DOC Running code snippets using the playground macro](https://developer.apple.com/documentation/xcode/running-code-snippets-using-the-playground-macro)
- "Each #Preview and #Playground tab can now be pinned independently in the canvas." — [RN27, Previews & Playgrounds](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Known issue: standalone Swift files opened by double-clicking in Finder may fail to run #Playground or #Preview. Workaround: use File > Open… or drag the file onto the Dock icon. — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)

### Gaps
- Whether File > New > Playground (classic .playground) still exists in Xcode 27 was not checked in a primary source.

## 10. Previews canvas: Variants and #Preview syntax

### Takeaway
**Largely CORRECT, with additions.** Variant grids ("All Variants" view) still exist, and the canvas **overrides picker** now also has Color Scheme Contrast, Control Borders and Localization. New `#Preview(arguments:)` grid. New iOS **Resizable Canvas** mode. **PreviewProvider is deprecated**: teach only `#Preview`.

### Cited Findings
- "Canvas can now display a grid of previews for each argument passed to the new `#Preview(arguments:)` syntax. Clicking on a preview in argument or variant grids opens the preview in the Interactive mode." — [RN27, Previews](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- "Fixed: Changing the canvas destination now updates the static previews shown in the All Variants view." — [same](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- "The canvas overrides picker now includes a Color Scheme Contrast group…" and "…a Control Borders group…". "You can now preview your UI in a different localization." — [same](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- "iOS previews have a new Resizable Canvas mode that enables viewing the preview in arbitrarily sized containers." — [same](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Deprecations: "`PreviewProvider` and its family of preview modifiers." — [same](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Code inside #Preview runs on the main actor. 27.3 adds an iPhone Duo category to the canvas device picker. — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes); [RN27.3](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes)

### Gaps
- The exact button label ("Variants" vs an overrides control) in the 27 canvas toolbar was not confirmed. Release notes say "overrides picker" and "variant grids".

## 11. Mac App Sandbox and Outgoing Connections (Client)

### Takeaway
**CORRECT that the checkbox is named "Outgoing Connections (Client)"**, under Signing & Capabilities → App Sandbox, and that it is needed for outgoing network requests from a sandboxed macOS app. Whether a new 27 Multiplatform template enables App Sandbox by default is UNVERIFIED.

### Cited Findings
- Steps: select the project → macOS target → Signing & Capabilities → locate App Sandbox → check the boxes. The table lists Network: "Outgoing Connections (Client) — Your app connects to remote servers using outgoing network connections" (entitlement `com.apple.security.network.client`). — [DOC Configuring the macOS App Sandbox](https://developer.apple.com/documentation/xcode/configuring-the-macos-app-sandbox)
- The doc tells you to first add the App Sandbox capability ("Add a capability"). App Sandbox is required for Mac App Store submission. You can verify it with Activity Monitor → View > Columns > Sandbox. — [same](https://developer.apple.com/documentation/xcode/configuring-the-macos-app-sandbox)

### Gaps
- Default sandbox state in the Xcode 27 Multiplatform App template was not confirmed. Historically the templates enable App Sandbox with networking off. The course should tell learners to check the box if requests fail with a sandbox error.

## 12. Simulator screenshot, view debugging, po, Archive/TestFlight

### Takeaway
**Partly verified.** TestFlight and App Store distribution need Apple Developer Program enrollment (CORRECT). Simulator screenshots now happen in **Device Hub**, so "Simulator ⌘S" needs updating; the exact shortcut is UNVERIFIED. View Debugging menu path, `po` and the $99 price were not re-verified.

### Cited Findings
- Free (Personal Team) accounts can do on-device testing. App Store Connect, used for beta testing (TestFlight) and distribution, requires Developer Program enrollment. — [Apple: Choosing a Membership](https://developer.apple.com/support/compare-memberships/)
- Device Hub honors the saved screenshot location (see #6). — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Debugging additions: LLDB MCP server, and agents can read the debugger console. — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)

### Gaps
- Debug → View Debugging → Capture View Hierarchy in 27: UNVERIFIED.
- `po` in LLDB: long-standing and not affected by any change found, but not re-verified.
- $99/year: the price was not shown on the fetched membership page (UNVERIFIED this round; historically US$99).
- Product → Archive: not re-verified.

## 13. Swift Playgrounds app

### Takeaway
**UNVERIFIED.** The App Store page could not be reached from this session (apps.apple.com blocked), so the current version and platforms could not be checked. Historically it is iPad and Mac only, with no iPhone version.

### Gaps
- Current version number and platform list need checking at https://apps.apple.com/us/app/swift-playgrounds/id908519492 or https://www.apple.com/swift/playgrounds/.

## Things new in Xcode 27 a beginner should know that the course misses

### Takeaway
The biggest beginner-facing changes:
- Device Hub replaces the Simulator app and the devices window.
- Quick "App" project creation with File > Save Project.
- The Apple Accounts settings pane.
- Coding assistant moved into the editor area, with agents and the Intelligence settings.
- Apple-silicon-only, Tahoe 26.6+ requirement.
- Wireless pairing for iOS 27 devices.
- PreviewProvider deprecation.
- A new built-in Markdown editor.

### Cited Findings
- Device Hub (see #6) and the quick New Project path (see #3) — [DOC Device Hub](https://developer.apple.com/documentation/xcode/managing-your-simulated-and-physical-devices-in-device-hub); [DOC Creating a project](https://developer.apple.com/documentation/xcode/creating-an-xcode-project-for-an-app)
- Coding assistant in the editor area, a toolbar "New Conversation" button, and plan mode with Markdown plans. — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- "All new Markdown editor." Markdown renders, with a preview in the canvas. — [RN27, Source Editor](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Simulators boot faster thanks to a pre-built dyld cache. Simulators started for previews are shut down when no longer used. — [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Universal builds are not the default for macOS 27+ deployment targets (x86_64 dropped from ARCHS_STANDARD). — [RN27, Intel Deprecation](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Testing: Swift Testing can now write UI tests with XCUIAutomation (27.3). Test Navigator gains recent-tests and open-tests filters. — [RN27.3](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes); [RN27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- Xcode distributed as .aea from 27.3 (.xip ends with 27.3). — [RN27.3](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes)

### Inferences
- Beta vs shipping: everything above comes from the shipping 27.x release notes and current docs. Beta-only items: the workspace-less `xcrun mcp-server` was an "early preview" in Beta 5. Device Hub bugs listed as "Resolved" (resize black screen, missing simulators) were beta bugs fixed in release. Device Hub complaints from June–Aug 2026 forums and blogs (no two-finger gestures, no Debug menu) are beta-era. Two-finger gestures came back via Option-drag in 27.3.

### Gaps
- WWDC26 "What's new in Xcode" session pages and the June 2026 Apple Newsroom release were not opened, to stay within the tool budget. Release notes and docs were used instead.
