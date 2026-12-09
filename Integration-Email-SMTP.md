**What it is:** [Nodemailer](https://nodemailer.com/) is a library that sends email through any SMTP mail server. Our example setup uses Gmail's SMTP server.

## What we use

One email only: **"Your BeyondNeuro sign-in code"**, which contains the six-digit code from [Better Auth](Integration-Better-Auth). The app sends no newsletters or reminders.

## How it fits together

`server/utils/auth.ts` creates one Nodemailer connection (port 587). Better Auth calls it whenever someone asks for a code on the sign-in page.

## Why we chose it

- It works with any email provider, so the partner can switch from Gmail to their own mail server by changing settings, not code.
- It is free and needs no extra service account beyond an email login.

## Settings

In `.env` (see `.env.example`):

| Variable | Meaning |
| --- | --- |
| `EMAIL_HOST` | SMTP server, for example `smtp.gmail.com` |
| `EMAIL_USER` | The account that sends mail |
| `EMAIL_PASS` | Its password. For Gmail, use an **app password**, not the normal password. |
| `EMAIL_FROM` | The address shown as the sender |

Without these, the site still runs for guests, but sign-in codes cannot be sent.
