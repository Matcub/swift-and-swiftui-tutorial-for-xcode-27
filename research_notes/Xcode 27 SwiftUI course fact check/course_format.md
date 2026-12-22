# Course format: a short, build-first Swift/SwiftUI course for someone who already programs (C, Python, HTML/CSS), and how Apple's official tutorials are structured (as of Dec 2026)

Method note: Apple's tutorial pages render with JavaScript, so a plain web fetch returns only the page title. I read the JSON that backs each page instead (`developer.apple.com/tutorials/data/tutorials/<path>.json`) and counted steps and words with a script. Counts below are measured, not estimated. Three hosts were blocked in this session: hackingwithswift.com, apps.apple.com and cs193p.stanford.edu. Facts about those come from search snippets, mirrors and community pages, and are marked that way.

## 1. How are Apple's current official tutorials structured, and are they updated for Xcode 26/27 and Liquid Glass?

### Takeaway
Apple's tutorials teach by building. Each tutorial makes one small app and is split into sections of about 3–13 steps. A typical step is one instruction of about 25–40 words (median). It comes with the full source file, the changed lines highlighted, and a screenshot or video of the result. A tutorial ends with a 3–4 question multiple-choice quiz and a short "Wrap-up" article. "Develop in Swift" is Apple's current main path: it has a 2026 copyright and a new "Agentic coding" volume that requires Xcode 27. The older "Introducing SwiftUI" (Landmarks) and "App Dev Training" (Scrumdinger) tutorials still list Xcode 15 and Xcode 16, and have not been rewritten for Liquid Glass. Apple covers Liquid Glass with a separate sample-code project.

