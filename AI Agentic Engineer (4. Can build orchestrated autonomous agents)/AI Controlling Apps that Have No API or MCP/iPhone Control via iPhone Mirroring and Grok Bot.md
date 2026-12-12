Part of: [[_PRIMER - When Apps Don't Have an API]]

Also: [[Android Control via BlueStacks and Grok Bot]] · [[Chrome Control in Parallel]] · [[Shared Safeguards and Reusing a Prompt]]

# iPhone control

This prompt controls a physical iPhone through the iPhone Mirroring app on a Mac, not through a virtual computer. There is no background channel like ADB, so the agent works through the Mirroring window: keyboard shortcuts and paste first, the mouse only when it has to. If you move the mouse fast and far, it pauses.

The first check is whether iPhone Mirroring is actually on and showing your phone: a live Home Screen, app, or lock prompt, not a status page like "Connecting…" or "iPhone in use." It proves the connection is live by pressing `Cmd+1` (Home Screen) and confirming the screen changed. It also checks Accessibility and Screen Recording permissions, and that text can reach the phone.

Apps are opened through iPhone Spotlight (`Cmd+3`) by pasting the app name. The sample task opens Chrome, falls back to Safari if Chrome is not installed, asks you about sign-in and sync on Chrome's first launch, then searches Google for air fares between Los Angeles and the UK.

Pick this when the work is on your iPhone and you can leave it locked and nearby, with iPhone Mirroring connected to your Mac.

For Android in BlueStacks, use [[Android Control via BlueStacks and Grok Bot]]. Keep the setup checks and safeguards above the Task section, and swap only the Task for a different app. The shared pattern is in [[Shared Safeguards and Reusing a Prompt]].

```
I use iPhone Mirroring on my Mac to show and control my iPhone. You will control my iPhone through the iPhone Mirroring app on my Mac (not your virtual computer). Prefer keyboard shortcuts and pasting; use my mouse only when you have to. If I move the mouse fast and far, pause the control.

Setup checks (do these first):
1. iPhone Mirroring is on and actually showing my phone:
   - Open the app if it isn't running (`open -a "iPhone Mirroring"`), then confirm its process and window exist through System Events.
   - Take a screenshot of the Mirroring window and confirm it shows my live iPhone screen (Home Screen, an app, or the lock prompt), NOT a status screen like "iPhone in use", "Connecting…", "Unable to connect", "iPhone is locked/not nearby", or a Mac password/Touch ID prompt.
   - Prove it's live: press Cmd+1 (Home Screen), take another screenshot, and confirm the screen changed to the Home Screen.
   - If it isn't connected, tell me exactly what it shows and how to fix it: lock my iPhone and keep it nearby with Wi-Fi and Bluetooth on, sign in to the same Apple Account on both, unlock the Mac, then click Try Again or reopen iPhone Mirroring. If it asks for my Mac password or Touch ID, stop and ask me.
2. Permissions: check that the terminal/automation has Accessibility and Screen Recording access (needed for System Events keystrokes, cliclick, and screencapture). When macOS asks, accept. If you can't, tell me to turn them on in System Settings > Privacy & Security.
3. Text input: confirm typing reaches the phone. Focus a search field, paste a test word from the Mac clipboard (pbcopy, then Cmd+V), and check it appeared. If paste doesn't work, check typing with keystrokes. The iPhone's on-screen keyboard is the last resort.

Safeguards (for Safari, Chrome, and any other iPhone app):
- Bring the iPhone Mirroring window to the front before every keystroke or click, and confirm it's frontmost afterward. Never send keystrokes to another Mac app.
- Use the Mirroring shortcuts: Cmd+1 Home Screen, Cmd+2 App Switcher, Cmd+3 Spotlight.
- Open the target app through Spotlight first (Cmd+3, paste the app name, confirm the right app is the top hit, press Return). Tapping its icon on the Home Screen is allowed as a last resort, after confirming the icon from a fresh screenshot.
- Before and after each step, screenshot the Mirroring window and confirm the right app and screen are showing. If it's the wrong app, press Cmd+1 and relaunch the right one.
- The Mirroring window is a video of the phone, so find controls from a fresh screenshot of that window, map the phone position onto the window's on-screen coordinates, and click the center of the control. Scroll and swipe with the scroll wheel or drag gestures inside the window.
- Before clicking, check for pop-ups (permissions, notifications, update prompts, cookie banners) and dismiss anything blocking.
- Text entry in every app, in this order: (a) skip typing with a URL or link, (b) paste from the Mac clipboard (pbcopy, then Cmd+V into the focused field), (c) Mac keystrokes through System Events, (d) clicking keys on the iPhone's on-screen keyboard only as a last resort. Verify the field text is exact before pressing Return.
- Stop and ask me at any sign-in, Face ID or passcode prompt, payment, sync, or account choice.
- If Mirroring disconnects (for example I unlock or pick up my phone), stop and tell me rather than retrying in a loop.
- If the screen changes in ways you didn't cause, pause and report.
- Confirm each result with a screenshot of the Mirroring window before reporting it done.

Task:
On my iPhone through iPhone Mirroring, go to the Home Screen and open Chrome. If Chrome isn't installed, use Safari instead (don't install Chrome unless I ask). If this is Chrome's first launch, ask me whether to sign in and sync Chrome or keep it unsynced before choosing. Then go to Google and search for air fares between Los Angeles and UK. Report the fares shown, with a screenshot. If you're stuck (e.g. you need my login or Face ID), let me know.

(For another app, keep everything above Task and swap the Task section.)
```
