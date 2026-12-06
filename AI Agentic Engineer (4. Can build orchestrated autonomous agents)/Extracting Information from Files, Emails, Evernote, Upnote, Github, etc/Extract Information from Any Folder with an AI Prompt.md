Also: [[Extract Information from UpNote with an AI Prompt]] · [[Extract Information from Evernote with an AI Prompt]] · [[Extract Information from Emails You Sent Yourself with an AI Prompt]] · [[Extract Information from Your GitHub Repos with an AI Prompt]]

# Extract a specific topic from any folder (including an Obsidian vault) with one AI prompt

An Obsidian vault is a folder of Markdown files. So is a Dropbox dump of old notes, a directory of screenshots you never filed, or the `Projects` folder on your desktop. If what you want is already sitting on disk, you don't need an app export or a mail connector. You point an AI coding agent at that folder, tell it what to pull out, and it writes one file. It never writes back into the folder.

You pick the question: a specific idea, a specific topic, or a type of information (decisions, quotes, TODOs, meeting notes). The [[Extract Information from UpNote with an AI Prompt|UpNote]] and [[Extract Information from Evernote with an AI Prompt|Evernote]] prompts do this job against those apps' databases. This is the version you use when the source is files: a whole vault, one subfolder of a vault, or any other directory you name.

## What the prompt does

- Walks the folder you name, including subfolders.
- Matches files by your topic words in the filename, the body, and (for Markdown) YAML frontmatter and tags.
- Groups files that describe the same idea, the same topic, or the same piece of information.
- Keeps title-only notes. If a note is empty but has an image, it looks at the image.
- For an Obsidian vault, it uses note titles, properties, and `[[wikilinks]]` as grouping hints, and it skips `.obsidian/` and `.trash/`.
- Lists what it skipped, with counts.

It never creates, edits, moves, or deletes anything in the source folder.

## Before you start

You need an AI agent that can read files on your computer, such as Cursor, Claude Code or the Codex CLI.

Then pick the folder. You can point it at a whole vault or at one specific directory inside it.

| What you have | Point SOURCE FOLDER at |
|---|---|
| An Obsidian vault | The vault root (the folder that contains `.obsidian/`) |
| One area of a vault | A subfolder, such as `Projects/` or `Daily notes/` |
| Exported notes | The folder you exported into |
| Mixed files (Markdown, PDF, images) | That directory |

If the agent hits `Operation not permitted`, the folder is in a macOS-protected location (Desktop, Documents, Downloads, or iCloud). Give the editor or terminal Full Disk Access, or copy the folder somewhere it can already read and point the prompt at the copy.

If the vault lives in iCloud, Dropbox, or Google Drive, wait until the files are actually on disk. Online-only placeholders look like files and then fail when the agent opens them.

If the folder is huge, the prompt tells the agent to stop and report the file count before scanning, so you can narrow the path first.

## Pick what to find, then pick your words

`WHAT TO FIND` is the question. A file matches when its filename or body contains at least one topic word and at least one context word, as whole words, ignoring case. For Markdown, it also looks in frontmatter values and `#tags`.

| You're looking for | WHAT TO FIND | Topic words | Context words |
|---|---|---|---|
| Specific app or business ideas | app ideas | idea, ideas | app, biz, business, startup |
| A specific topic | a project name, or "pricing" | (the topic) | note, meeting, recap |
| A type of information | decisions | decided, decision, chose | because, instead, rule |
| Quotes to reuse | quotes | quote, said, excerpt | article, book, talk |
| Unfinished work | TODOs | todo, wip, draft | later, someday, unfinished |
| Meeting notes on a project | meeting notes | meeting, standup, notes | (your project name) |

Matching is whole-word and case-insensitive, so `App idea.md`, `#idea`, and a body that says "idea for an app" all count. `Happy` does not count as `app`.

Files that miss the words but belong anyway can go on the "always include" line by exact filename or note title.

## The prompt

Copy this, fill in the lines at the top, and paste it into your agent.

````text
Extract and group a specific topic from a folder on my computer. Read-only.

SOURCE FOLDER:  /path/to/folder-or-vault
WHAT TO FIND:   app ideas
                (or a topic, or a type of information: decisions, quotes, TODOs)
TOPIC WORDS:    idea, ideas
CONTEXT WORDS:  app, biz, business, startup
ALWAYS INCLUDE (exact filenames or note titles, optional):
FILE TYPES:     md, txt, markdown, pdf, png, jpg, jpeg, webp, html
EXCLUDE:        .obsidian, .trash, .git, node_modules, dist, build, .DS_Store
OUTPUT FILE:    ~/Documents/extracts/folder.md

Rules:
1. Read only. Never create, edit, move, rename or delete anything under
   SOURCE FOLDER. Write only OUTPUT FILE, which must sit outside SOURCE.
2. If SOURCE FOLDER contains a .obsidian directory, treat it as an Obsidian
   vault. Skip .obsidian/, .trash/, and every EXCLUDE path. If a path is
   blocked by the OS, stop and tell me; don't work around the permission.
