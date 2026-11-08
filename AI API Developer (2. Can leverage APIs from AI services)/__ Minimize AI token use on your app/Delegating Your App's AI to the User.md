Weng’s apps stay free by refusing to pay for AI tokens. When a feature needs a model, the app builds the prompt and the user runs it with AI they already pay for. Do not call an AI API from the app, and do not hide a key in the frontend.

Pick the handoff that matches the job:

1. **Chat.** The result is an answer, a rewrite, or JSON the user pastes back. Open ChatGPT or Claude.
2. **Harness.** The result is a change inside this repo (a lesson file, a guide, a sorted folder). The user pastes the prompt into Cursor, Claude Code, or Codex.
3. **The user’s own API key.** Only consider this for a local app or a browser extension, and only after someone can read how the key is handled. A key in a hosted page is the wrong default.

Every prompt builder includes a collapsed info control labeled **Why is this not automatic**. The copy is fixed. Do not paraphrase it.

**Progressive disclosure:** ChatGPT and Claude start greyed out. They become clickable only after the user clicks **Copy prompt**. If the preview later changes, they grey out again until the new prompt is copied.

---

## Prompt: build a prompt builder

Copy the block below into Cursor, Claude Code, or Codex. Replace the bracketed lines, then let it implement the modal in the app you have open.

````
Build a prompt builder modal for this app. The app does not call an AI API and does not pay for tokens. It only assembles a prompt from the user’s inputs and shows that prompt before they leave.

Task:
- Feature name: [name, for example “Ask this folder”]
- What the prompt must make the model do: [one paragraph]
- Inputs the user fills in: [fields, limits, and any suggestion chips]
- Where the model’s reply comes back, if it comes back at all: [paste into a textarea / no return trip]
- Handoff: [ChatGPT and Claude] or [Cursor / Claude Code / Codex] or [both]

Behavior:
- The preview is read-only and updates as the inputs change. Label it “Dynamic prompt preview”.
- “Copy prompt” writes the preview to the clipboard. The button text becomes “Copied” for about 1.6 seconds, then returns to “Copy prompt”.
- Progressive disclosure for chat handoff: ChatGPT and Claude start greyed out (`is-disabled`, `aria-disabled="true"`, title and hint “Copy the prompt first”). They stay disabled until the user clicks “Copy prompt”. After a successful copy they become clickable. If the preview later changes, grey them out again with “Prompt changed, copy again” and require another copy. A click on a disabled ChatGPT/Claude button does not open a tab; it focuses “Copy prompt”.
- Chat handoff: buttons, not plain links. ChatGPT opens `https://chatgpt.com/?m=` plus the encoded prompt. Claude opens `https://claude.ai/new?q=` plus the encoded prompt. If the prompt is longer than 4000 characters, or the URL would be longer than 7500 characters, copy the prompt and open a short chat instead (`https://chatgpt.com/?m=` or `https://claude.ai/new?q=` with the text “I will paste the prompt.”). Tell the user that popups must be enabled.
- Harness handoff: keep Copy prompt. For Cursor, a link may use `https://cursor.com/link/prompt?text=` plus the encoded prompt when the prompt is short. Otherwise tell them to paste it into Cursor, Claude Code, or Codex. If the harness must not edit the repo, say “Use Ask mode.”
- Do not send the prompt to our server. Do not add an API-key field.

Include this disclosure, collapsed, directly above the prompt card. The words stay exact:

