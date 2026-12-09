**What it is:** [Better Auth](https://www.better-auth.com/) is an open-source authentication library. It runs inside our own server, so there is no outside account to pay for or manage.

## What we use

- **Email OTP plugin:** a person signs in by typing a six-digit code sent to their email. No passwords.
- **Sessions:** after the code is accepted, Better Auth sets a session cookie and stores the session in our database.
- **Drizzle adapter:** Better Auth saves users, sessions, and codes in our SQLite database through Drizzle. Its tables are `user`, `session`, `account`, and `verification` in `server/db/schema.ts`.

## How it fits together

- `server/utils/auth.ts` sets up Better Auth and the email-code plugin.
- `server/api/auth/[...all].ts` passes every `/api/auth/...` request to Better Auth.
- `server/middleware/auth.ts` blocks every other `/api/...` route unless there is a session.
- `app/utils/auth-client.ts` is the browser side, used by the sign-in page and the account area.

## Why we chose it

- Older adults and people with aphasia struggle with passwords. An emailed code is easier and nothing has to be remembered.
- Sign-in is optional, and only unlocks higher levels, so the free experience never asks for an account.
- It is free, self-hosted, and works directly with our Drizzle and SQLite setup.

## Settings

`BETTER_AUTH_SECRET` (any long random string) and `BETTER_AUTH_URL` (the site address, such as `http://localhost:3000`) in `.env`. See `.env.example`.
