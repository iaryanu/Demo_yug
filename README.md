# BriefReady — Standalone Frontend Prototype

A polished, single-app prototype for **BriefReady**, Team Yugantar's project-clarity platform. Built with plain **HTML, CSS and vanilla JavaScript**.

## Run it

1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge, Firefox or another modern browser.
3. No installation, build command, server, database, API key or internet connection is required.

## Demo entry points

The app opens on a pre-sign-in landing page. Choose **Explore as recruiter** or **Explore as freelancer** to enter the sample workspace. You can also open **Sign in** or **Create account** and use the local-only form.

Inside the app, use the workspace switcher in the top bar to move between Recruiter and Freelancer. Both workspaces use the same browser-side demo data.

## Suggested team walkthrough

1. Enter as **Recruiter** and open **Create brief**.
2. Paste a request or load the built-in sample, then run **Analyse request**.
3. Review the original text and the **Confirmed / Unclear / Missing** evidence, edit the brief and checklist, then publish.
4. Switch to **Freelancer** from the top bar and open **Discover**.
5. Open the new brief, review its evidence, tailor the questions and proposal, then submit.
6. Switch back to **Recruiter**, open **Proposals**, and accept or decline the response.

## What is simulated

- Sign-in and account creation are front-end demo flows only. They do not create real accounts or authenticate anyone.
- Analysis uses a small, deterministic JavaScript rules engine. It is not an AI model and does not call Gemini or any other service.
- Briefs, comments, saved items, profiles and proposals are stored in the browser's `localStorage` so the team can click through the prototype and refresh without losing demo progress.
- The **Reset demo data** action restores the original sample content.

## Files

- `index.html` — app entry point and local asset references.
- `rings.js` — the cursor-following rings background.
- `styles.css` — complete responsive visual system and layouts.
- `app.js` — UI rendering, offline analysis, sample data and interactions.

## Scope

This package intentionally contains **no React, Vite, Tailwind, external fonts, external scripts, database, API, Supabase, Gemini, server or build step**. It is a presentation prototype, not a production authentication or data-storage system.

## Team Yugantar

Krishna Tiwari · Anushka Waghole · Aryan Upadhyay · Manishkumar Upadhyay

## Visual theme

The prototype uses the Burgundy and Buttercream palette: deep wine #541B32, burgundy #812F48, dusty rose #B66C70, tan gold #D4B288, buttercream #E8C99B and #EEE0CB, and cream #FBF6E8. The signature gradient is `linear-gradient(120deg, #541B32, #812F48, #B66C70, #E8C99B)`. It is used on the profile cover, progress bars and headline accents, with related gradients on the background, buttons, cards, navigation and the welcome banner. Status colours keep their meaning: sage for confirmed, gold for unclear and coral for missing. The palette variables and gradient layer are at the end of `styles.css`.

The background is an interactive field of rings, drawn in `rings.js`.

Cursor rings (on a thin transparent layer above the page, so they never block clicks):

- Six detailed rings follow the cursor with a springy lag: a core ring, a jelly ring that wobbles when you move fast, a rotating dial with tick marks, spinning HUD arcs, a dotted ring and a wide wobbly halo.
- Satellites orbit the rings, some with comet tails, and speed up when you move.
- A sparkle trail follows the cursor, and the rings sprinkle sparkles when the cursor rests.
- Click or tap: three ripples and a burst of sparkles.
- Press and hold: the rings tighten, shake and pull in sparkles while they charge, up to about 1.4 seconds. Release for a shockwave with a glow flash. The longer the hold, the bigger the boom.

Background rings (behind the page):

- Ring clusters drift, breathe and lean toward the cursor. Little moons orbit them, and some clusters are drawn as dials.
- Ripples have a thin echo ring, and an occasional shooting star crosses the sky.

It uses Pointer Events, so it works with mouse, trackpad, pen and touch on Windows, macOS, Linux and mobile browsers, with a mouse and touch fallback for older browsers. Motion is time-based, so it looks the same on 60, 120 and 144 Hz screens, and it pauses when the tab is hidden. On slower PCs it switches off the fanciest effects (wobble, moons, comets, idle sparkles) if frames get slow, and brings them back when things recover. Reduced-motion mode keeps calm rings and turns off ripples, particles and comets.

To tune it, open `rings.js`: the palette is at the top (`ROSE`, `WINE`, `GOLD`, `CREAM`, `PLUM`), `buildFollowers` sets the cursor rings and satellites, `buildGroups` sets the background clusters, and `MAX_PARTICLES` caps the sparkle count.
