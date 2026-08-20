# Rock On Ruby Emailbuilder

Static GitHub Pages prototype for a Rock On Ruby email creative director tool.

The current app helps turn a product/email brief into a recommended campaign type, a design-world recommendation, a simple section blueprint, and copy/paste prompts for ChatGPT. It does not currently generate images, create email previews inside the app, analyse uploaded previews, or connect directly to the OpenAI API.

## Current Prototype

Repository: `GrahamROR/Emailbuilder`

Current deployment model: static GitHub Pages.

Current app shape:

- `index.html` contains all HTML, CSS, and JavaScript.
- The app runs fully in the browser.
- No package manager, build step, backend, database, auth, or server-side API exists yet.
- GitHub Pages deployment is handled by `.github/workflows/deploy-pages.yml`.
- The prototype can be tested locally with a static file server.

Local run:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## What The Prototype Does

The current workflow has four visible stages:

1. Brief
2. Diagnosis
3. World
4. Blueprint

The brief captures:

- product or collection
- email campaign type
- interesting product detail/story
- objective
- email length
- offer or urgency
- product link
- available asset types
- optional creative idea
- creative appetite
- optional Sunlo CSV upload

The browser then:

- applies one of 17 campaign structures, such as One Feature, Us vs Them, Back In Stock, Product Guides, or Let's Talk Numbers
- diagnoses the email format, section count, image/copy balance, and CTA approach
- scores design worlds with a keyword heuristic influenced by the selected campaign type
- lets the user choose a design world
- creates a basic email blueprint
- exports a master prompt and hero image prompt for manual use in ChatGPT

The current "Copy + open ChatGPT" action only copies the prompt and opens `https://chatgpt.com/`. It is not an API integration.

## Campaign Type Layer

The prototype now separates campaign structure from design world:

- Email type = the selling logic and section structure.
- Design world = the visual wrapper and creative treatment.

The 17 email types are:

1. One Feature
2. Us vs Them
3. Reviews & Testimonials
4. What's Inside?
5. Back In Stock
6. How It's Made
7. Sneak Peeks
8. One Benefit
9. Recipes
10. Bestsellers & Trending
11. FAQs & Q&As
12. Product Guides
13. Before & After
14. Myth vs Fact
15. Sourcing
16. Product Comparison
17. Let's Talk Numbers

Each type currently has hard-coded guidance in `index.html`:

- purpose
- best use case
- recommended section structure
- visual direction
- keywords used to influence world ranking

The master prompt now tells ChatGPT to use the selected email type as the structure and sales logic, while using the selected Sunlo/ROR world as the visual wrapper.

## Product Direction

The intended direction is a proper AI email design app, not just a prompt builder.

Desired future workflow:

1. Upload product, lifestyle, founder, reference, review, and brand assets in the initial brief.
2. Generate the email strategy, wireframe, copy, image prompts, and preview inside the app.
3. Produce exportable campaign assets for real ecommerce use.
4. Add a fifth analyser step that accepts the generated preview image and gives strict, rubric-led feedback.
5. Return practical notes that can be used to regenerate or tweak the email.

Important framing: the analyser should not claim to be completely unbiased. It should be independent from the generation step as far as practical, use a fixed Rock On Ruby ecommerce rubric, and be deliberately sceptical about whether the design would work in a real inbox.

## Rock On Ruby Email Rules

Future development should preserve the project rules used for Rock On Ruby email concepts:

- design for a real ecommerce email, not a poster
- mobile-first around a 600px email canvas
- clear on 320-390px mobile screens
- product imagery leads whenever available
- product must be unmistakable, sharp, and commercially desirable
- keep customer-facing copy concise
- use one strong hook, simple support copy, and clear conversion-led CTAs
- use playful/editorial direction without overcrowding the email
- avoid excessive stickers, doodles, clutter, fake product photos, fake logos, and generic AI gloss
- simplify after the hero into clean ecommerce sections

The creative world should organise the idea, not overwhelm the sale.

## Sunlo World Library Issue

The prototype currently has two Sunlo-related data files:

- `data/sunlo-ideas.json` - 112 ideas and currently loaded by the app.
- `data/sunlo-worlds.json` - 4 ideas and appears to be an older starter slice.