<details class="why-not-auto">
  <summary class="why-not-auto__summary"><span class="why-not-auto__icon" aria-hidden="true">i</span> Why is this not automatic</summary>
  <div class="why-not-auto__body">
    <p>Weng provides this service for free and cannot cover the ongoing cost of AI tokens. That's why this Prompt Builder is designed to let users supply their own AI processing resources rather than having the app pay for them. This is also why AI processing isn't integrated directly into the app for a more seamless experience.</p>
    <p>There are several ways to accomplish this:</p>
    <ol>
      <li><strong>Copy the generated prompt into ChatGPT or Claude:</strong> Users can use their existing AI subscriptions to process the prompt.</li>
      <li><strong>Copy the generated prompt into an AI harness like Cursor or Claude Code:</strong> Users can leverage their own AI coding environments and available token allowances.</li>
      <li><strong>Provide their own API key:</strong> The app could process prompts directly using the user's API key, with usage billed to the user. However, this requires trusting that the app does not store, log, or copy the key. This is generally easier to verify with a locally running application or a Chrome extension, although neither is inherently secure without reviewing how it handles credentials.</li>
    </ol>
    <p><strong>For now, letting you use your own AI tools is the most practical approach.</strong> It keeps the service free while allowing you to use AI resources you already have access to. This app uses the method best suited to its particular workflow.</p>
    <p>If the service eventually becomes commercial and can sustain the cost of AI tokens, AI processing could be integrated directly into the app for a more seamless experience.</p>
  </div>
</details>

Use this modal. Reuse the page’s existing modal classes if it already has a dialog; keep the `prompt-builder` structure, ids, and action row. Wire the ids in the behavior section. Suggestion chips are optional and only appear when the task lists them.

<svg xmlns="http://www.w3.org/2000/svg" class="prompt-icon-sprite" aria-hidden="true">
  <symbol id="icon-chatgpt" viewBox="0 0 24 24">
    <path fill="#10a37f" d="M22.282 9.821a5.985 5.985 0 0 0-.516-4.91 6.046 6.046 0 0 0-6.51-2.9A6.065 6.065 0 0 0 4.981 4.18a5.985 5.985 0 0 0-3.998 2.9 6.046 6.046 0 0 0 .743 7.097 5.98 5.98 0 0 0 .51 4.911 6.051 6.051 0 0 0 6.515 2.9A5.985 5.985 0 0 0 13.26 24a6.056 6.056 0 0 0 5.772-4.206 5.99 5.99 0 0 0 3.997-2.9 6.056 6.056 0 0 0-.747-7.073zm-9.022 12.608a4.476 4.476 0 0 1-2.876-1.04l.142-.081 4.779-2.758a.795.795 0 0 0 .393-.681v-6.737l2.02 1.168a.071.071 0 0 1 .038.052v5.583a4.504 4.504 0 0 1-4.495 4.494zM3.6 18.304a4.47 4.47 0 0 1-.535-3.014l.142.085 4.783 2.759a.771.771 0 0 0 .78 0l5.843-3.369v2.332a.08.08 0 0 1-.033.062L9.74 19.95a4.5 4.5 0 0 1-6.14-1.646zM2.341 7.896a4.485 4.485 0 0 1 2.365-1.973V11.6a.766.766 0 0 0 .388.676l5.815 3.355-2.02 1.168a.076.076 0 0 1-.071 0l-4.83-2.786A4.504 4.504 0 0 1 2.34 7.872zm16.596 3.855-5.833-3.387 2.021-1.164a.08.08 0 0 1 .068 0l4.83 2.791a4.494 4.494 0 0 1-.676 8.105v-5.678a.79.79 0 0 0-.41-.667zm2.011-3.023-.142-.085-4.774-2.782a.776.776 0 0 0-.785 0L9.409 9.23V6.897a.066.066 0 0 1 .028-.061l4.83-2.787a4.5 4.5 0 0 1 6.68 4.66zM8.307 12.863l-2.02-1.163a.08.08 0 0 1-.038-.057V6.074a4.5 4.5 0 0 1 7.376-3.453l-.142.08-4.779 2.758a.795.795 0 0 0-.393.681zm1.098-2.365 2.602-1.5 2.607 1.5v2.999l-2.597 1.5-2.607-1.5z"/>
  </symbol>
  <symbol id="icon-claude" viewBox="0 0 24 24">
    <path fill="#d97757" d="M11.15.8h1.7l.62 6.55 4.55-4.55 1.2 1.2-4.55 4.55L23.2 9.15v1.7l-6.55.62 4.55 4.55-1.2 1.2-4.55-4.55-.62 6.55h-1.7l-.62-6.55-4.55 4.55-1.2-1.2 4.55-4.55L.8 10.85v-1.7l6.55-.62L2.8 3.98l1.2-1.2 4.55 4.55z"/>
  </symbol>