### Cited Findings
**Develop in Swift (the main current path)**
- The overview page says it "introduce[s] app development with Swift and Xcode to anyone learning to build apps for Apple platforms". Copyright is 2026. — [Develop in Swift](https://developer.apple.com/tutorials/develop-in-swift)
- It has 9 volumes, each split into chapters:
  - Getting started (Welcome)
  - App design (Discovery, Prototypes, Testing and validation, Iteration)
  - **New: Agentic coding** (Ideation, Development)
  - SwiftUI (Explore Xcode; Views, structures, and properties; Layout and style; Buttons and state; Lists and text fields)
  - Data modeling (Custom types and Swift Testing; Models and persistence; Navigation, editing, and relationships; Observation and shareable data models)
  - App development (Views and data storage; User experience features; App refinement)
  - AI and machine learning (Natural Language, Vision/Translation, Create ML, Core ML, Foundation Models)
  - Spatial computing (visionOS)
  - App distribution (TestFlight, App Review)

  — [Develop in Swift](https://developer.apple.com/tutorials/develop-in-swift)
- Each chapter follows the same pattern: a "Welcome to …" article, then one or two hands-on project tutorials, then a "Wrap-up: …" article. For example: "Welcome to SwiftUI" → "Hello, SwiftUI" → "Wrap-up: Explore Xcode". Each tutorial builds a small, named app: ChatPrototype, a weather forecast view, onboarding screens, DiceRoller, Score Keeper, a birthdays app with SwiftData, Friends' Favorite Movies, the Alphabetizer iPad game, and the Grateful Moments app. — [Develop in Swift](https://developer.apple.com/tutorials/develop-in-swift); [Update the UI with state](https://developer.apple.com/tutorials/develop-in-swift/update-the-ui-with-state)
- A "Review Swift fundamentals" article covers "the features of Swift that are essential to completing these tutorials". It is a separate refresher, not a chapter you must read first. — [Review Swift fundamentals](https://developer.apple.com/tutorials/develop-in-swift/swift-fundamentals)
- Unlike the older tutorials, the Develop in Swift JSON gives no time estimate per tutorial. — [Develop in Swift](https://developer.apple.com/tutorials/develop-in-swift)

**Measured step structure (from the tutorial JSON)**
- **"Hello, SwiftUI"** has 4 sections and 30 steps:
  - Median 37 words per step, mean 40, maximum 91.
  - 16 steps show code and 11 show a preview image.
  - Section intros are 18–53 words.
  - It ends with 3 quiz questions (e.g. "Which modifier order expands the background of a view?").
  - — [Hello, SwiftUI](https://developer.apple.com/tutorials/develop-in-swift/hello-swiftui)
- "Hello, SwiftUI" has a section called **"Edit code and make mistakes"**. It tells the learner to "make a deliberate mistake. Delete the string inside the `Text`", read the compiler error, and then fix it step by step. — [Hello, SwiftUI](https://developer.apple.com/tutorials/develop-in-swift/hello-swiftui)
- The tutorial says the starter text and colors "are just suggestions, so feel free to make it your own". — [Hello, SwiftUI](https://developer.apple.com/tutorials/develop-in-swift/hello-swiftui)
- **"Update the UI with state" (DiceRoller)** has 8 sections and 40 steps:
  - Median 34.5 words per step, mean 40, maximum 112.
  - 34 of 40 steps show code and 31 show a runtime preview (image or .mov).
  - It ends with 3 quiz questions ("Select the true statement about view state", "Choose the correct `Button` code", "How do you disable a button?").
  - The last section, "Improve your app design", adds a color asset, `.tint`, and an accessibility label on an icon-only button.
  - — [Update the UI with state](https://developer.apple.com/tutorials/develop-in-swift/update-the-ui-with-state)
- **How code changes are shown.** Each code step points to a full snapshot of the file and highlights only the changed lines. For example, one step shows a 40-line `ContentView.swift` with only line 25 highlighted. Most steps highlight 1–3 lines. — [Update the UI with state](https://developer.apple.com/tutorials/develop-in-swift/update-the-ui-with-state)
- Typical steps are one imperative sentence plus a short reason, for example: "Embed the image in a `VStack` so that you can add the button below it." / "Make `numberOfPips` a `@State` property. Then tap the Roll button a few times to check that the image changes." — [Update the UI with state](https://developer.apple.com/tutorials/develop-in-swift/update-the-ui-with-state)

**Xcode 27 and AI agents in Develop in Swift**
- The "Welcome to agentic coding" article lists the requirements as "Xcode 27 or later" and "An agent installed and configured in Xcode". Learners write a prompt, plan with the agent, then build a "micro adventures" demo app. — [Welcome to agentic coding](https://developer.apple.com/tutorials/develop-in-swift/welcome-to-agentic-coding)
- "Implement your plan" has the learner:
  - save the agent's plan as `PLAN.md` in the project
  - tell the agent to implement it and follow along in the transcript ("Reading the transcript is a great way to learn about the process and verify the agent's progress")
  - run the app in "Device Hub"
  - note what needs changing and write follow-up prompts

  — [Implement your plan](https://developer.apple.com/tutorials/develop-in-swift/implement-your-plan)
- "Improve your workflow" teaches:
  - reverting agent changes
  - starting one conversation per feature
  - checking Dark Mode and the largest Dynamic Type size
  - asking the agent to "audit your app and list what it finds before changing anything", then fixing issues "in small batches"
  - confirming the fixes yourself with Accessibility Inspector
  - adding automated tests

  — [Improve your workflow](https://developer.apple.com/tutorials/develop-in-swift/improve-your-workflow)
- The "New: Meet Xcode" article links to setting up coding intelligence and points beginners to three starting tracks: app design, agentic coding, or the SwiftUI tutorials. — [Meet Xcode](https://developer.apple.com/tutorials/develop-in-swift/meet-xcode)

**Liquid Glass**
- "Iterate on your design" tells learners to use standard fonts and components "to take advantage of built-in effects and materials, such as [Adopting Liquid Glass]". It also recommends text styles that support Dynamic Type and system colors that adapt to Dark Mode. — [Iterate on your design](https://developer.apple.com/tutorials/develop-in-swift/iterate-on-your-design)
- Apple ships a separate sample project, "Landmarks: Building an app with Liquid Glass" ("Enhance your app experience with system-provided and custom Liquid Glass"). — [Landmarks: Building an app with Liquid Glass](https://developer.apple.com/documentation/swiftui/landmarks-building-an-app-with-liquid-glass)
- The Human Interface Guidelines mention Liquid Glass on their main page. — [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines)

**Introducing SwiftUI (Landmarks)**
- The track totals "4hr 25min" over 10 tutorials:
  - Creating and combining views, 40 min
  - Building lists and navigation, 35 min
  - Handling user input, 20 min
  - Drawing paths and shapes, 25 min
  - Animating views and transitions, 20 min
  - Composing complex interfaces, 20 min
  - Working with UI controls, 25 min
  - Interfacing with UIKit, 25 min
  - Creating a watchOS app, 25 min
  - Creating a macOS app, 30 min

  Its resources tile still says "Download Xcode 15 or later". — [Introducing SwiftUI](https://developer.apple.com/tutorials/swiftui)
- "Creating and combining views" has 6 sections and 44 steps. Steps average 25 words (median 23.5, maximum 58); 28 show code and 24 show a preview. It ends with a 4-question quiz. — [Creating and combining views](https://developer.apple.com/tutorials/swiftui/creating-and-combining-views)

**App Dev Training (Scrumdinger / Today)**
- The track totals "16hr 40min", in tutorials of 10–40 minutes (e.g. "Creating a gradient background" 10 min, "Creating a progress view" 40 min). The data still says "Xcode 16". — [Develop apps for Apple platforms](https://developer.apple.com/tutorials/app-dev-training)

### Inferences
- Use Apple's step format as the template for every coding step: one instruction, 15–40 words, the full file with changed lines highlighted, and a picture of the result. Apple's measured medians (about 24–37 words) set a realistic ceiling. The user's complaint of "too much reading" suggests the current course is well above this.
- Apple uses 3–4 multiple-choice questions per tutorial. That is a good size for the iPhone quiz part of the course.
- Develop in Swift is the only official Apple track confirmed current for Xcode 27, through its Agentic coding volume. The Landmarks and App Dev Training tracks still work but list old Xcode versions. A course "updated for Xcode 27" should say so and should not imply those tracks are current.
- Liquid Glass comes mostly for free from standard SwiftUI components. A beginner course needs one lesson on it at most (use standard controls and look at the result), plus a link to Apple's Liquid Glass sample.

### Gaps
- I did not open every Develop in Swift tutorial, so I can't confirm which Xcode version the non-agentic chapters (SwiftUI, Data modeling) list. Only the agentic chapter states "Xcode 27 or later".
- No per-tutorial times are published for Develop in Swift.
- I did not open Apple's Pathways page; the URL I tried, /pathways/swift/, returned 404.

## 2. What does learning-science evidence say about worked examples, fading, retrieval practice, project-based learning and chunk size for adults who already program?

### Takeaway
Worked examples help novices, but the expertise reversal effect means fully explained examples can hurt learners who already have the background knowledge. The extra explanation adds load instead of helping. Someone who knows C and Python already has schemas for variables, control flow, functions and types. For them, the course should skip general programming explanation, show the Swift-specific contrast briefly, and move quickly to problem solving through fading. Retrieval practice with feedback has a reliable medium-to-large effect, which supports short quizzes.

### Cited Findings
- Kalyuga (2007) defines the expertise reversal effect as "the reversal in the relative effectiveness of instructional methods as levels of learner knowledge in a domain change". — [Kalyuga 2007, Educational Psychology Review](https://link.springer.com/article/10.1007%2Fs10648-007-9054-3); [PDF](https://www.uky.edu/~gmswan3/EDC608/Kalyuga2007_Article_ExpertiseReversalEffectAndItsI.pdf)
- The mechanism, per a review: "When a learner is able to self-explain, instructional explanations as provided in worked-out examples impose extraneous load instead of germane load". — [Expertise reversal effect (overview)](https://en.wikipedia.org/wiki/Expertise_reversal_effect); [Kalyuga 2007 PDF](https://www.uky.edu/~gmswan3/EDC608/Kalyuga2007_Article_ExpertiseReversalEffectAndItsI.pdf)
- Kalyuga's research line includes studies on programming relay circuits and programming logic. A 2001 paper, "When problem solving is superior to studying worked examples", reports that as apprentices gained experience, problem solving became more effective than worked examples. — [Kalyuga 2007 PDF](https://www.uky.edu/~gmswan3/EDC608/Kalyuga2007_Article_ExpertiseReversalEffectAndItsI.pdf); [Exp_Rev ASU PDF](https://faculty.engineering.asu.edu/mre/wp-content/uploads/sites/31/2020/02/Exp_Rev_LI06.pdf)
- Salden et al. (2010) studied fading worked examples to match each student's growing expertise in an intelligent tutoring system. — [Salden et al. 2010, Instructional Science](https://link.springer.com/doi/10.1007/s11251-009-9107-8)
- **Caveat:** both effects were studied mainly in well-structured tasks. — [Expertise reversal effect (overview)](https://en.wikipedia.org/wiki/Expertise_reversal_effect)
- **Worked-example effect:** for novices, studying worked examples beats unguided problem solving. — [Worked-example effect](https://en.wikipedia.com/wiki/Worked-example_effect)
- **Retrieval practice:** Adesope, Trevisan & Sundararajan (2017, Review of Educational Research) found practice tests more beneficial than restudying and all other comparison conditions. Reported effect sizes:
  - g = 0.67 in classroom settings
  - multiple-choice practice produced stronger effects than short-answer
  - feedback improves the effect
  - secondary reviews quote an overall g of either 0.61 or 0.70 (see Gaps)

  — [Adesope et al. 2017 (via WSU)](https://education.wsu.edu/documents/2018/01/rethinking-use-tests.pdf/); [review in PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC6288371); [review in PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10409703)
- Rowland (2014) found a testing effect of g = 0.50. — [review in PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC6288371)

### Inferences
- For this learner:
  - Don't explain what a variable, loop or function is.
  - Teach Swift as differences from C and Python: `let`/`var`, optionals versus NULL/None, structs as value types, closures, protocols, and declarative views (which resemble HTML/CSS more than C).
  - One "Swift for C/Python programmers" comparison table can replace pages of prose.
- Fading sequence for each concept: a complete example (type it and run it) → a partial example (fill in the missing modifier or state) → a problem with no code given (a challenge). Learners with prior programming should reach the third stage within the same lesson.
- Apple's "make a deliberate mistake" step is a cheap, effective activity. It teaches the learner to read compiler errors early.
- Quizzes: 3–5 multiple-choice questions per lesson, with an explanation shown for each answer. Spaced review should come back to earlier lessons. This works on iPhone with no Xcode.

### Gaps
- I found no peer-reviewed study that sets an optimal lesson length in minutes, or a word count per step, for adult programmers learning a new language. Figures in sections 3 and 4 come from established practice (Apple, Hacking with Swift), not from experiments.
- Sources disagree on the overall effect size in Adesope 2017 (0.61 versus 0.70). I could not check the primary abstract.
- I did not retrieve the full results of Salden 2010.

## 3. What makes coding tutorials effective rather than reading-heavy? Well-regarded examples and their lesson length

### Takeaway
Successful self-paced Swift courses keep each sitting to about an hour or less. Each sitting produces something runnable, and each project ends with a short review quiz and hands-on challenges. Apple's own tutorials take 10–40 minutes each.

### Cited Findings
- **Hacking with Swift, 100 Days of SwiftUI:**
  - The rule is one hour a day of reading, watching, or writing SwiftUI code, and days are designed to take less than an hour. — [Hacking with Swift 100 Days of SwiftUI](https://hackingwithswift.com/100/swiftui) (seen through search results; the host was blocked for direct fetch)
  - The course is organized as projects plus regular "Consolidation" days. Day 15 is Consolidation I; later consolidation days have moved between course revisions. — [course outline on GitHub](https://www.github.com/hb2708/100DaysOfSwiftUI); [Hacking with Swift](https://hackingwithswift.com/100/swiftui)
  - Each project ends with a wrap-up day: read the wrap-up, take the project test, then complete three challenges. "The first two challenges are fairly easy and the third one is harder." — [Day 67](https://hackingwithswift.com/100/swiftui/67); [Day 99 mirror](https://chanhi2000.github.io/crashcourse/swift/100-days-of-swiftui/99.html)
  - One learner reported a 12-question review test for the WordScramble project. — [Day 31 blog](https://dev.to/zeitschlag/100-days-of-swiftui-day-31-1ohn)
- **Apple:**
  - Develop in Swift has the learner "play with your own" styles and says starter content is "just suggestions". — [Design an interface](https://developer.apple.com/tutorials/develop-in-swift/design-an-interface); [Hello, SwiftUI](https://developer.apple.com/tutorials/develop-in-swift/hello-swiftui)
  - Its last step often asks for open-ended improvement, for example the "Improve your app design" section in DiceRoller. — [Update the UI with state](https://developer.apple.com/tutorials/develop-in-swift/update-the-ui-with-state)
  - Lesson lengths are 10–40 minutes in App Dev Training and 20–40 minutes in Landmarks. — [App Dev Training](https://developer.apple.com/tutorials/app-dev-training); [Introducing SwiftUI](https://developer.apple.com/tutorials/swiftui)

### Inferences
These are recommended targets for the rewrite, based on the practices above.
- **Lesson length:** 20–30 minutes in Xcode, building one small app or feature. A "chapter" should be one sitting, not a reading assignment.
- **Doing versus reading:** about 70–80% of the time typing, running or changing code. Apple's tutorials have code or a preview on 50–85% of steps; DiceRoller has code on 34 of 40.
- **Prose limits:** at most about 40 words per step, about 50 words per section intro (Apple's section intros measure 12–96 words), and at most about 150 words before the first runnable result.
- **Rhythm for every lesson:** a 1-line goal and a screenshot of the finished result → 5–10 short steps that each give a visible result in the preview → one "break it" step → one "change it" step (use your own data or style) → three challenges (easy, easy, harder, following the HWS pattern) → a 3–5 question quiz.
- **Fewer chapters:** replace 12 text chapters with about 6–8 mini-projects, each with a consolidation or "build your own" step, like HWS consolidation days and Apple's wrap-ups.
- Treat CS193p as optional advanced material. I could not confirm its 2025–26 format here.

### Gaps
- cs193p.stanford.edu was blocked, so I have no confirmed lecture length or format for the current CS193p.
- hackingwithswift.com was blocked, so the HWS details come from search snippets and mirrors. Day numbering has changed between revisions.

## 4. How should a beginner learn to review AI-written Swift code and improve app design?

### Takeaway
Apple now teaches an AI-agent workflow in Develop in Swift: plan, then implement, then review the transcript, then run the app and check it, then prompt again. It also includes concrete checks: revert changes, one conversation per feature, Dark Mode, largest Dynamic Type size, an accessibility audit before changing anything, fixes in small batches, confirmation in Accessibility Inspector, and automated tests. For design, the "Iterate on your design" article gives an HIG-based list: system fonts and SF Symbols, standard components including Liquid Glass, Dynamic Type text styles, and system colors that adapt.

### Cited Findings
- Plan first, and keep the plan in the project as `PLAN.md`. Read the agent transcript to verify its progress, run the app, and write follow-up prompts. When unsure, "ask for options". — [Implement your plan](https://developer.apple.com/tutorials/develop-in-swift/implement-your-plan)
- "You stay in control of the process. Review what the agent proposes, adjust it, and decide what to implement." — [Welcome to agentic coding](https://developer.apple.com/tutorials/develop-in-swift/welcome-to-agentic-coding)
- Revert changes, start one conversation per change, check Dark Mode and the largest Dynamic Type size, have the agent audit accessibility before changing anything, fix in small batches, verify in Accessibility Inspector, and add automated tests. — [Improve your workflow](https://developer.apple.com/tutorials/develop-in-swift/improve-your-workflow)
- Design principles: system font, SF Symbols, standard components and materials such as Liquid Glass, built-in text styles (`title`, `body`, `caption`) that adapt to Dynamic Type, and system colors for light and dark appearance. — [Iterate on your design](https://developer.apple.com/tutorials/develop-in-swift/iterate-on-your-design)
- Apple's own beginner tutorial says a button "should always have a text label — visible or not" so assistive technologies can use it. — [Update the UI with state](https://developer.apple.com/tutorials/develop-in-swift/update-the-ui-with-state)
- Swift Testing appears early in the data-modeling volume ("prove they work correctly with unit tests"), and there is a tutorial on fixing a bug with tests and the debugger. — [Develop in Swift](https://developer.apple.com/tutorials/develop-in-swift); [Investigate and fix a bug](https://developer.apple.com/tutorials/develop-in-swift/investigate-and-fix-a-bug)

### Inferences
- A review checklist for AI-written code, put together from the Apple sources above:
  1. Does it build and run, and does it do what the plan says?
  2. Can I explain every `@State`, binding and model type?
  3. Are there tests for the logic?
  4. Does it use standard components, system fonts and colors, and SF Symbols?
  5. Does it work in Dark Mode and at the largest text size?
  6. Do icon-only buttons have labels, and does Accessibility Inspector report no issues?
  7. Is each change small and in its own conversation, so it can be reverted?
- Teaching approach: give the learner flawed AI-style code to find and fix bugs in (an erroneous-example exercise), placed after they have built the same feature themselves. Reviewing code you couldn't write yourself gives poor results.

### Gaps
- I did not fetch the full HIG pages, beyond confirming the main page mentions Liquid Glass. The checklist items above come from Apple's tutorial articles rather than the HIG text itself.

## 5. Is Swift Playgrounds available on iPhone, and what can a learner do on iPhone alone?

### Takeaway
I found no evidence of an iPhone version of Swift Playgrounds. Apple's materials describe building app playgrounds on iPad or Mac. On iPhone alone, a learner can read tutorials, take the Apple and course quizzes, study code, and plan or design. Actual building needs a Mac with Xcode, or an iPad or Mac with Swift Playgrounds.

### Cited Findings
- Search results describe app playgrounds as something you build "from Swift Playgrounds on your iPad or Mac". The store listing found is an iPad listing (Swift Playground 4.7, "Swift 6 and the iOS 26 SDK"), and the Mac version is listed separately. No iPhone listing turned up. — [App Store listing](https://apps.apple.com/app/id908519492); [Swift Playgrounds documentation](https://developer.apple.com/documentation/swift-playgrounds); [Swift Playgrounds User Guide (iPad)](https://support.apple.com/guide/playgrounds-ipad/toc/localeselector)
- The Apple tutorial pages are ordinary web pages, and their quizzes are multiple-choice, so they can be read on any browser, including iPhone. — [Hello, SwiftUI](https://developer.apple.com/tutorials/develop-in-swift/hello-swiftui)
- Xcode is a Mac app; Apple's Xcode resources tile reads "right on your Mac, so you don't need additional devices for testing". — [Develop in Swift](https://developer.apple.com/tutorials/develop-in-swift)

### Inferences
- Split the course by device:
  - **iPhone:** a 2–3 minute "preview" card per lesson (goal, result screenshot, the 3–5 new Swift concepts as a C/Python comparison), quizzes with spaced review, and "read this AI code and spot the bug" exercises.
  - **Mac:** all building in Xcode.
- Never ask the learner to type code on iPhone.

### Gaps
- apps.apple.com was blocked, so I couldn't read the App Store "Compatibility" section to confirm that iPhone is unsupported. The conclusion rests on the absence of evidence in search results and Apple's iPad/Mac wording.
- I couldn't confirm whether the newest Swift Playgrounds (version 4.7 or later) runs the "Learn to Code" or "Get started with apps" content on any new devices.
