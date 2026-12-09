Outside services and tools BeyondNeuro depends on. Each one has its own page.

| Integration | What it does here |
| --- | --- |
| [Better Auth](Integration-Better-Auth) | Passwordless sign-in with a six-digit email code, and sessions. |
| [Email (Nodemailer + SMTP)](Integration-Email-SMTP) | Sends the sign-in code email. |
| [AWS hosting](Integration-AWS-Hosting) | AWS by NPTS. Runs the staging and production sites, and runs database migrations. |
| [GitHub Actions](Integration-GitHub-Actions) | Checks every pull request and deploys the `stage` and `prod` branches. |
| [Installable app (Vite PWA)](Integration-Vite-PWA) | Lets people install the site like an app, and shows an offline page. |

The app itself is one Nuxt 4 project (Vue frontend and server together). It uses Nuxt UI and Tailwind for components and styling, and SQLite with Drizzle ORM for the database. Those are libraries inside the codebase rather than outside services, so they are listed in the README's tech stack instead of here.
