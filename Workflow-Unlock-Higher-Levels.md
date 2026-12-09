**Who:** Signed-in user.
**Goal:** Play levels beyond the first three.

## Steps

1. As a guest, open any activity and pick level 4 or higher. A lock notice explains that sign-in is needed.
2. Choose the sign-in link and follow [Sign in with an email code](Workflow-Sign-In-with-an-Email-Code).
3. Back in the activity, every level is open.

## Pages involved

| Page | Route |
| --- | --- |
| Any activity's level picker | Any page under `/activities/...` |
| Sign-in page | `/auth` |

The free-level count is one setting (`FREE_LEVEL_COUNT` in `app/composables/useLevelAccess.ts`), so the partner can change how many levels are free.
