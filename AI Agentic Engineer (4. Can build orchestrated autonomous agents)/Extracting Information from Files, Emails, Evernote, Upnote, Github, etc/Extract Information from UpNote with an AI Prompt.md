Also: [[Extract Information from Evernote with an AI Prompt]] · [[Extract Information from Emails You Sent Yourself with an AI Prompt]] · [[Extract Information from Your GitHub Repos with an AI Prompt]] · [[Extract Information from Any Folder with an AI Prompt]]

# Extract a specific topic from UpNote with one AI prompt

You're in the shower and something worth keeping shows up. A gift for your sister. A name for the podcast. A decision about Monday's meeting. A quote you don't want to lose. You dry off, open UpNote, type six words into a new note, and get on with your day.

That works until you want every note on one subject in one place. By then they're spread across 40 notes with titles like "idea", "ooh", "decision", and "Biz 2", and half of them say the same thing in different words. UpNote's search finds notes that contain a word. It doesn't tell you that the note from March and the note from June are the same item, and it doesn't know whether you meant ideas, a topic, or a type of information.

This guide gives you a prompt you can paste into an AI coding agent. You pick what to pull out: a specific idea, a specific topic, or a type of information (quotes, decisions, recipes, TODOs). It reads your UpNote notes without changing them, pulls every matching note, merges the duplicates, and hands you one file grouped by theme.

## What the prompt does

- Finds every note that matches the topic or type of information you name, in the title or the body.
- Groups notes that describe the same thing, even when the wording differs.
- Keeps the created and modified dates, plus a link that opens the original note in UpNote.
- Flags "title-only" notes (the ones where you typed the title and nothing else) instead of throwing them away. If the note has a screenshot, it looks at the image to figure out what you meant.
- Lists what it skipped and why, with counts, so nothing disappears quietly.

It never edits, moves or deletes a note. It works from a copy of the database.

## Before you start

You need an AI agent that can read files on your computer, such as Cursor, Claude Code or the Codex CLI. A chat window that can't see your files won't work for this one.

You also need to know where UpNote keeps its data. These are the usual places:

