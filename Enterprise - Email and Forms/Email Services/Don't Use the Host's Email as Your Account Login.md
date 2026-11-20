If the same company sells you web hosting, the domain, **and** email (IONOS, Hostinger, GoDaddy, and similar bundles), do **not** use the mailbox they create as:

- the login email for that hosting / registrar account
- the recovery or primary email on that account

Use an email that still works if **their** mail or DNS is down. A personal Gmail, iCloud, Outlook, Google Workspace on a different domain, or any mailbox whose DNS is not on this same provider.

## Why this locks you out

Password resets, magic links, and 2FA codes go to the account email. That mailbox depends on this provider's DNS and mail servers.

If their email service or DNS goes down, the reset message never arrives — and you often cannot fix DNS or mail without already being logged in.

The same circular trap happens later if you lose the password and the only recovery path is "we emailed a code to `you@yourdomain.com`."

## What to do instead

- Sign up with an email you already own elsewhere
- Keep that address as the account owner / recovery email even after you create `you@yourdomain.com` for day-to-day business mail
- Record the dashboard URL and **which independent email owns the account** in your ACC / webhost details document

This is separate from whether the included mailbox is good enough for sending mail. For that decision, see [[Email Service Tier Decision Making]].
