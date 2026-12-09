**Who:** Guest or signed-in user.
**Goal:** Put BeyondNeuro on a phone, tablet, or computer home screen like a normal app.

## Steps

1. Open the website in a supported browser (Chrome, Edge, or Safari on iPhone and iPad).
2. Use the browser's install option, such as **Install app**, or on iPhone **Share → Add to Home Screen**.
3. Open BeyondNeuro from the home screen. It opens full-screen without browser bars.
4. When a new version is ready, it is applied after the app is closed, never in the middle of an activity.

Activities still need an internet connection. With no connection, the app shows a friendly offline page instead of an error.

## Pages involved

| Page | Route |
| --- | --- |
| Any page (install is offered by the browser) | `/` and all others |
| Offline page | `/offline.html` |

## Services used

- [Installable app (Vite PWA)](Integration-Vite-PWA)
