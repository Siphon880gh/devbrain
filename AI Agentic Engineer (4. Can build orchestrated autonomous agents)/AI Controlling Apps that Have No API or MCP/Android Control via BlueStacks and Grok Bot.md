Part of: [[_PRIMER - When Apps Don't Have an API]]

Also: [[iPhone Control via iPhone Mirroring and Grok Bot]] · [[Chrome Control in Parallel]] · [[Shared Safeguards and Reusing a Prompt]]

# Android control

This prompt controls an Android environment running in BlueStacks on a Mac. The preferred path is ADB in the background, with the mouse only as a fallback. Before any task, it checks that ADB is enabled and enables it if it can; if that fails, it stops and gives you directions. It also checks that the on-screen keyboard is available, because that keyboard is the last-resort way to type.

Text is entered in a fixed order: skip typing with a URL or deep link if you can, then paste from the Mac clipboard, then `adb shell input text`, and only then click keys on the on-screen keyboard. The sample task opens Chrome (asking you about sign-in and sync on first launch), goes to Google, and searches for air fares between Los Angeles and the UK.

Pick this when the work is in an Android app on BlueStacks, especially if you want most of the control to happen over ADB rather than by moving your mouse.

For a physical iPhone, use [[iPhone Control via iPhone Mirroring and Grok Bot]]. Keep the setup checks and safeguards above the Task section, and swap only the Task for a different app. The shared pattern is in [[Shared Safeguards and Reusing a Prompt]].

```
I have BlueStacks emulating an Android on my Mac. You will control BlueStacks, preferably in the background using ADB, falling back to my mouse only if you have to.

Setup checks (do these first):
1. ADB: run `/Applications/BlueStacks.app/Contents/MacOS/hd-adb -s emulator-5554 shell echo ok`. If it fails (e.g. "error: closed"), enable it for me: open BlueStacks Settings (gear in the right sidebar) > Advanced, turn on "Android Debug Bridge (ADB)", click Save changes, and re-run the check. If you can't enable it, stop and ask me to do it, with these directions: in BlueStacks, click the gear icon in the right sidebar, choose Advanced, switch on Android Debug Bridge (ADB), click Save changes, restart BlueStacks if it asks, and tell me when it's done.
2. On-screen keyboard: check that it's available, since it's the last-resort fallback for text (`settings get secure show_ime_with_hard_keyboard` should be 1, and `ime list -s` should list an input method). If not, enable it (`settings put secure show_ime_with_hard_keyboard 1`, or in BlueStacks Settings, turn on the on-screen keyboard in the keyboard/input section). If you can't, tell me how to turn it on.

Safeguards (for Chrome and any other app in BlueStacks):
- Launch the target app by its exact package name or a link aimed at that package first. Tapping its icon on the home screen or app drawer is allowed as a last resort, after confirming the icon from a fresh screenshot or layout dump.
- Before and after each step, check which app is in front (`dumpsys window | grep mCurrentFocus`). If it's the wrong app, go Back or Home, relaunch the right one, and retry.
- Find controls from the screen layout (uiautomator dump, or a fresh screenshot) and tap their exact bounds, mapping Android coordinates onto the BlueStacks window when using the mouse.
- Before tapping, check for the on-screen keyboard (`dumpsys input_method | grep mInputShown`) and pop-ups (permissions, updates, ads, keymap overlay), and dismiss anything blocking.
- Text entry in every app (search bars, forms, messages, logins), in this order: (a) skip typing with a URL or deep link, (b) paste from the Mac clipboard (pbcopy, then Cmd+V into the focused field, or long-press the field and tap Paste, or tap Chrome's "Text you copied" suggestion), (c) `adb shell input text`, (d) the on-screen keyboard only as a last resort. Verify the field text is exact before pressing Enter.
- Stop and ask me at any sign-in, sync, payment, or account choice.
- If the screen changes in ways you didn't cause (I'm typing or clicking), pause and report.
- Confirm each result with a screenshot before reporting it done.

Task:
On the BlueStacks, go to the home screen, then open Chrome. If Chrome isn't installed, download it from the Play Store. If this is Chrome's first launch, ask me whether to sign in and sync Chrome or keep it unsynced before choosing. Then go to Google inside Chrome and search for air fares between Los Angeles and UK. Report the fares shown, with a screenshot. If you're stuck (e.g. you need my login), let me know.

(For another app, keep everything above Task and swap the Task section.)
```
