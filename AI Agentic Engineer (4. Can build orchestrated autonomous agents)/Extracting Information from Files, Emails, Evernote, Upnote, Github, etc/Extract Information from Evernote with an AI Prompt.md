Also: [[Extract Information from UpNote with an AI Prompt]] · [[Extract Information from Emails You Sent Yourself with an AI Prompt]] · [[Extract Information from Your GitHub Repos with an AI Prompt]] · [[Extract Information from Any Folder with an AI Prompt]]

# Extract a specific topic from Evernote with one AI prompt

If you've used Evernote for a while, you probably have a long tail of tiny notes. "Idea." "Remember this." A photo of a whiteboard. A web clip you saved because it reminded you of something you wanted to build, cook, write or buy. A decision you didn't want to lose. Each one made sense the moment you saved it.

The trouble shows up when you want everything on one subject. The notes are split across notebooks, some of them are the same item saved three times over two years, and a fair number are just a title with an image underneath. Evernote search will find a keyword. It won't hand you "here are the distinct items on this topic, and here's every note behind each one."

This guide gives you a copy-paste prompt for an AI coding agent. You pick what to pull out: a specific idea, a specific topic, or a type of information. It does that without changing anything in Evernote.

## What the prompt does

- Reads an Evernote export (or, if you prefer, a copy of Evernote's local data) and never writes back.
- Finds every note that matches the topic or type of information you name, in the title or the body.
- Groups notes that describe the same thing.
- Keeps title-only notes, and looks at their images to work out what the note was about.
- Gives you one Markdown file with the groups, dates and source notes, plus a list of what it skipped.

## Before you start

You need an AI agent that can read files on your computer, such as Cursor, Claude Code or the Codex CLI.

Then pick one of two ways to give it your notes.

**Option 1: an ENEX export (any OS, recommended).** ENEX is Evernote's own export format, an XML file with each note's title, content, dates, tags and attachments. In Evernote, export the notebooks you care about (or select a batch of notes) and choose the ENEX format. Put the `.enex` files in one folder. This works on Mac, Windows and Linux, and nothing in Evernote is touched.

**Option 2: Evernote's local data (desktop app).** Recent desktop versions keep a local cache that includes a `conduit-storage/` folder. On a Mac that's usually `~/Library/Application Support/Evernote/`, or `~/Library/Containers/com.evernote.Evernote/Data/Library/Application Support/Evernote/` if you installed from the App Store. On Windows, check `%APPDATA%\Evernote\`. This route can produce links that open each note in Evernote, but it only sees notes the app has cached on that computer. The prompt copies the files first and reads the copy.

If you're not sure, start with option 1.

## Pick what to find, then pick your words

`WHAT TO FIND` is the question. Topic words and context words are how the prompt spots matching notes. A note matches when it contains at least one topic word and at least one context word, as whole words, ignoring case.

| You're looking for | WHAT TO FIND | Topic words | Context words |
|---|---|---|---|
| Specific app or business ideas | app ideas | idea, ideas | app, biz, business, side hustle |
| A specific topic | trips, or "Japan 2024" | trip, travel, visit | want, someday, itinerary |
| A type of information | books to write | book, novel, chapter | plot, character, outline |
| Classes or skills to learn | skills | learn, course, class | want, someday, practice |
| Gift lists | gifts | gift, present | birthday, christmas, list |

Notes that should be included even though they miss the words can go in the "always include" line by exact title.

## The prompt

Fill in the top lines and paste the whole block into your agent.

````text
Extract and group a specific topic from Evernote. Read-only.

WHAT TO FIND:   app ideas
                (or a topic, or a type of information: trips, gifts, quotes)
TOPIC WORDS:    idea, ideas
CONTEXT WORDS:  app, biz, business, side hustle
ALWAYS INCLUDE (exact note titles, optional):
SOURCE:         ENEX folder at ~/Documents/evernote-export/
                (or: "Evernote local data" to use the desktop app's cache)
OUTPUT FILE:    ~/Documents/extracts/evernote.md

Rules:
1. Never write to Evernote or its data folder.
   - ENEX: read every .enex file in the folder. Each <note> has <title>,
     <content> (ENML inside CDATA), <created>, <updated>, <tag> and
     <resource> elements (base64 <data> plus <mime>).
   - Local data: find the Evernote folder that contains conduit-storage/,
     copy the SQLite files you need to a temp folder, inspect the schema, and
     tell me which tables hold titles, text, dates, the trashed state and
     attachments before you continue. Query only the copy. Delete the copy
     when done. If you can't open the folder, stop and tell me.
2. A note matches if its title or body text contains at least one TOPIC WORD
   and at least one CONTEXT WORD as whole words, case-insensitive. Also
   include every ALWAYS INCLUDE title. Skip trashed notes.
3. Read every match. Group notes that describe the same item (the same idea,
   the same topic, or the same piece of information) even if they're worded
   differently. A body-only match is often a planning note; merge it into a
   group only when it clearly describes that item, and mark it "body match".
4. A matched note whose body is empty or only repeats its title is
   "title-only". Keep it. If it has image attachments, look at them and name
   the item from the image when you can; otherwise list it as
   "Untitled <WHAT TO FIND> (<created date>)". If you're reading local data
   and the note's body isn't cached, say so.
5. List what you skipped (off-topic, duplicate, link-only web clip, trashed),
   with a count for each reason.

Write OUTPUT FILE as Markdown:
- At the top: WHAT TO FIND, then notes scanned, matched, grouped and skipped.
- One section per group: a short plain name, a 1 to 3 sentence summary, and
  a bullet per source note with title, notebook (if known), created and
  updated dates, and tags.
- If you used local data and have the note's GUID, add an evernote:///view/
  link. ENEX files don't carry note IDs, so in that case title and created
  date are enough for me to find it.
- A "Title-only notes" section and a "Skipped" section with counts.

Privacy: don't copy phone numbers, email addresses, passwords, API keys or
anyone else's private messages into the output. Quote only what the summary
needs. Don't save the decoded attachments anywhere except a temp folder you
delete afterwards.
````

## What you get back

One Markdown file with the items on your chosen topic grouped and named, every source note listed under its group, and a short skipped list so you can see nothing went missing. On an older account the list usually shrinks a lot once duplicates merge, and the repeats become obvious. You might find the same "meal planner" note saved in three different years, each time worded as if it were new.

## Tips for the next round

- Add a topic word to new note titles as you capture them ("Trip: …", "Decision: …", "Quote: …"). Future runs get much more accurate.
- Web clips count as notes. If you clip pages for later, mention the clipped page's subject in the title so the prompt can tell a source from a reading-list item.
- You can run the prompt on just one notebook export to test it before doing the whole account.

## FAQ

**Is the ENEX export safe?**
Exporting is read-only: Evernote writes a file and leaves your notes alone. The prompt only reads that file.

**Do I need the Evernote desktop app?**
Only for option 2. An ENEX export works without the prompt ever touching the app.

**Why are some notes "title-only"?**
Usually because you saved a photo or screenshot with a one-word title, or because the desktop app hasn't cached that note's body. The prompt still lists them so they don't get lost.

**Can it handle notes in other languages?**
The matching is word-based, so put your topic words in the language you write in. You can list words from more than one language on the same line.

## More guides in this series

- [[Extract Information from UpNote with an AI Prompt|Extract a specific topic from UpNote]]
- [[Extract Information from Emails You Sent Yourself with an AI Prompt|Extract a specific topic from emails you sent yourself]]
- [[Extract Information from Your GitHub Repos with an AI Prompt|Extract a specific topic from your GitHub repos]]
- [[Extract Information from Any Folder with an AI Prompt|Extract a specific topic from any folder, including an Obsidian vault]]
