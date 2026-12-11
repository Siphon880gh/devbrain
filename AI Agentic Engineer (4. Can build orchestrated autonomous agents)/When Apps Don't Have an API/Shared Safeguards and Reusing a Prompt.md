Part of: [[_PRIMER - When Apps Don't Have an API]]

Also: [[Android Control via BlueStacks and Grok Bot]] · [[iPhone Control via iPhone Mirroring and Grok Bot]] · [[Computer Control Live]] · [[Computer Control in Parallel]]

# Shared safeguards, and reusing a prompt

The [[Android Control via BlueStacks and Grok Bot]] and [[iPhone Control via iPhone Mirroring and Grok Bot]] prompts share a pattern that is worth keeping even when you change the task. The live computer prompt uses the same pause-on-mouse-move rule; the parallel computer prompt still watches the screen without taking the pointer. See [[Computer Control Live]] and [[Computer Control in Parallel]].

Focus checks come first and after every step: confirm the right window or app is in front before sending a keystroke or tap. Paste-first text entry comes next: put the text on the clipboard and paste it, and treat the on-screen keyboard as a last resort. The agent should stop and ask you at any sign-in, payment, sync, or account choice, rather than guessing. If you move the mouse fast and far (or start typing or clicking yourself), it should pause. And it should confirm each result with a screenshot before calling the work done.

The Android and iPhone prompts are also built to be reused. Keep everything above the Task section (the setup checks and the safeguards) and swap only the Task section for a different app or a different job.

These rules exist because the first versions failed in ordinary ways. Typing on the on-screen keyboard produced typos. Focus drifted to the wrong app. In Excel, live keystrokes were a weaker way to commit cell values than AppleScript. The longer writeup of those tests is in [[_PRIMER - When Apps Don't Have an API]].
