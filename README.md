# BriefReady — Frontend Prototype

A presentation-ready, single-app prototype for **BriefReady**, Team Yugantar's project-clarity platform. It uses plain **HTML, CSS and vanilla JavaScript**. There is no backend, database, API, framework, build step or external service.

## Run it

1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge or Firefox.
3. No installation, internet connection, server or API key is required.

## Sign-in and demo entry

- The app opens on the public landing page before sign-in.
- The sign-in page has **one shared demo entry**. It starts in the recruiter workspace.
- Use the workspace switcher in the top bar to move between recruiter and freelancer experiences. Both roles share the same local demo dataset.
- Create-account and sign-in forms are simulated frontend flows. They do not authenticate real users.

## Seeded marketplace

The initial demo dataset includes:

- **15 recruiter profiles**.
- **15 freelancer profiles**.
- **15 posted sample projects**, one from each seeded recruiter.
- Portfolio project evidence for every seeded freelancer. Evidence types include academic and personal work; the prototype also supports internship, client and open-source projects.

The seeded sample accounts and projects are fictional presentation data. You can add more project briefs and portfolio entries while exploring the app.

## 75% project-detail requirement

A recruiter cannot publish a new project until at least **6 of 8 project-detail fields** are completed (75%). The fields are:

1. Project goal
2. Core deliverables
3. Required skills / tools
4. Deadline
5. Budget range
6. Content and assets
7. Hosting / deployment
8. Acceptance criteria

The completion panel updates as fields are filled. The publish action stays disabled until the threshold is met. Details added in this panel are kept separate from quoted source evidence, so manual inputs are not misrepresented as client quotations.

The 15 seeded projects are pre-published sample content and are not blocked by the creation gate.

## Skill market and matching

Open **Skill market** from either workspace to compare recruiter demand with freelancer supply.

- **Demand %** = number of posted projects requiring a skill ÷ total posted projects.
- **Supply %** = number of freelancer profiles with that skill evidenced by a past project ÷ total freelancer profiles.
- Each profile is counted once per skill, even if several portfolio projects use that skill.

The seeded example is set up so **Python appears in 9 of 15 projects (60% demand)** and is backed by portfolio projects from **10 of 15 freelancers (66% supply, rounded down to a whole percentage)**.

Freelancers can open **Skill match** to compare their portfolio-backed skills with the required skills on each project. The match score is the percentage of a project's required skills found in that freelancer's evidence-backed skill set. It is a fit indicator, not a guarantee of selection.

## Add past project evidence

In the freelancer workspace, open **My profile → Add a past project**. Skills entered there become part of the freelancer's verified skill set. Projects do **not** need to have been created or posted in BriefReady. Academic assignments, personal builds, internship tasks, client projects and open-source contributions are supported. A project URL is optional.

A skill typed into a profile without a linked past project is not counted in the market supply or skill-match score.

## Suggested walkthrough

1. Enter the one shared demo as a recruiter.
2. Open **Skill market** and show the 15 recruiters, 15 projects and 15 freelancer profiles.
3. Point out the Python example: 60% project demand vs 66% portfolio-backed supply.
4. Open **Create brief**, analyse a request and complete at least six of the eight details to unlock publishing.
5. Publish the brief and switch to the freelancer workspace.
6. Open **Skill match** to compare the current profile's proven skills with project requirements.
7. Open **My profile** and add an academic or personal project to demonstrate how new skill evidence changes market supply and project matching.
8. Switch back to recruiter mode and review incoming proposals.

## What is simulated

- Sign-in and account creation are local presentation flows only.
- Brief analysis uses a deterministic JavaScript pattern analyser; it is not an AI model.
- Market percentages and matching scores are calculated from the seeded and locally added demo data in the browser.
- Briefs, proposals, comments, saved items, profiles and portfolio projects are stored in `localStorage` for the current browser.
- **Reset demo data** restores the 15 recruiters, 15 freelancers and 15 sample projects.

## Files

- `index.html` — app entry point.
- `styles.css` — responsive visual system and the existing design theme.
- `app.js` — app UI, sample marketplace, detail-completeness gate, market analytics, skill matching and local interactions.
- `rings.js` — existing animated ambient rings background and cursor effects.

## Team Yugantar

Krishna Tiwari · Anushka Waghole · Aryan Upadhyay · Manishkumar Upadhyay

## Team profiles
The landing page team cards now reveal a short profile on hover (desktop) or tap/click (mobile and keyboard). Each profile includes the member's GitHub and LinkedIn links. All four are presented as second-year B.Tech AIML students at TCET. Aryan's profile uses details from the supplied resume; other bios are limited to the project responsibilities already shown in the prototype.