</svg>

<div class="modal" id="largePromptModal" hidden>
  <div class="modal-dialog modal-lg" role="document">
    <div class="modal-content prompt-builder" role="dialog" aria-modal="true" aria-labelledby="largePromptModalLabel">
      <div class="modal-header">
        <h4 id="largePromptModalLabel" class="modal-title">[Feature name]</h4>
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
      </div>
      <div class="modal-body">
        <p class="prompt-builder__lead">[Lead sentence] <span id="ask-folder-name" class="prompt-builder__chip">[subject]</span></p>
        <p class="prompt-builder__note">Popups need to be enabled. Prompts that do not fit in the chat link are copied so you can paste them.</p>
        <!-- why-not-auto details go here -->
        <div class="prompt-builder__card">
          <label class="prompt-builder__label" for="ask-folder-question">[Primary input label]</label>
          <input id="ask-folder-question" class="prompt-builder__input" type="text" maxlength="250" autocomplete="off">
          <div id="ask-folder-suggestions" class="prompt-builder__suggestions" role="group" aria-label="Suggestions"></div>
          <label class="prompt-builder__label" for="largePromptText">Dynamic prompt preview</label>
          <textarea id="largePromptText" class="prompt-builder__preview" rows="8" readonly spellcheck="false"></textarea>
          <p id="ask-folder-status" class="prompt-builder__limit" hidden></p>
          <div class="prompt-actions">
            <button type="button" class="prompt-actions__copy" id="copyLargePromptButton">Copy prompt</button>
            <span class="prompt-actions__open">Open in
              <button type="button" class="prompt-actions__chat is-disabled" id="openChatGPTButton" disabled aria-disabled="true" title="Copy the prompt first">
                <svg class="prompt-actions__icon" aria-hidden="true"><use href="#icon-chatgpt"></use></svg>
                ChatGPT
              </button>
              <button type="button" class="prompt-actions__chat is-disabled" id="openClaudeButton" disabled aria-disabled="true" title="Copy the prompt first">
                <svg class="prompt-actions__icon" aria-hidden="true"><use href="#icon-claude"></use></svg>
                Claude
              </button>
            </span>
            <span id="prompt-handoff-hint" class="prompt-actions__hint" aria-live="polite">Copy the prompt first</span>
          </div>
        </div>
      </div>
      <div class="modal-footer prompt-builder__footer">
        <button type="button" class="prompt-builder__cancel" data-dismiss="modal">Cancel</button>
      </div>
    </div>
  </div>
</div>

Styling rules, keep these even if you map the classes onto an existing stylesheet:

