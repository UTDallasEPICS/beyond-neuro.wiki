BeyondNeuro has two roles in the software. There is no admin role and no separate caregiver or clinician account. A caregiver or clinician uses the app as a guest or signed-in user, usually sitting beside the person doing the activity.

| Role | Who it is | What they can do |
| --- | --- | --- |
| **Guest** | Anyone who opens the website without signing in. | Browse all nine modules and every activity. Play the **first three levels** of each activity. Use the journal, life-story, photo-memory, and planning tools (answers are saved in that browser only). Print their work. Install the app on their device. |
| **Signed-in user** | Someone who entered their email and a six-digit code. | Everything a guest can do, plus **every level** of every activity. Their name is shown at the top of the landing page and the activities hub, next to **Sign out**. |

## How the difference is enforced

- **Levels:** the app treats the first three levels of each game as free. Locked levels show a short notice with a link to sign in. This rule lives in `app/composables/useLevelAccess.ts` (`FREE_LEVEL_COUNT = 3`).
- **Server data:** every `/api/...` route except sign-in and the health check requires a session. A guest calling a protected route gets a 401. This is the gateway in `server/middleware/auth.ts`.
- **Personal answers:** journal entries, life stories, and plans are stored in the browser (local storage), not on the server, so signing in does not move them between devices.

## Planned

- An account dashboard (`/auth-tracker`) with a profile picture upload exists in the code but is turned off (the page always returns "not found"). A future team can enable it.
- A caregiver view to follow a person's progress is a planned feature, not built yet. See [Caregiver-guided session](Workflow-Caregiver-Guided-Session).
