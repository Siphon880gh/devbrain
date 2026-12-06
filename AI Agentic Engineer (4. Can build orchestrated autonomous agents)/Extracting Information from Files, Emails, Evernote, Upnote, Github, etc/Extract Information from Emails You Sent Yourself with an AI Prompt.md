Also: [[Extract Information from UpNote with an AI Prompt]] · [[Extract Information from Evernote with an AI Prompt]] · [[Extract Information from Your GitHub Repos with an AI Prompt]] · [[Extract Information from Any Folder with an AI Prompt]]

# Extract a specific topic from emails you sent yourself with one AI prompt

Emailing yourself is the fastest capture tool there is. It's already open on your phone, it works offline and syncs later, and there's no app to choose. You get something in the parking lot, hit compose, type your own address and a subject line, and send. Sometimes it's an idea. Sometimes it's a decision, a quote, a packing list, or a screenshot you don't want to lose.

Then the emails pile up between receipts and newsletters. Some have the whole thing in the subject and nothing in the body. Some are a screenshot with no text at all. Some say "THE idea" or "remember this" and you no longer know what that was.

This guide gives you a prompt for an AI coding agent that finds every email you sent yourself about a topic you name, groups the ones that describe the same item, and writes them up in one file. You pick whether that topic is a specific idea, a subject, or a type of information. It only reads. It never sends, labels, archives or deletes anything.

## What the prompt does

- Searches mail that's both from you and to you (plus any label or folder you use for notes-to-self).
- Keeps the messages that match your topic words in the subject or body.
- Groups emails that describe the same item, even across years.
- Treats subject-only emails as real hits and looks at attached screenshots to name them.
- Leaves your email address, other people's addresses and private replies out of the output.

## Before you start

You need an AI agent that can work on your computer, such as Cursor, Claude Code or the Codex CLI. Then pick how it reads your mail.

**Option 1: a mail connector.** Some agents can connect to Gmail or Outlook once you sign in. If yours can, the prompt uses it to search and read, which is the least work. Check that it is signed in to the right account before you start.

**Option 2: an export file.** If there's no connector, export the mail first:

- **Gmail:** Google Takeout can export Mail as an `.mbox` file, and you can limit it to certain labels.
- **Apple Mail:** select a mailbox and use Mailbox, Export Mailbox. You get an `.mbox` folder.
- **Other apps:** a folder of `.eml` files or a Maildir folder works too.

Put the export somewhere easy to find. The prompt reads the file and leaves your mailbox alone.

## Find the emails first

It helps to see what you're working with. In Gmail, this search shows mail you sent to yourself:

```text
from:me to:me
```

Narrow it with your topic words. Gmail treats words in curly braces as "any of these":

```text
from:me to:me {idea ideas}
```

Swap in whatever words match the question you're asking (`decision`, `quote`, `packing`, and so on). If you always use a label like "Notes to self", add it with `label:` and the label name. In Outlook, search for your own address in both the From and To fields to get the same list.

The prompt runs its own search, so this step is just for you. It's a quick way to see how many emails you're dealing with and whether your topic words are right.

## Pick what to find, then pick your words

A message matches when its subject or body has at least one topic word and at least one context word, as whole words, ignoring case.

| You're looking for | WHAT TO FIND | Topic words | Context words |
|---|---|---|---|
| Specific app or business ideas | app ideas | idea, ideas | app, biz, business, startup |
| A specific topic | talks to write | talk, article, post, essay | outline, pitch, draft |
| A type of information | home projects | build, fix, paint, garden | project, someday, house |
| Products you might buy | wishlist | buy, get, order | maybe, want, wishlist |
| Jokes and bits | jokes | joke, bit, line | funny, standup |

## The prompt

Fill in the top lines and paste the whole block into your agent.

````text
Extract and group a specific topic from emails I sent myself. Read-only.

WHAT TO FIND:   app ideas
                (or a topic, or a type of information: decisions, quotes, lists)
