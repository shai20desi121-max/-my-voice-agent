Create Step 1 of a native Android AI Agent in Kotlin (Android Studio / Jetpack Compose or XML overlay):

Build ONLY the floating overlay and screen edge glow system using SYSTEM_ALERT_WINDOW permission:
1. A draggable floating mascot/logo bubble over other apps using a custom drawable/image placeholder (so I can replace it with my custom logo).
2. A subtle glowing animated border/edge highlight around the screen when the agent overlay is active.
3. A button/action in the main app screen to open Android's "Display over other apps" permission setting if not granted yet, and start/stop the overlay service cleanly.
4. Keep user data/settings isolated locally and avoid hardcoded secrets.

Do not build voice recognition or AccessibilityService actions yet—keep this first step focused, clean, and modular.
Create Step 2 on top of the existing Pulse Overlay native Android app:

Add Hindi/English voice recognition and a live status/transcript bubble:
1. Integrate Android `SpeechRecognizer` supporting Hindi (`hi-IN`) and English (`en-IN` / language toggle or smart Hindi/English fallback), started only when the user taps to listen (and cleanly stopped/muted on tap or stop).
2. Show a live floating status/transcript bubble near the floating mascot/overlay showing states like "Listening...", recognized speech text, and a clear mute/stop control.
3. Keep all local preferences/settings isolated on-device with no hardcoded secrets.
4. Do not add AccessibilityService screen clicking/typing/scrolling yet—keep this step focused on voice input and the live status bubble while preserving Step 1's overlay, edge glow, and custom mascot support.
Create Step 3 on top of the existing Pulse Overlay native Android app (preserving Step 1's floating mascot/overlay/edge glow and Step 2's Hindi/English voice recognition + live status bubble):

Add screen automation via Android AccessibilityService and command execution:
1. Implement a proper `AccessibilityService` (`BIND_ACCESSIBILITY_SERVICE`) declared in `AndroidManifest.xml` with an accessibility service config XML, plus a UI status badge and button in the app to open Android's Accessibility Settings when not enabled.
2. Build a command parser / AI command dispatcher (supporting an optional user-configured OpenRouter/LLM API key stored safely in local preferences with no hardcoded secrets, plus rule-based command fallback) that converts recognized Hindi/English voice text or commands into screen actions:
   - Open apps or websites (such as Chrome or YouTube)
   - Focus search/input fields and type text (such as search queries)
   - Click matching buttons/links/elements on screen
   - Scroll up/down or trigger fullscreen/orientation actions when requested
3. Show clear action status updates in the floating status bubble / app UI (e.g., opening app, typing query, clicking target, or showing a clear message if AccessibilityService is off or a target element isn't found).
Create Step 4 on top of the existing Pulse Overlay native Android app (preserving Steps 1, 2, and 3):

Refine the end-to-end voice-to-screen automation experience so it behaves smoothly and reliably:
1. Keep the floating mascot bubble, glowing screen edge border, and live status/transcript bubble responsive during voice listening ("Listening..."), live speech transcript updates, and action execution status updates.
2. Improve `AccessibilityService` reliability for real-world Android apps/browsers:
   - Better node finding for search bars/text inputs, buttons, play/fullscreen controls, and scrollable content
   - Graceful handling when a command opens an unexpected ad/redirect tab or dialog (allowing easy back/return or retry without getting stuck)
   - Clear feedback in the status bubble when a requested action succeeds, needs permission, or encounters an obstacle.
3. Keep all local settings/preferences isolated on-device with no hardcoded secrets.
