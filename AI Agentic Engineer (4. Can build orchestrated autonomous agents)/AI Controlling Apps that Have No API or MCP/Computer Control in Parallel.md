Part of: [[_PRIMER - When Apps Don't Have an API]]

Also: [[Computer Control Live]] · [[Chrome Control in Parallel]] · [[Shared Safeguards and Reusing a Prompt]]

# Computer control in parallel

This prompt does the same kind of Excel work as [[Computer Control Live]], but in the background, so you keep your mouse. The agent may watch the screen to see what still needs doing, but it should not take over the pointer.

On a Mac, the reliable way to do this in Excel is the app's AppleScript object model: create the workbook and fill cells in the background, without `cliclick`, without System Events keystrokes or clicks, and without bringing Excel to the front. Screenshots are still useful for watching progress. One practical detail from testing: if you need to save with a `POSIX file` path, build that path outside the `tell application "Microsoft Excel"` block, or the save can fail.

Pick this when you want the agent working at the same time you are, and the app can be driven through AppleScript or another background interface.

If the app has no useful background interface, or you want to see the cursor move, use [[Computer Control Live]]. For work that is already in a Chrome tab, use [[Chrome Control in Parallel]].

```
On my computer, open Microsoft Excel and create a spreadsheet with a fictitious company's financial statement.
You can watch my screen to figure out what tasks need to be done. When asked for permissions, you can accept them. If you can't find an item on the screen, you can search on the computer. Try to do this in parallel to me controlling the computer, so dont take over my user mouse. You can use AppleScript or other background means if it helps.
```
