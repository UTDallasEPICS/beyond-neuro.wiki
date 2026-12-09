**Who:** Guest becoming a signed-in user.
**Goal:** Sign in (or create an account) without a password.

## Steps

1. Choose **Sign in** at the top of the landing page or the activities hub, or the link on a locked level.
2. Enter an email address and choose **Send code**.
3. A six-digit code arrives by email. Enter or paste it and choose **Continue**.
4. First time only: enter a name or nickname. It is shown at the top of the app.
5. The app returns to the activities hub, now signed in.

If the code is wrong or expired, choose **Change email or request a new code**. A new account is created automatically the first time an email signs in.

## Pages involved

| Page | Route |
| --- | --- |
| Landing page or activities hub (Sign in link) | `/`, `/activities` |
| Sign-in page (email, code, and name steps) | `/auth` |
| Activities hub (where the user lands after) | `/activities` |

## Services used

- [Better Auth](Integration-Better-Auth) creates the code, checks it, and starts the session.
- [Email (Nodemailer + SMTP)](Integration-Email-SMTP) sends the code.
