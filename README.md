# Nexa — Arctic Messaging Prototype

This folder contains the current standalone Nexa web prototype. The main application is `index.html` and runs directly in a modern browser without Node.js, npm, a build step, or a backend service.

## Open Nexa locally

1. Extract the complete `Nexa` folder.
2. Double-click `index.html` to open it in Chrome, Edge, or another modern browser.
3. To edit the project, open the `Nexa` folder in VS Code and edit `index.html`.

## Publish with GitHub Pages

For a repository named `Nexa`, upload the **contents of this folder** to the repository root. Make sure `index.html` is at the repository root, not buried inside another nested `Nexa` folder. Then enable GitHub Pages for the default branch and root (`/(root)`).

After a code commit is deployed, refresh the Pages URL to see the new version. Deployment can take a short time after each commit; a browser refresh alone does not publish local edits.

## What's included

- `index.html` — complete standalone app UI, styles, sample data, and browser-side interactions.
- `docs/NEXA_PRODUCT_SPEC.md` — product requirements and implementation constraints.
- `docs/IMPLEMENTATION_STATUS.md` — what currently works and what remains a prototype or future task.
- `design-reference/` — approved laptop and mobile design-reference images.
- `backend/` — a draft database migration for future backend work. It is **not connected** to the standalone `index.html` prototype and should not be run as part of publishing the static site.

## Current prototype features

- Nexa Arctic dark theme and responsive desktop/mobile layouts.
- Conversation inbox, search, filters, unread indicators, and sample conversations.
- New-conversation picker and People directory.
- Browser-side message composition, including Enter to send and Shift+Enter for a new line.
- Searchable emoji picker with six tabs: Recent, All, Smileys, People, Food, and Hearts.
- Recent emojis appear first in Recent and at the top of All; category selection stays open while browsing.
- Settings and profile status controls with browser-local UI state.

## Important limitations

This is still a frontend prototype. It does not provide real accounts, network messaging, server-backed delivery/read receipts, live presence, cross-device sync, real calls, real file uploads, or end-to-end encryption. Sample conversations and online indicators are local demonstration data. Browser-local state is not a substitute for a backend.

Temporary Chat / Vanish Mode remains deliberately deferred to the final feature milestone, as specified in the product requirements.
