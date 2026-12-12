Git can make multiple git commits at a current point in the codebase, especially if you haven't been making commits for many changes. It will selectively add files and relevant lines of code for different git commits. It won't matter if the new work is staged or still unstaged.

You can also ask that the commits will be spaced out in a way that looks like you've been organically developing the code over a certain date range. And you also ask it to hide that an AI Agent contributed (Contributors section in Github). Perhaps this is for portfolio reasons.

## Prompt

Prompt:
- Adjust the date range:
	- "I'd like the git commit dates to be between 1/1/26 to 2/1/26" - OR -
	- "I'd like the git commit dates to be on the same date 1/1/26."
```
Plan on how to make the git commits as if we developed the code organically over time.

Make sure to space out the git commit time. I'd like the git commit dates to be between 1/1/26 to 2/1/26

Then make those git commits. Remove co-author lines from any AI agent in these new commits.
```

---

## Interactive Skill (If Preferred)

If you want to tell AI: "Lets make the commits spaced out per local skill" and for it to interactively ask you specifics like date ranges (with recommendations), install this skill by Weng (Weng Fei Fung):
https://github.com/Siphon880gh/skill-commits-spaced-out-and-organic

It may ask a series of questions that you answer to determine how to split out the commits:
![[Pasted image 20261211042610.png]]
^ It talks about Friday evening and work hours because it's Friday 12am when I was calling this skill. That's fine.
^ The above is from Cursor editor

---

## Report what's been committed

Your mileage may vary. Here's cursor-agent cli's report:
![[Pasted image 20261211035905.png]]