- One hidden SVG sprite, class `prompt-icon-sprite` (`position: absolute; width: 0; height: 0; overflow: hidden`). Do not use emoji, Font Awesome, or a colored pill as the brand mark.
- ChatGPT is the knot glyph, fill `#10a37f`, referenced as `#icon-chatgpt`. Claude is the spark glyph, fill `#d97757`, referenced as `#icon-claude`. Draw each at 16×16 via `.prompt-actions__icon`.
- “Copy prompt” is the only bordered button in the action row: white background, 1px `#cbd5e1` border, 8px radius, 14px type, padding 7px 12px.
- “Open in” is 14px text. ChatGPT and Claude are borderless text buttons, inline-flex, 6px gap, weight 600, icon then the name. Hover underlines the name with a 3px offset. They are not filled brand buttons.
- Disabled ChatGPT/Claude use `opacity: .4`, `filter: grayscale(1)`, and `cursor: not-allowed`. The hint sits on its own row under the action buttons (`flex-basis: 100%`). When the copied text is stale, the hint uses a warning color.
- The card has 14px padding, a 10px radius, and a hairline border using `color-mix(in srgb, currentColor 12%, transparent)` on a 5% currentColor wash, so it follows light and dark themes.
- Inputs and the preview are white, 14px, 8px radius, 1px border at 18% currentColor. The preview is a block, min-height 9rem, max-height 16rem, padding 12px, line-height 1.5, resize vertical.
- Suggestion chips are white pills (999px radius, 13px, padding 5px 10px). The selected chip has class `is-current`: `#111827` border, `#f1f5f9` background, weight 600.
- The subject sits in `.prompt-builder__chip`: inline, 13px, weight 600, 6px radius, padding 2px 8px, 8% currentColor background.
- The info icon is a 1.05rem circle, italic “i”, 1px border, `border-radius: 999px`. The summary is inline-flex, weight 600, and hides the default disclosure marker. The open body is max-width 42rem.
- Focus rings are 2px solid `#2563eb` with a 2px offset on the input, preview, copy button, and chat buttons.
- Put the disclosure and the card in the modal body. Cancel stays in the footer, left-aligned, with a top border.

Match the app’s type, spacing, and color tokens when they exist. Do not restyle the rest of the page.
````

---

## What the finished modal does

The user edits the inputs and reads the prompt in the same dialog. **Copy prompt** is always enough, and it is the first step. **ChatGPT** and **Claude** stay greyed out until that copy happens, then they become a shortcut: a short prompt rides in the chat URL, a long one is copied and the chat opens empty so they can paste. If the preview changes after a copy, the chat buttons grey out again until the new prompt is copied. A harness prompt is copied into Cursor, Claude Code, or Codex, because that work needs the repo, not a chat tab.

Example from the Nutrients app (Import food definition, with **✨ Have AI help me** open):

![[prompt-builder-nutrients.png]]

---

## Add the "Add / edit with AI" widget

A prompt builder covers one feature. The app also needs one standing place that tells the user what to do when they want to add or edit the app's data. Use the "Add / edit with AI" widget (`harness-ai.js`): one drop-in script, no dependencies, no build step, configured with `data-*` attributes on its `<script>` tag.

