Part of: [[_PRIMER - When Apps Don't Have an API]]

Also: [[Computer Control Live]] · [[Computer Control in Parallel]] · [[Android Control via BlueStacks and Grok Bot]] · [[iPhone Control via iPhone Mirroring and Grok Bot]]

# Chrome control in parallel

This prompt leaves your mouse alone and instead attaches to a Chrome tab you already have open, in the sample a tab on google.com, using the Chrome DevTools Protocol (CDP). The agent searches for the cheapest airfares from Los Angeles to the UK in that tab, on your computer, not on a virtual machine. You should be able to watch the existing tab change.

Pick this when the work is in Chrome and you want to reuse a tab that is already open, without a live mouse takeover.

If the work is a desktop app rather than a browser tab, use [[Computer Control Live]] or [[Computer Control in Parallel]]. If the browser is on a phone, use [[Android Control via BlueStacks and Grok Bot]] or [[iPhone Control via iPhone Mirroring and Grok Bot]].

```
One of my Chrome windows has a tab opened to google.com. Take over that tab using CDP to search for the cheapest rates to travel air from Los Angeles to UK right now. I want to see that tab changing. When asked for permissions, you can accept them. Use the host's computer (mines). Do not use your virtual computer.
```
