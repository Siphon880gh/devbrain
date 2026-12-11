Part of: [[_PRIMER - When Apps Don't Have an API]]

Also: [[Computer Control in Parallel]] · [[Chrome Control in Parallel]] · [[Shared Safeguards and Reusing a Prompt]]

# Computer control live

This prompt has the agent take over your mouse and keyboard in real time, on your computer, while you watch. The sample task is to open Microsoft Excel and build a fictitious company's financial statement, but the same pattern works for any on-screen work you want to see happen live.

It works by driving the pointer and keys directly (on a Mac, that is typically `cliclick`), watching the screen with screenshots, and using Spotlight (`Cmd+Space`) when something is hard to find. Because the real cursor moves, the prompt also tells the agent to pause if you move the mouse fast and far, so you can take back control without fighting it.

Pick this when you want to see the work happen, or when the app has no useful background interface and the only reliable path is the same mouse and keyboard you would use yourself.

If you need the agent working at the same time you are, and the app can be driven in the background, use [[Computer Control in Parallel]] instead.

```
On my computer, open Microsoft Excel and create a spreadsheet with a fictitious company's financial statement. 

You can watch my screen, trigger keyboard keys, and control my mouse, etc. You can take control over my computer and do this live. I want to see you take control of my mouse. When asked for permissions, you can accept them. If you can't find an item on the screen, you can CMD+Space to perform Spotlight search. If I move the mouse fast and long, then pause the control.
```