| OS | Folder to check |
|---|---|
| macOS | `~/Library/Containers/com.getupnote.desktop/Data/Library/Application Support/UpNote/` |
| Windows | `%APPDATA%\UpNote\` |
| Linux | `~/.config/UpNote/` |

Look for a file called `upnote.sqlite3` and an `images/` folder next to it.

On a Mac, the agent might get `Operation not permitted` when it tries to open that folder. That's macOS protecting another app's data. You can give your editor or terminal Full Disk Access under System Settings, Privacy & Security, or skip the database entirely: if your UpNote version can export notes to files, export them to a folder and point the prompt at that folder instead.

## Pick what to find, then pick your words

`WHAT TO FIND` is the question. Topic words and context words are how the prompt spots matching notes. A note matches when it contains at least one word from each list. That keeps it from grabbing every note that happens to say "idea" or "notes".

| You're looking for | WHAT TO FIND | Topic words | Context words |
|---|---|---|---|
| Specific app or business ideas | app ideas | idea, ideas | app, biz, business, startup |
| A specific topic | client X, or "pricing" | (the topic) | note, meeting, email, recap |
| A type of information | decisions | decided, decision, chose | because, instead, rule |
| Quotes to reuse | quotes | quote, said, excerpt | article, book, talk |
| Recipes to try | recipes | recipe, cook, bake | try, want, save |
| Things to fix around the house | home fixes | fix, repair, replace | house, kitchen, car, todo |

Matching is whole-word and case-insensitive, so "App idea", "app IDEA" and "idea for an app" all count. "Happy" does not count as "app".

Got a few notes that miss the words but belong in the list anyway? Put their exact titles in the "always include" line of the prompt.

## The prompt

Copy this, fill in the lines at the top, and paste it into your agent.

````text
Extract and group a specific topic from UpNote. Read-only.

WHAT TO FIND:  app ideas
               (or a topic, or a type of information: decisions, quotes, recipes)
TOPIC WORDS:   idea, ideas
CONTEXT WORDS: app, biz, business, startup
ALWAYS INCLUDE (exact note titles, optional):
OUTPUT FILE:   ~/Documents/extracts/upnote.md

Rules:
1. Never write to UpNote. Find the data folder (on macOS usually
   ~/Library/Containers/com.getupnote.desktop/Data/Library/Application Support/UpNote/,
   on Windows %APPDATA%\UpNote\, on Linux ~/.config/UpNote/). Confirm it holds
   upnote.sqlite3 before reading. If you can't open it, stop and tell me; don't
   work around the permission. If I give you an export folder instead, use that.
2. Copy upnote.sqlite3 (and any -wal / -shm files next to it) to a temp folder
   and query only the copy. Delete the copy when you're done.
3. Look at the schema first and tell me which tables and columns hold the note
   title, body (HTML), created date, modified date, trashed flag and attached
   file ids before you continue.
4. A note matches if its title or body contains at least one TOPIC WORD and at
   least one CONTEXT WORD as whole words, case-insensitive. Also include every
   ALWAYS INCLUDE title. Skip notes that are in the trash.
5. Read every match. Group notes that describe the same item (the same idea,
   the same topic, or the same piece of information), even if the wording is
   different. A note that only matches in the body is often a planning or
   strategy note: merge it into a group only if it clearly describes that same
   item, and mark it "body match".
6. A matched note whose body is empty or only repeats the title is "title-only".
   Keep it. If it has image attachments, look at them and name the item from the
   picture when you can. If there's nothing to go on, list it as
   "Untitled <WHAT TO FIND> (<created date>)".
7. List what you skipped (for example: not really about the topic, duplicate,
   link-only), with a count per reason.

Write OUTPUT FILE as Markdown:
- At the top: WHAT TO FIND, then how many notes you scanned, matched, grouped
  and skipped.
- One section per group, with a short plain name, a 1 to 3 sentence summary
  in my own words from the notes, and a bullet per source note: title, created
  date, modified date, and a link in the form
  upnote://x-callback-url/openNote?noteId=<id>
- A "Title-only notes" section.
- A "Skipped" section with counts.

Privacy: don't copy phone numbers, email addresses, passwords or API keys into
the output, even if a note contains them. Quote only as much of a note as the
summary needs.
````

## What you get back

A single Markdown file you can open anywhere. Instead of dozens of loose notes you get a shorter list of groups for the question you asked, each with a one-line name, a summary, and links back to every note that fed it. Clicking a link opens the original note in UpNote, so you can still read your exact 2 a.m. wording.

The "Title-only notes" section is often the most useful part. Those are the items you were sure you'd remember.

## Make it work better next time

The prompt does the cleanup, but a couple of capture habits make it sharper:

- Start the title with the kind of thing it is ("Gift idea: …", "Decision: …", "Quote: …"). It costs two seconds and the match becomes almost perfect.
- If you screenshot something that belongs with the note, drop the screenshot in. The prompt reads images for title-only notes.
- Don't reorganize your notebooks to make this work. Capture where it's easiest; let the prompt do the sorting later.

## FAQ

**Will this change or delete my UpNote notes?**
No. The prompt tells the agent to copy the database and read only the copy. It has no step that writes to UpNote. If you want extra assurance, quit UpNote before running it and check that your note count is the same afterwards.

**Does it work with notes synced from my phone?**
Yes, as long as they have synced to the desktop app on the computer where you run the prompt.

**Can I search for more than one topic?**
Run it once per question with different word lists and a different output file. Mixing unrelated questions in one run makes the grouping worse.

**Why not just use UpNote's search?**
Search finds notes with a word in them. It doesn't merge the five notes that are really one item, and it doesn't tell you what's inside a title-only note with a screenshot.

## More guides in this series

- [[Extract Information from Evernote with an AI Prompt|Extract a specific topic from Evernote]]
- [[Extract Information from Emails You Sent Yourself with an AI Prompt|Extract a specific topic from emails you sent yourself]]
- [[Extract Information from Your GitHub Repos with an AI Prompt|Extract a specific topic from your GitHub repos]]
- [[Extract Information from Any Folder with an AI Prompt|Extract a specific topic from any folder, including an Obsidian vault]]