The app does not currently fetch `data/sunlo-worlds.json`. It fetches `data/sunlo-ideas.json` and combines those rows with four hard-coded ROR fallback worlds in `index.html`.

There is also an optional CSV upload. Uploaded CSV rows are saved to browser `localStorage` under `sunloIdeas`. If that saved value exists, it overrides the repo data on the next visit. This means a stale or bad browser library can hide the current repository library until local storage is cleared.

This needs cleanup before deeper development:

- decide the single source of truth for world data
- remove, rename, or document the unused `data/sunlo-worlds.json`
- add a "reset library" control if browser-saved CSV remains supported
- validate imported rows against a schema
- make the library status show which exact source is active
- review each world for ecommerce usefulness, brand fit, and legal/trademark risk

Several worlds reference familiar platforms or formats. Prompts must avoid copying protected logos, exact UI, brand names, or trade dress. The current prompts often say not to invent logos or brand names, but the future app should enforce this consistently.

## Current File Structure

```text
.
|-- .github/
|   `-- workflows/
|       `-- deploy-pages.yml
|-- data/
|   |-- sunlo-ideas.json
|   `-- sunlo-worlds.json
|-- index.html
`-- README.md
```

## Current Architecture

```text
Browser
  |
  |-- index.html
  |     |-- inline CSS
  |     |-- inline JavaScript
  |     |-- hard-coded ROR fallback worlds
  |
  |-- fetches data/sunlo-ideas.json
  |
  `-- optional localStorage override from uploaded CSV
```

There is no secure place in this architecture for an OpenAI API key. Do not add API keys to `index.html`, public JavaScript, or GitHub Pages secrets that are exposed to the client.

## Desired Future Architecture

The likely next production direction is a Vercel-hosted app with secure server-side API routes.

Suggested architecture:

```text
Frontend app
  |
  |-- brief form
  |-- asset upload UI
  |-- world selection
  |-- preview review
  |-- export/analyser UI
  |
Server-side API routes
  |
  |-- validate brief and uploaded assets
  |-- call OpenAI for strategy/copy/wireframe
  |-- call image generation for hero/preview assets
  |-- call a vision-capable model for analyser feedback
  |-- return structured JSON for the frontend
  |
Storage
  |
  |-- temporary uploaded assets
  |-- generated previews
  |-- optional saved projects
