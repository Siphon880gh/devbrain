Also: [[Extract Information from UpNote with an AI Prompt]] · [[Extract Information from Evernote with an AI Prompt]] · [[Extract Information from Emails You Sent Yourself with an AI Prompt]] · [[Extract Information from Any Folder with an AI Prompt]]

# Extract a specific topic from your GitHub repos with one AI prompt

Some people write things down. Developers often skip that step and run `git init`. A Saturday morning turns into a repo with a README, a half-built screen and a name you thought was clever. Then the next thing arrives.

A few years of that and your GitHub account is a second notes app. There are three to-do apps, two habit trackers, a budgeting tool that's really the same project as the expense script from 2021, plus forks, client work, and experiments you barely remember. Some are private, and a lot of them have a one-line description or none at all.

This guide gives you a prompt for an AI coding agent that lists the repos you own, reads what each one is actually about, and groups the ones that belong together. You pick the question: every repo, a specific kind of project, a topic (games, billing, Chrome extensions), or a type of information you want out of the account. It only reads. It doesn't clone, archive, rename or delete anything.

## What the prompt does

- Lists every repo in your account, private ones included, with language, stars, last push date and whether it's a fork or archived.
- Reads each repo's description, topics and README so it can describe repos that have no description.
- Groups repos that are versions of the same project or the same topic.
- Optionally filters to one question (just the games, say, or just the finance tools).
- Optionally adds project folders on your computer that never made it to GitHub.
- Gives each group a short status note based on what's there (how far along it looks, when it was last pushed).

## Before you start

You need:

- An AI agent that can run commands on your computer, such as Cursor, Claude Code or the Codex CLI.
- The GitHub CLI (`gh`), signed in with `gh auth login`. Signing in is what lets it see your private repos.

You can test that it works by listing your repos yourself:

```bash
gh repo list YOUR_USERNAME --limit 1000 \
  --json name,description,visibility,primaryLanguage,stargazerCount,pushedAt,isFork,isArchived,url
```

`--limit 1000` matters: without it, `gh` returns only the first 30 repos.

## Pick what to find (or don't)

You can run the prompt on everything, which is the best first pass. Or filter it the same way the note-app guides do: a repo matches when its name, description, topics or README contain at least one topic word and at least one context word.

| You're looking for | WHAT TO FIND | Topic words | Context words |
|---|---|---|---|
| Everything | all repos | (leave blank) | (leave blank) |
| A specific kind of project | games | game, puzzle, arcade | play, level, score |
| A specific topic | money tools | budget, expense, invoice, stock | tracker, app, tool |
| A type of information | productivity apps | todo, habit, focus, timer | app, tracker, extension |
| Chrome extensions | extensions | extension, chrome | manifest, popup |

## The prompt

Fill in the top lines and paste the whole block into your agent.

````text
Extract and group a specific topic from my GitHub repos. Read-only.

WHAT TO FIND:    all repos
                 (or a kind of project, a topic, or a type of information)
GITHUB USER:     YOUR_USERNAME
TOPIC WORDS:     (blank = everything)
CONTEXT WORDS:   (blank = everything)
LOCAL FOLDERS:   (optional) ~/code, ~/projects
SKIP:            (optional) patterns like *-backup, archive/*, client work
OUTPUT FILE:     ~/Documents/extracts/github.md

Rules:
1. Read only. Don't clone, push, fork, star, archive, rename, transfer or
   delete anything, and don't open issues or PRs. Use the gh CLI only.
2. List repos with:
   gh repo list <GITHUB USER> --limit 1000 --json name,nameWithOwner,description,visibility,primaryLanguage,stargazerCount,pushedAt,isFork,isArchived,url,homepageUrl,repositoryTopics
3. For each repo, read the README with
   gh api repos/<owner>/<repo>/readme (decode the base64 content). If there
   is no README, use the description, topics and repo name. Don't fetch
   other files unless the README is empty and the purpose is unclear; then
   read only the top-level file list.
4. If TOPIC WORDS and CONTEXT WORDS are filled in, keep repos whose name,
   description, topics or README contain at least one word from each list
   (whole words, case-insensitive). Otherwise keep everything except SKIP.
5. If LOCAL FOLDERS are given, list each project folder in them (a folder
   with its own README, package.json, composer.json, index.html or .git).
   Read only. Match a local folder to a GitHub repo when the remote URL or
   name lines up, and treat it as the same project rather than a new one.
6. Group repos and folders that are versions of the same item (same purpose
   or same topic, even with a different name or stack). Forks of other
   people's projects go in their own "Forks" group unless I clearly built
   on them.
7. For each group, write a one-line status note: how far along it looks
   (README only, prototype, working app, deployed), when it was last pushed,
   and what seems to be missing. Be honest; "probably let it go" is a fine
   answer when the question is which projects to finish.

Write OUTPUT FILE as Markdown:
- At the top: WHAT TO FIND, then repos and folders scanned, kept, grouped
  and skipped.
- One section per group: a short plain name, a 1 to 3 sentence description
  of the topic or project, the status note, and a bullet per repo or folder
  with name, visibility (mark private repos "private"), language, last push
  date, stars, fork/archived flags, and URL or local path.
- A "Forks" section, an "Archived" section and a "Skipped" section with
  counts.

Privacy: this file may list private repos, so keep it on my computer and
don't publish it. Don't copy API keys, tokens, .env values, passwords or
anyone's email address from a README into the output. If a README names a
client or employer, refer to them generically ("client project").
````

## What you get back

A single page that shows your GitHub account as groups instead of a flat repo list. Related repos sit together, each group says plainly how far along it is, and the forks and archived experiments are moved out of the way. Watch for groups where the same topic got started more than once. Something you keep coming back to is often the one worth picking back up.

If you also ran the [[Extract Information from UpNote with an AI Prompt|UpNote]], [[Extract Information from Evernote with an AI Prompt|Evernote]], [[Extract Information from Emails You Sent Yourself with an AI Prompt|email]] or [[Extract Information from Any Folder with an AI Prompt|folder]] prompts, you can ask the agent to merge the files: "Match the items in these roundups to the GitHub groups, and list topics that have no code yet."

## Tips

- Give new repos a one-line description when you create them. It's the single biggest help for this kind of cleanup.
- Add a couple of GitHub topics (like `game` or `chrome-extension`) to repos you care about. The prompt reads them.
- Run it again every few months. The "last pushed" dates make it obvious which projects are still alive.

## FAQ

**Does it need my GitHub password or a token?**
It uses the GitHub CLI's normal sign-in (`gh auth login`). You don't paste a token into the prompt.

**Will it change my repositories?**
No. The prompt allows only `gh repo list` and reading README files through the API. It doesn't clone anything.

**Can I share the output?**
Only after you remove the private repos. The file lists them on purpose so your local view is complete.

**What about repos in an organization?**
Run the prompt again with the organization name as the GitHub user, or ask the agent to include both in one run.

## More guides in this series

- [[Extract Information from UpNote with an AI Prompt|Extract a specific topic from UpNote]]
- [[Extract Information from Evernote with an AI Prompt|Extract a specific topic from Evernote]]
- [[Extract Information from Emails You Sent Yourself with an AI Prompt|Extract a specific topic from emails you sent yourself]]
- [[Extract Information from Any Folder with an AI Prompt|Extract a specific topic from any folder, including an Obsidian vault]]
