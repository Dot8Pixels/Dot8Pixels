# Dot8Pixels — After-hours Atelier

A personal portfolio that sits between a field notebook and a small creative studio. The identity connects the user's current interests—evidence-led investment research and music-making/practice tools—through a shared idea: follow a signal, understand it, make something useful from it.

## Art direction

- **Tone:** cinematic, curious, exacting, and quietly playful; not a SaaS landing page or a résumé template.
- **Composition:** editorial asymmetry, oversized expressive type, thin instrument-like rules, and a custom signal visualization in the hero.
- **Color:** ink-dark observatory surfaces, warm paper, chartreuse signal light, and copper as a secondary accent. Avoid purple/blue gradients.
- **Depth:** subtle grain, layered dark surfaces, fine graph grids, and local glows only where the data visualization needs focus.
- **Projects:** each project gets a purpose-built mini-illustration (fretboard, waveform, knowledge graph, publication signal), not a generic icon.

## Color tokens

| Token | Value | Use |
|---|---|---|
| Night | `#101510` | Hero, about section, footer |
| Night raised | `#171e18` | Project surfaces |
| Night soft | `#202a22` | Secondary dark surfaces |
| Paper | `#eeecdf` | Main content canvas |
| Paper bright | `#f7f5eb` | High-contrast text |
| Muted | `#9da99c` | Supporting text on dark |
| Muted dark | `#606b5e` | Supporting text on paper |
| Chartreuse | `#c6f36a` | Primary action, signal, active state |
| Copper | `#ee8c69` | Secondary warmth, waveform / marker accents |
| Olive | `#70883d` | Large display emphasis on paper |
| Sky | `#a9c5cf` | Knowledge graph and quiet data traces |

Use gradients only as restrained atmosphere behind an illustration; never use purple gradients or generic mesh backgrounds.

## Typography

- **Display:** Fraunces for expressive, human headlines and italic emphasis.
- **Body:** DM Sans for clear, compact reading.
- **Instrument labels:** DM Mono for microcopy, indices, chart labels, and metadata.
- Load web fonts with `display=swap` and use system fallbacks. Headings should remain legible if the font request fails.

## Layout and interaction

- Desktop content width: `1240px`, with fluid gutters.
- Hero: asymmetric copy + original SVG data/sound study; stack the illustration below the copy on narrow screens.
- Projects: twelve-column asymmetric grid; cards include hand-authored SVG/CSS artwork and clear descriptions. Stack to one column on mobile.
- Navigation stays visible with a restrained translucent surface; scroll progress and active section cues are optional helpers, not decoration.
- Links and buttons use clear focus states. Project cards are semantic links with no hover-only content.

## Motion language

- Orchestrate the initial hero reveal with a short stagger; draw the chart line after the title settles.
- Use slow, low-amplitude ambient motion on the signal, small hover shifts on projects, and one-time scroll reveals for later sections.
- Keep motion in the 180–800ms range for transitions, with a few slower loops for waveform / signal artwork.
- Never use a custom cursor, large parallax, or movement that obscures text.
- Respect `prefers-reduced-motion`: stop ambient loops, disable scroll animation, and keep every section visible. Content must remain usable if JavaScript or `IntersectionObserver` is unavailable.

## Content priorities and privacy

- Recent meaningful activity is the strongest signal of current interests. Put current focus first; order the small public-work selection newest to older. Treat automation-only pushes as maintenance, not a change in personal direction.
- Private repositories can inform broad interests and working values. Do not name, link, quote, or reveal their project details in public copy unless Napat explicitly asks.
- The current public narrative emphasizes investment research, music tools, traceable evidence, reproducible results, and clear uncertainty.
- Keep repository timelines, stale counts, trophies, activity widgets, and long technology inventories out of the profile.

## Quality bar

- The first screen should immediately tell visitors who Napat is, what is absorbing attention now, and where to explore next.
- Describe projects by the job they help someone do; explain the stack second.
- Every animated graphic should reinforce the project's subject (sound, notes, connected knowledge, or data health).
- Validate mobile layout, keyboard focus, contrast, internal anchors, reduced motion, and the no-JavaScript fallback before shipping.
