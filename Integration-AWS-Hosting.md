**What it is:** Amazon Web Services, provided by NPTS. The staging and production sites run on NPTS's AWS setup, not on the partner's servers.

## What we use

| AWS service | What it does for BeyondNeuro |
| --- | --- |
| **ECR** (container registry) | Stores the built Docker image of the app. |
| **ECS** (container service) | Runs that image as the live website, one service for `stage` and one for `prod`. |
| **S3** (file storage) | Holds a zip of the database migration files for each deploy. |
| **Lambda** (one-off functions) | Applies the Drizzle database migrations before the new version goes live. It can also seed data. |
| **IAM role via OIDC** | Lets GitHub Actions deploy without storing AWS passwords in GitHub. |

All of this is in region `us-east-2`.

## How it fits together

1. Code is pushed to the `stage` or `prod` branch.
2. [GitHub Actions](Integration-GitHub-Actions) builds the Docker image from the `Dockerfile`.
3. Migration files (`drizzle/`, `server/db/`) are zipped to S3, and the Lambda applies them. If migrations fail, the deploy stops and the old site keeps running.
4. The image is pushed to ECR and ECS restarts the service with it.

## Why we chose it

AWS hosting is provided by NPTS.

## Settings

These are stored in GitHub, not in the code: the secrets `ACTIONS_ROLE_ARN` and `CLUSTER_NAME`, and the variables `REPOSITORY` and `SEED_MIGRATION`.
