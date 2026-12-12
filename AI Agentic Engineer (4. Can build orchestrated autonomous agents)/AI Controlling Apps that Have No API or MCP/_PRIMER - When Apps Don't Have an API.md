# When Apps Don't Have an API: Prompts for AI-Powered Computer Control

Related: [[SDK vs API vs MCP when prompting an implementation]] · [[Capabilities and Interoperability]] · [[Shared Safeguards and Reusing a Prompt]]

Some work still lives in apps that expect a person at the keyboard: tabbing through forms, clicking through dialogs, hopping between tools that were never meant to talk to each other. If those apps have no MCP or API, or the official integration costs more than the work is worth, you are left doing it by hand, or writing a macro that breaks the first time a button moves.

These prompts are a workaround. They let an AI agent control your computer live or in the background, and reach into Chrome, Android (through BlueStacks), and iPhone (through iPhone Mirroring). Unlike a classic macro or RPA script, the agent can read the screen, process what is there, and decide what to do next.

## Why this is different from a macro

A recorded macro clicks the same coordinates and types the same keystrokes every time. If a dialog appears, a layout changes, or the next step depends on what the page actually says, the macro fails or barrels on anyway.

An AI-powered agent can look at a screenshot, notice that the wrong app is in front, dismiss a pop-up, choose among the fares on the page, or stop and ask you when a sign-in screen appears. The automation is not just replaying a script. It can process information and make decisions as it goes.

## When to use it, and when an API or MCP is better

Use screen control when the task spans apps that have no MCP or API, when the API or MCP exists but costs more than the work is worth, or when you need to drive a UI that only a person would normally use (lots of tabbing, forms, or clicks).

Prefer an API or MCP when you can. Those paths are usually faster, more reliable, and they do not need Accessibility or Screen Recording permissions. See [[SDK vs API vs MCP when prompting an implementation]]. Screen control is slower. It needs supervision, especially around logins and payments. It can also get interrupted if you move the mouse, unlock your phone, or pick it up. Treat this as a workaround, not a replacement for a real integration.

## Choose by device

The same problem shows up on a computer, in a browser, and on a phone. The control channel is different for each.

| Device | Method | When to pick it |
|--------|--------|-----------------|
| Computer | [[Computer Control Live]] | You want to watch the mouse and keyboard work the UI in real time |
| Computer | [[Computer Control in Parallel]] | You want the agent working while you keep the mouse; the app has a background interface such as AppleScript |
| Browser | [[Chrome Control in Parallel]] | The work is in Chrome, and you want an existing tab driven over CDP |
| Phone (Android) | [[Android Control via BlueStacks and Grok Bot]] | The work is in an Android app running in BlueStacks; prefer ADB over the mouse |
| Phone (iPhone) | [[iPhone Control via iPhone Mirroring and Grok Bot]] | The work is on a physical iPhone shown through iPhone Mirroring on the Mac |

Setup checks, paste-first typing, and when to stop and ask you are the same pattern on Android and iPhone. That reusable shell lives in [[Shared Safeguards and Reusing a Prompt]].

## Lessons from testing

A few of these rules exist because the first versions failed in ordinary ways.

Typing on the on-screen keyboard produced typos, which is why text entry now pastes first and uses that keyboard only as a last resort. Focus sometimes drifted to the wrong app, so the prompts now check which app is in front and relaunch the right one instead of clicking whatever happens to be on screen. In Excel, committing cell values with live keystrokes was unreliable; driving the same work through AppleScript in the background was the path that held up.

None of this replaces a good API. It is a practical way to let an agent read the screen, make decisions, and get through the apps that still require a person at the keyboard.
