**What it is:** GitHub's built-in automation. Workflow files live in `.github/workflows/`.

## What we use

| Workflow | When it runs | What it does |
| --- | --- | --- |
| `test.yml` (CI) | Every pull request, and pushes to `dev`, `stage`, and `prod` | Installs packages, then runs `pnpm lint`, `pnpm typecheck`, and `pnpm test`. |
| `stage.yml` | Push to the `stage` branch | Deploys the staging site using `deploy.yml`. |
| `prod.yml` | Push to the `prod` branch | Deploys the production site using `deploy.yml`. |
| `deploy.yml` | Called by the two above | Build, migrate the database, then push and deploy on [AWS](Integration-AWS-Hosting). |

## Why we chose it

- Eight people worked on the code in parallel. CI catches broken code before it is merged.
- Deploys are automatic and repeatable: merge into `stage` or `prod` and the site updates.
- It is free for this repository and needs no extra service.

## Day-to-day use

Open a pull request and wait for the CI check to pass before merging. To update staging, merge into `stage`.