TOPIC WORDS:    idea, ideas
CONTEXT WORDS:  app, biz, business, startup
EXTRA SEARCH:   (optional) label or folder I use for notes-to-self
SOURCE:         Gmail connector
                (or: mbox file at ~/Downloads/takeout/Mail/All mail.mbox,
                 or: folder of .eml files, or: Maildir folder)
OUTPUT FILE:    ~/Documents/extracts/email.md

Rules:
1. Read only. Never send, reply, forward, label, archive, mark read, move or
   delete anything. If you use a connector, use only its search and read
   tools. Don't browse my mailbox in a web browser.
2. Candidate messages are ones sent from me to me, plus anything in EXTRA
   SEARCH. A candidate matches if its subject or body contains at least one
   TOPIC WORD and at least one CONTEXT WORD as whole words,
   case-insensitive.
3. Use only the part of each email I wrote. Drop quoted replies, signatures,
   forwarded headers and tracking links. Unwrap redirect links (for example
   Outlook safelinks) to the real URL.
4. Group messages that describe the same item (the same idea, the same topic,
   or the same piece of information) even if the wording differs. A message
   that only mentions the topic in passing (a long planning email, say)
   should be merged into a group only if it clearly describes it; mark it
   "body match".
5. A matched message with an empty body, or a body that only repeats the
   subject, is "subject-only". Keep it. If it has image attachments, look at
   them and name the item from the image when you can. Otherwise list it as
   "Untitled <WHAT TO FIND> (<date>)".
6. List what you skipped (off-topic, newsletters, receipts, duplicates), with
   a count for each reason.

Write OUTPUT FILE as Markdown:
- At the top: WHAT TO FIND, then messages scanned, matched, grouped and
  skipped.
- One section per group: a short plain name, a 1 to 3 sentence summary, and
  a bullet per source email with subject, date sent, and the message ID (not
  a mailbox URL).
- A "Subject-only emails" section and a "Skipped" section with counts.

Privacy: never write my email address, anyone else's address, phone numbers,
passwords or API keys into the output. Don't copy raw headers or save .eml
files. If an email includes someone else's message, leave their words out.
````

## What you get back

A single Markdown file for the question you asked. Each group has a name you'd recognize, a short summary, and the dates you sent yourself each version. Because email keeps exact timestamps, you can see how the same item came back to you over months.

## Tips for capturing by email

- Put a topic word in the subject line every time ("Idea: …", "Decision: …", "Quote: …"). Subject-only emails are fine; the prompt keeps them.
- If you use Gmail, set up a filter that labels mail from you to you as "Notes to self". It keeps your inbox clean and gives the prompt an extra way to find them.
- Screenshots are fine as attachments. The prompt reads them when the email has no text.

## FAQ

**Can the agent send email or delete anything?**
The prompt tells it to use only search and read, and to write only the output file. If your connector asks for permission to send or modify mail, you can decline; this task doesn't need it.

**Will my email address end up in the file?**
No. The prompt stores a message ID instead of an address or mailbox link, and it strips headers.

**What about notes I texted to myself?**
This prompt is for email. If your notes-to-self live in a messaging app, export that chat as text and adapt the source line; the matching and grouping rules work the same way.

**Does it work with Outlook?**
Yes, through an Outlook connector if your agent has one. Outlook's own export files use their own formats (`.pst` on Windows, `.olm` on Mac), so if you go the export route, ask the agent to convert the file to `.mbox` or `.eml` first.

## More guides in this series

- [[Extract Information from UpNote with an AI Prompt|Extract a specific topic from UpNote]]
- [[Extract Information from Evernote with an AI Prompt|Extract a specific topic from Evernote]]
- [[Extract Information from Your GitHub Repos with an AI Prompt|Extract a specific topic from your GitHub repos]]
- [[Extract Information from Any Folder with an AI Prompt|Extract a specific topic from any folder, including an Obsidian vault]]
