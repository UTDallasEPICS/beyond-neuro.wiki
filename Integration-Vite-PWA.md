**What it is:** [Vite PWA for Nuxt](https://vite-pwa-org.netlify.app/frameworks/nuxt) (`@vite-pwa/nuxt`) turns the website into a Progressive Web App: something people can install from the browser like a normal app. It is an open-source module, not a paid service.

## What we use

- **Web app manifest:** the name, colors, and icons used when the app is installed (icons in `public/pwa/`).
- **Install prompt:** the browser offers to install BeyondNeuro.
- **Service worker (Workbox):** caches scripts, styles, and images so the app opens quickly. Pages always come from the network, so people get the latest version.
- **Offline page:** with no connection, `public/offline.html` is shown instead of a browser error.
- **Calm updates:** a new version waits until the app is closed, so it never reloads in the middle of an activity.

## How it fits together

It is set up in the `pwa` section of `nuxt.config.ts`. Icons are generated with `pnpm pwa:icons` (config in `pwa-assets.config.ts`). It is switched off during tests because the test runner cannot load it.

## Why we chose it

Many of our users are most comfortable tapping an icon on a tablet. Installing removes the browser bars and the address typing, with no app-store accounts or reviews.
