# Dot8Pixels — Flat Editorial Design

A personal, human-scale identity for Napat Sri-ampun. The design should feel curious and practical: more independent-maker notebook than corporate product landing page. Use flat color, strong typography, crisp rules, and a few purposeful motions. Avoid decoration that competes with the work.

## Principles

- **Flat, not card-stacked:** no gradients, drop shadows, glass effects, or floating panels. Color blocks and hairline borders establish hierarchy.
- **Warm and direct:** pair a soft paper-like canvas with deep green-black text and one confident blue accent. Coral and yellow are small supporting notes.
- **Editorial rhythm:** use generous space, short copy, large expressive headings, and clear left alignment.
- **Person before résumé:** show curiosity across finance, music, data, systems, and AI without presenting every learning repo as a professional achievement.
- **Motion with meaning:** use subtle entrance, reveal, and hover motion to guide attention. Keep content readable without animation and honor reduced-motion preferences.

## Color tokens

| Token | Value | Use |
|---|---|---|
| Canvas | `#f4f3ec` | Main page background |
| Paper | `#fffef9` | Light surfaces and contrast |
| Ink | `#17231e` | Primary text and dark section |
| Muted | `#59665f` | Supporting text |
| Line | `#cbd1c7` | Dividers and outlines |
| Blue | `#315ce6` | Links, actions, emphasis |
| Blue soft | `#dce4ff` | Project block |
| Yellow | `#f1df63` | Small playful emphasis |
| Coral | `#f2a58b` | Secondary emphasis |
| Green | `#c9e5c4` | Project block |

Use solid fills only. Do not introduce shadows, gradients, or additional saturated accents.

## Typography

- **Body:** system sans-serif stack for speed and legibility.
- **Display:** Georgia-compatible serif for selected italic phrases; use sparingly to add warmth.
- **Scale:** oversized responsive hero title, compact uppercase eyebrow labels, comfortable body text, and short project descriptions.
- **Voice:** plain, thoughtful, first-person language. Explain what a project does before naming its stack.

## Shape and layout

- Max content width: `1120px`; responsive side gutters.
- Prefer square corners and simple rectangles. No pill-shaped cards or controls.
- Keep project blocks in a clean two-column desktop grid and one-column mobile layout.
- Use hairline borders for navigation and section breaks; use color blocks for emphasis.
- Avoid decorative charts, repository counts, activity widgets, and timeline-style repository history in the profile.

## Motion

- Hero content enters with a short upward fade and stagger.
- The small process illustration gets one restrained entrance; its arrow has a slow, subtle nudge.
- Project sections reveal once as they enter the viewport; hover states use small movement and color changes, never a large bounce.
- Keep transitions around 180–650ms and use easing that settles quickly.
- The page must remain fully visible and usable if JavaScript or `IntersectionObserver` is unavailable.
- Under `prefers-reduced-motion: reduce`, remove nonessential animation and reveal all content immediately.

## Profile README

GitHub sanitizes page styles and scripts, so the profile README uses plain Markdown, one small externally hosted typewriter SVG, and direct project/contact links. Do not imitate the website with unsupported HTML/CSS or rely on multiple third-party stats widgets. Keep the introduction brief, show a small set of representative projects, and leave repository history and stale counts out.

## Content priorities and privacy

- Treat recent project activity as the strongest signal of current interests; weigh older learning repositories as background, not the headline.
- Use private repositories only as context for broad interests and working values. Never name, link, quote, or reveal details from a private repository in public copy unless Napat explicitly asks.
- Lead with the current themes of investment research and music-making/practice tools. Keep the public project list separate and order it from newest to older.
- Describe the through-line as building useful software with traceable evidence, reproducible results, and clear uncertainty.

## Do

- Lead with the real person and the recurring motivation behind the work.
- Feature FretNote, Vocaline, Second Brain, and the financial heartbeat monitor as representative public projects, in recency order.
- Describe projects in plain language and keep each description to one or two sentences.
- Make external links, keyboard focus, mobile layouts, and reduced-motion behavior clear and usable.

## Don’t

- Don’t frame every experiment or course repository as shipped professional work.
- Don’t claim unreleased platform support or experience not supported by the project itself.
- Don’t add profile-view counts, stale repository totals, trophies, or activity timelines.
- Don’t use gradients, shadows, glass, excessive badges, or animation that delays reading.