```

OpenAI calls must stay server-side. The frontend should send briefs and uploaded asset references to internal API routes. Those routes should own prompt construction, model calls, cost controls, error handling, and response validation.

## Suggested API Routes

These are planning notes, not implemented routes.

```text
POST /api/brief/diagnose
```

Returns recommended email format, section count, primary angle, CTA strategy, and required truths/assets.

```text
POST /api/worlds/recommend
```

Returns ranked world recommendations using the world library plus brief context.

```text
POST /api/email/generate
```

Returns structured email plan, wireframe, copy, image prompts, and export notes.

```text
POST /api/preview/generate
```

Generates a visual preview or hero image from approved prompt and uploaded product/brand assets.

```text
POST /api/analyse
```

Accepts a preview image and brief context, then returns a strict audit scorecard and regeneration notes.

## Analyser Requirements

The analyser should review the final preview as if it is about to be sent through Klaviyo.

Suggested scorecard:

- product visibility above the fold
- mobile readability
- headline clarity
- CTA clarity
- ecommerce hierarchy
- brand fit
- use of real product imagery
- visual breathing room
- theme restraint
- conversion strength
- buildability as an email
- risk of looking generic, cluttered, or AI-generated

Suggested output:

- verdict: send / tweak / rebuild
- overall score out of 10
- section-by-section notes
- top three issues
- what to keep
- exact notes to feed back into the generator
- any asset problems
- any mobile-specific concerns

The analyser should be strict. A pretty image is not enough; it must look like a clickable ecommerce email.

## Known Issues

- The whole app is inside one `index.html`, which makes future work harder.
- There is no automated test coverage.
- Campaign types are currently hard-coded in `index.html`; they should move into a data file or typed config when the app is split up.
- There is no schema validation for the Sunlo data.
- `data/sunlo-worlds.json` is present but unused.
- Browser-saved CSV data can override the repo library without an obvious reset path.
- World matching is a simple keyword score, not an AI recommendation.
- The app can recommend visually fun worlds that may be too gimmicky for conversion without stronger filtering.
- No actual image upload exists except for CSV library upload.
- No OpenAI integration exists.
- No image preview generation exists.
- No analyser exists.
- The export still depends on manually copying prompts into ChatGPT.
- The app does not create Klaviyo-ready HTML or modular email sections.
- Social/platform-inspired worlds need stricter wording to avoid copying protected UI or brand assets.

## Phased Development Plan

### Phase 0 - Orientation

- Keep this README current.
- Confirm the intended product workflow before coding the Vercel version.
- Decide whether the static prototype should remain live as a demo while the app is rebuilt elsewhere.

### Phase 1 - Stabilise The Static Prototype

- Split `index.html` into separate CSS and JavaScript files.
- Move the 17 campaign types into a documented data file or typed config.
- Make `data/sunlo-ideas.json` the documented source of truth, or rename it to `data/worlds.json`.
- Remove or archive `data/sunlo-worlds.json` if it is no longer needed.
- Add a reset control for local browser library data.
- Add lightweight schema validation for world rows.
- Improve mobile layout and copy overflow handling.
- Add a basic manual QA checklist.

### Phase 2 - Define Data Contracts

- Define a typed brief schema.
- Define a world schema.
- Define an email blueprint schema.
- Define an analyser scorecard schema.
- Decide which outputs are user-facing copy, internal prompt context, image prompt context, and export metadata.

### Phase 3 - Vercel App Scaffold

- Create a Vercel-friendly app, likely Next.js unless another framework is chosen.
- Move generation logic behind server-side routes.
- Add environment variable handling for `OPENAI_API_KEY`.
- Add safe upload handling for product and reference images.
- Add server-side validation and clear error states.
- Keep the frontend mobile-first and email-canvas-aware.

### Phase 4 - OpenAI Generation

- Implement brief diagnosis.
- Implement world recommendation using the library plus the user's brief.
- Implement structured email blueprint generation.
- Implement concise email copy generation.
- Implement hero/preview image prompt generation.
- Add response validation so the UI is not dependent on fragile free text.

### Phase 5 - Preview Generation

- Generate the visual preview inside the app.
- Use real uploaded product imagery as the lead where possible.
- Keep AI imagery as a supporting environment unless explicitly requested.
- Store generated assets temporarily.
- Add regeneration controls that preserve the brief and selected world.

### Phase 6 - Analyser

- Add the fifth workflow stage: Analyse.
- Let the user upload or reuse the generated preview.
- Run the strict Rock On Ruby email scorecard.
- Return practical fix notes and a regeneration prompt.
- Track whether the analyser agrees the email is ready to send.

### Phase 7 - Production Hardening

- Add auth if projects need to be saved.
- Add usage limits and cost controls.
- Add logging for failed model calls without storing sensitive assets unnecessarily.
- Add project history if useful.
- Add export formats for Klaviyo build handoff.
- Add tests around data parsing, prompt contracts, API responses, and analyser scoring.

## Immediate Next Tasks For Codex

1. Confirm whether `data/sunlo-ideas.json` should be renamed to the permanent world library file.
2. Remove or document `data/sunlo-worlds.json`.
3. Move campaign type data out of `index.html`.
4. Split the current static app into maintainable files without changing behavior.
5. Add a visible reset button for uploaded CSV/localStorage world libraries.
6. Add schema checks for world and campaign-type data.
7. Draft the analyser rubric as a JSON contract.
8. Decide the Vercel app stack and create a separate branch for the rebuild.

## Development Notes

- Keep the static prototype deployable until the replacement is ready.
- Do not put API keys in client code.
- Treat uploaded product images as the source of truth for visuals.
- Keep generated copy short and commercially useful.
- Build for mobile email readability first.
- Prefer structured JSON responses over free-form model output for app state.
- Be careful with platform-inspired worlds; use broad visual references, not exact branded UI.
