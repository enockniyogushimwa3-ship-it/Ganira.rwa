# Ganira — frontend (HTML · CSS · JavaScript)

A complete social-media frontend: feed, stories, posts (carousel, filters, scheduling), reels, explore & search, profiles, highlights,
direct messages (text, photos, voice notes, shared posts, reactions, unsend), voice/video calls, notifications, settings, and Premium (checkout, analytics, accent colours).

**Themes:** Light, Dark and System (follows the OS), set with no flash on load. Premium users can also pick an accent colour.

## Run
No build step. Open `index.html` directly, or serve the folder (`python3 -m http.server`) and visit http://localhost:8000.


## Structure
`css/` tokens, base, components, layout, pages · `js/core` utils, icons, theme, media, ui, router · `js/api` core, firebase, firebase2, firebase3 (chat), rtc (calls) ·
`js/components` post cards, stories, create flow, calls · `js/pages` one file per page · `js/app.js` shell + boot · `assets/` brand + sample media · `docs/API-CONTRACT.md`.

## Connecting the backend
The UI only calls `G.api.*`. Re-implement those functions against your server using the same return shapes and error codes — see `docs/API-CONTRACT.md`.
To reset the stored data, clear this site's storage in your browser.

## Honest limits of this preview

## Calls