3. If the folder looks huge (more than about 5,000 candidate files after
   EXCLUDE), stop, tell me the count, and wait before scanning.
4. Recurse through subfolders. Consider files whose extension is in FILE
   TYPES. For Markdown and text, read the file. For PDF, extract text. For
   images, look at them only when the file itself matches or when a matched
   note embeds or links to them.
5. A file matches if its filename, body, YAML frontmatter or #tags contain
   at least one TOPIC WORD and at least one CONTEXT WORD as whole words,
   case-insensitive. Also include every ALWAYS INCLUDE title or filename.
   Skip empty files that have no image.
6. For Markdown:
   - The note title is the `title:` frontmatter field if present, otherwise
     the filename without the extension (Obsidian-style).
   - Read YAML properties (created, updated, date, tags, aliases).
   - Use [[wikilinks]] as a grouping hint: notes that link to each other and
     describe the same thing belong together. Do not follow a wikilink out
     of SOURCE FOLDER.
   - A daily note (filename starting with YYYY-MM-DD) can match; mark it
     "daily note".
   - Skip template files (folders named Templates, or files whose body is
     mostly template syntax such as <% or {{date}}).
7. Read every match. Group files that describe the same item (the same idea,
   the same topic, or the same piece of information), even if the wording
   differs. A body-only match is often a planning note; merge it into a
   group only when it clearly describes that same thing, and mark it
   "body match".
8. A matched note whose body is empty or only repeats its title is
   "title-only". Keep it. If it embeds or sits next to an image, look at
   the image and name it from the picture when you can. Otherwise list it
   as "Untitled <WHAT TO FIND> (<created date>)".
9. Dates: prefer frontmatter created/date and updated/modified. If those
   are missing, use a YYYY-MM-DD prefix in the filename, then the file's
   modified time.
10. List what you skipped (off-topic, template, duplicate, binary with no
    text), with a count for each reason.

Write OUTPUT FILE as Markdown:
- At the top: WHAT TO FIND, then files scanned, matched, grouped and
  skipped. Note whether SOURCE looked like an Obsidian vault.
- One section per group: a short plain name, a 1 to 3 sentence summary
  from the source files, and a bullet per source file with title, path
  relative to SOURCE FOLDER, created and updated dates, and tags.
- For vault notes, add an Obsidian URI (URL-encode vault and file):
  obsidian://open?vault=<vault folder name>&file=<path relative to vault>
- A "Title-only notes" section and a "Skipped" section with counts.

Privacy: don't copy phone numbers, email addresses, passwords, API keys,
tokens or .env values into the output. Quote only what the summary needs.
Don't copy whole notes. If a note names a client or employer, refer to
them generically ("client project").
````

## What you get back

A single Markdown file outside the folder you scanned, for the question you asked. Related notes sit together even if they lived in different subfolders, and title-only notes stay in the list instead of disappearing. If you pointed it at a vault, each bullet has a link that opens that note in Obsidian.

If you already ran the [[Extract Information from UpNote with an AI Prompt|UpNote]], [[Extract Information from Evernote with an AI Prompt|Evernote]], [[Extract Information from Emails You Sent Yourself with an AI Prompt|email]] or [[Extract Information from Your GitHub Repos with an AI Prompt|GitHub]] prompts, you can ask the agent to merge this file with those roundups the same way.

## Tips for the next round

- For a first pass, point SOURCE FOLDER at one subfolder, not the whole vault.
- Put a topic word in the note title or in a tag (`#idea`, `#decision`, `#quote`) when you capture. Later runs get much more accurate.
- Screenshots dropped into a note, or sitting next to a title-only file, are useful. The prompt reads them when the text is missing.
- Don't reorganize the vault to make this work. Capture where it's easiest; let the prompt do the sorting later.

## FAQ

**Will this change my vault or folder?**
No. The prompt writes only the output file, and that file has to live outside the source folder.

**Does it need an Obsidian plugin or API?**
No. It reads the files on disk. The `obsidian://` links in the output are URIs that Obsidian already understands.

**Can I use this on a folder that isn't a vault?**
Yes. If there's no `.obsidian` directory, it treats the path as a plain folder of files. Wikilinks and properties are used when they're present in Markdown, and ignored when they aren't.

**What about PDFs and images with no matching filename?**
PDFs are searched for the topic words. Images are opened when a matched note links to them, or when the image file itself matches. The prompt does not caption every image in the folder.

**Can I search for more than one kind of information?**
Run it once per question with different topic words and a different output file. Mixing unrelated questions in one run makes the grouping worse.

## More guides in this series

- [[Extract Information from UpNote with an AI Prompt|Extract a specific topic from UpNote]]
- [[Extract Information from Evernote with an AI Prompt|Extract a specific topic from Evernote]]
- [[Extract Information from Emails You Sent Yourself with an AI Prompt|Extract a specific topic from emails you sent yourself]]
- [[Extract Information from Your GitHub Repos with an AI Prompt|Extract a specific topic from your GitHub repos]]