- **Trigger.** A pill button, "✦ Add / edit with AI", floats in the bottom-right corner (`data-position="bl"` for bottom left; `data-avoid` lifts it above fixed bottom bars). If the app has a header toolbar, mount the button there instead (`data-mount`, `data-btn-class`) and the panel drops down under it.
- **Accordion 1, How to add or edit with AI.** Why the app has no built-in AI ("…has no built-in AI, which keeps it free. Use the AI tool you already have, with your own tokens"), then the steps: find the app's folder with system search (folder name plus a **Copy** button), open it in Cursor, Claude Code, or your favorite AI harness, then ask it to do the job (`data-ask`, naming the data file or the skill in `.agents/skills/`).
- **Accordion 2, Your folder path.** The browser remembers the folder path the user types (localStorage, namespaced per app). A **Path / Command** switch shows it as a plain path or a ready-made `cd "…"` command, with a **Copy** button.
- **Copy and Clear have icons.** Copy shows a copy icon that turns into a check for about 1.6 seconds. Clear shows a circled ×, empties the saved path, and announces "Saved folder path cleared." Only one accordion is open at a time, and the last one opened is remembered.
- **Results come back** by reloading the page (the harness edited the app's files), or by pasting the AI's reply into the app's import box.

### One AI method, two, or three (tabs)

Most apps have one way to do the AI work, the harness, so the panel has no tabs. When the app has more than one way to generate or modify data, give each method its own tab with its own explanation. Set `data-chat-steps` (steps separated by ` | `) and the panel shows two tabs, **Harness** and **Chat** (rename them with `data-harness-label` and `data-chat-label`):

- **Harness tab.** The two accordions above: how it works, then your folder path.
- **Chat tab.** Explanation only, for a prompt builder inside the app whose prompt the user runs in ChatGPT or Claude. No folder is needed, so there is no second accordion with the path.
- **API key tab (optional third).** Only for an app that already has a field where the user enters their own AI API key and the app calls the model directly, billed to the user. The tab explains that method and always shows the disclaimer below, visible without clicking anything (not collapsed).
- The primary, complete or supplementary callout sits above the tabs because it describes the data, not the method. The last tab picked is remembered.
- Any two or all three methods can appear. Harness comes first, then Chat, then API key. With one method, there are no tabs.

You can create a `harness-ai.js` that builds the Harness, Chat, and/or API Keys tabs. If an app adds API key tab, use the same tab markup (for example `data-apikey-steps` and `data-apikey-label`, default label **API key**).

The disclaimer copy is fixed. Do not paraphrase it:

> **Disclaimer:** Use at your own risk. Charges on your API key are billed to you by your AI provider. We do our best to keep your key secure and we do not save it to our server, but we cannot guarantee that it will never be hacked, misused by you or anyone using your device, or stolen somewhere else. The developer is not responsible for any unexpected charges or other losses. By entering your key, you accept these risks and release the developer from all liability.

Example: Nutrients food definitions come from the harness (`samples/definitions-food.json`) or from the **✨ Have AI help me** prompt builder in the Import food definition dialog.

![[add-with-ai-widget-tabs-chat-nutrients.png]]

### Primary, complete, or supplementary

The first accordion must say which kind of input this is. Set `data-role="primary"`, `data-role="complete"` or `data-role="supplementary"` plus `data-input="<what to enter>"`, and the widget puts a badge callout at the top of accordion 1:

- **Primary.** The app relies on this info; it is empty without it. Example: Scattered Notes (`adhd/scattered-notes`). The user's notes go in `inputs/<project>/`, the harness runs the `scattered-notes` skill, and the app only shows the artifacts.
- **Complete · add more.** The app's main content was generated with AI and is already finished and shipped, so the user has everything they need; generating more is optional. Example: Algo Theory Coach and Leetcode Practice Coach. Their guides, quizzes, step-by-steps and games are all in the app, and the harness can add more with the `add-*` or `harness` skills. The callout says: "This app's main content is complete: <input>. You can still generate more if you want."
- **Supplementary.** An optional extra the app can use to do more; it works without it. Example: food definition import in Nutrients. Foods come from the sample or the harness (`samples/definitions-food.json`), or from a prompt builder whose JSON the user pastes back.

**Primary:** the app relies on this info, e.g. scattered notes (Scattered Notes, button mounted in the header).

![[add-with-ai-widget-primary-scattered-notes.png]]

**Complete · add more:** the main content is already generated and shipped, more is optional, e.g. Algo Theory Coach (floating corner button).

![[add-with-ai-widget-complete-algo-theory-coach.png]]

**Supplementary:** an optional extra the app can use to do more, e.g. food definitions (Nutrients, floating corner button).

![[add-with-ai-widget-supplementary-nutrients.png]]

Accordion 2, with an example path and the Command switch on:

![[add-with-ai-widget-folder-path.png]]

Drop-in example (not a requirement, adapt to the app):

```html
<script src="harness-ai.js" defer
  data-app-id="app/nutrients" data-folder="nutrients" data-app="Nutrients"
  data-role="supplementary" data-input="food definitions to import"
  data-chat-steps="Go to Food Definitions and click Import on a food. | Click ✨ Have AI help me and type the serving and food. | Click Copy prompt, then open ChatGPT or Claude and paste it. | Paste the JSON reply under Paste AI response (JSON) and click Import."
  data-avoid=".app-nav"
  data-ask="Ask it to add or fix food definitions in `samples/definitions-food.json`. Reload, then go to Food Definitions and click Import sample to see the change."></script>
```


## Skill: Add with AI panel (users bring their own AI tokens)

Give this to your AI harness (Cursor, Claude Code) when adding the widget to an app.

> [!note]- Skill: Add with AI panel
> The app has no built-in AI, which keeps it free to run. Instead, a small panel tells users how to do the AI work with their own tool and tokens. They either open the app's folder in an AI harness and ask it to edit the data files, or copy a generated prompt into ChatGPT or Claude and paste the result back. This skill reads how the app does this, then adds or updates that panel.
>
> **1. Read the app first**
> - **Stack and icons:** find out whether the app is plain HTML/JS, PHP with jQuery/Bootstrap, or React/Next, and which icon set it loads (Font Awesome 4 uses `fa fa-copy`, Font Awesome 6 uses `fa-solid fa-copy`, or there may be none). Don't add or upgrade any library.
> - **What the AI edits:** the data files or folder (for example `data/*.json`, `inputs/<project>/`, `samples/*.json`), and any agent skills in `.agents/skills/`, `AGENTS.md` or a `GUIDE_*.md`.
> - **How changes come back:** usually the user reloads the page after their agent edits files. Some apps instead have an import box where the AI's JSON gets pasted.
> - **Existing reference:** check the app, and its sibling apps, for a shared `harness-ai.js` (a floating panel set up with `data-*` attributes), a `why-not-auto` `<details>` block, or a prompt builder. If one exists, reuse it instead of writing a new one.
>
> **2. Decide what the panel is for (required)**
> Pick one and say it in plain words at the top of the first accordion:
> - **Primary input:** this is where the user enters everything the app runs on, so the app is empty or useless without it. Scattered notes dumped into `inputs/<project>/` are an example.
> - **Complete (badge "Complete · add more"):** the app's main content was already generated with AI and shipped, so it is finished and the user needs nothing more. Say so, then say they can still generate more if they want. Algo Theory Coach and Leetcode Practice Coach are examples: "This app's main content is complete: guides, quizzes, drills, cases and cheatsheets. You can still generate more if you want."
> - **Supplementary input:** this is an extra piece of info the app can benefit from, so the app works without it but gets better with it. Importing food definitions into a nutrition tracker is an example.
>
> Also name the specific thing to enter, such as "your scattered notes" or "food definitions (name, serving, macros)", so the user knows what to paste or ask for.
>
> **Count the AI methods.** There are up to three ways to make the same data: the **harness** (open the folder in Cursor or Claude Code), a **chat prompt builder** inside the app (copy the prompt into ChatGPT or Claude), and the **user's own API key** entered in the app. Count only the methods the app already has. Don't build a new one just to fill a tab. If there are two or three, the panel gets one tab per method (**Harness**, **Chat**, **API key**, in that order), each with its own explanation. Put the primary, complete or supplementary line above the tabs. If there is only one method, use no tabs.
>
> **3. Place the trigger at a sensible corner**
> - **Default:** a floating pill at the bottom right labeled "✦ Add / edit with AI" (or specific, e.g. "✦ Add your notes with AI"). On narrow screens it shrinks to a round icon button.
> - **Avoid overlaps:** move it to the bottom left or lift it above fixed bottom bars, toasts or chat widgets.
> - **Toolbar option:** if the app has a clear header or toolbar, mount the button there and open the panel under it.
> - **Panel:** about 380px wide with `role="dialog"`, and it closes on Esc, an outside click or ×. Only one accordion is open at a time, and the panel remembers which one was last open.
>
> **4. First accordion: why, and what this panel is for**
> Open with the primary, complete or supplementary line from step 2. Then explain:
> - The app has no built-in AI so it can stay free, because the developer can't cover ongoing AI token costs. The user does the AI step with their own tool and tokens.
> - The options are copying a prompt into ChatGPT or Claude, opening the folder in an AI harness like Cursor or Claude Code, or bringing their own API key. An API key means trusting the app not to store or log it.
> - The steps:
>   1. Find the folder (copy its name and search for it with Spotlight or Windows search).
>   2. Open it in Cursor, Claude Code or another AI harness.
>   3. Ask the app-specific request, naming the exact file or skill (for example: "Ask it to add food definitions to `samples/definitions-food.json` using the `correct-food-typos` skill").
>   4. Reload, or import, to see the change.
>
> **5. Second accordion: folder path and command**
> - Explain that the app can remember the folder path in this browser only (`localStorage`), so next time the user can copy the path or a ready-made `cd` command without searching.
> - Include a path input with the placeholder `/Users/you/…/<folder>`, and a hint on how to copy a path: on a Mac, right-click in Finder, hold Option, then choose Copy as Pathname. On Windows, Shift + right-click, then choose Copy as path.
> - Include a **Path / Command** switch with an output box.
> - Command format: `cd /d "C:\…"` for a Windows path, `cd ~/'…'` when the path has a `!`, and otherwise `cd "…"` with `"`, `\`, `$` and backticks escaped.
> - Add a second hint: paste the command into a terminal, or paste the path into your AI tool's Open Folder.
> - Code snippets (the `cd` command, an example prompt, an example JSON shape) are examples to show the format, not something the user must use. Label them that way.
>
> **5b. A Chat tab, only when there is a second method**
> - The Harness tab holds accordions 1 and 2. The Chat tab only explains: the app has no built-in AI, its prompt builder writes the prompt, and the user runs it in ChatGPT or Claude with their own tokens. Then list the steps in the app (where to open the prompt builder, what to type, Copy prompt, where to paste the reply).
> - The Chat tab has no folder path accordion, since no folder is needed.
> - Use `role="tablist"`, `role="tab"` with `aria-selected`, and `role="tabpanel"`; arrow keys move between tabs, and the last tab picked is remembered. With `harness-ai.js`, set `data-chat-steps`.
>
> **5c. An API key tab, only when the app already takes the user's key**
> - Add it only if the app has its own field where the user enters an AI API key and the app calls the model with it. It goes last, after Harness and Chat.
> - Explain the steps in the app: where to paste the key, which provider it is for, what to run, and that usage is billed to the user's own account.
> - Always show this disclaimer in the tab, visible and not collapsed, with the words exactly as written:
>   "**Disclaimer:** Use at your own risk. Charges on your API key are billed to you by your AI provider. We do our best to keep your key secure and we do not save it to our server, but we cannot guarantee that it will never be hacked, misused by you or anyone using your device, or stolen somewhere else. The developer is not responsible for any unexpected charges or other losses. By entering your key, you accept these risks and release the developer from all liability."
> - Never send the key to your server, log it, or put it in a URL. Keep it in memory, or in this browser only if the user chooses to save it.
>
> **6. Copy and Clear buttons need icons**
> - **Copy:** a copy icon (Font Awesome `fa-copy`, or inline SVG of two overlapping rectangles) plus the text "Copy".
>   - On success, swap the icon for a check for about 1.6 seconds and announce "Copied …" in a polite `aria-live` status.
>   - Disable it while there's nothing to copy.
>   - Use `navigator.clipboard` in a secure context, and a hidden-textarea `execCommand('copy')` fallback otherwise.
> - **Clear:** an x-in-circle or eraser icon plus the text "Clear". It empties the path, removes the stored value, focuses the input and announces "Saved folder path cleared."
>
> **7. Match the app and verify**
> - Use the app's own styles, theme and icon set. A self-contained script with scoped class names (like `.hai-*`) is fine for plain apps.
> - Check accessibility: `aria-expanded` and `aria-controls` on accordion buttons, labels on inputs, and keyboard support.
> - Verify in a real browser: the trigger position on desktop and mobile widths, both accordions, every tab if there are two or three (including the API key disclaimer), Copy and Clear (including the icon swap) and the Path / Command switch. Then follow the user's commit and reporting rules.
>
> **Reference implementation (if available)**
> In the user's apps, `nutrients/harness-ai.js` is the shared panel, and the same file is in other apps. The food definition import modal in `nutrients/index.html` ("✨ Have AI help me", "Why is this not automatic", Copy prompt plus Open in ChatGPT or Claude, and "Paste AI response (JSON)") is the copy-and-paste-back version.
