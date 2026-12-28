# BEYOND THE CLICK — Design System

**Project:** BEYOND THE CLICK  
**Format:** Cinematic technical documentary  
**Runtime target:** 112 seconds (within the approved 90–120 second range)  
**Master frame:** 1920 × 1080, 16:9, 30 fps  
**Mood:** Cinematic and technical  
**Canvas:** Dark  
**Status:** Pre-production approved; no composition HTML authored yet

## Creative premise

Reveal the hidden journey behind an ordinary browser navigation. The film begins with a familiar click, travels through the browser, DNS, secure transport, edge infrastructure, application logic and a database, then returns to the browser as rendered pixels.

The viewer should feel as if a camera has entered a living technical system. The film is an explainer, not a literal packet-level network simulator: visual metaphors must remain legible and technically honest.

## Style prompt

A premium, cinematic technology documentary with deep midnight-blue environments, precise architectural diagrams, volumetric cyan light, restrained amber highlights, and tactile depth. Camera movement is deliberate and motivated by the data journey. Combine editorial typography, fine technical annotation, procedural 3D structures, restrained particle fields, and crisp interface details. The result should feel engineered, spacious, and credible—not like a generic cyberpunk montage or a dashboard template.

## Color system

| Token | Hex | Role |
|---|---|---|
| --bg-void | #07111F | Primary canvas; deep navy-black |
| --bg-panel | #10253A | Raised surfaces, architecture planes |
| --cyan | #5EEBFF | Outbound requests, active paths, browser/network focus |
| --amber | #FFB454 | Backend processing, database work, returning response |
| --white | #EAF4FF | Primary type and high-priority geometry |
| --muted | #9CB2C8 | Secondary labels and supporting information |
| --line | #29445E | Structural rules, inactive connections |
| --deep-blue | #0B1D30 | Alternate environment depth |

### Color semantics

- **Cyan = outbound / request / browser / network.**
- **Amber = compute / storage / response preparation.**
- **White = explanation / key facts / system boundaries.**
- Muted blue-grey is reserved for inactive infrastructure and secondary annotations.
- Do not swap cyan and amber meanings between scenes.
- Use localized radial glows, not full-frame linear gradients. Preserve dark detail after H.264 encoding.

## Typography

Typography communicates three distinct voices:

1. **Display / narrative:** Barlow Condensed, weight 800–900. Use for short scene titles and dramatic statements. Tight tracking around -0.035em.
2. **Technical / telemetry:** IBM Plex Mono, weight 400–600. Use for IP-like strings, request lines, status codes, protocol labels, measurements, and timestamps.
3. **Explanatory / body:** IBM Plex Sans, weight 350–500. Use sparingly for short supporting sentences and labels.

Use large video typography, not web UI sizing:
- Hero titles: 72–112 px.
- Scene headings: 58–76 px.
- Explanatory copy: 24–32 px.
- Technical labels: 18–22 px.
- Micro-annotations: 16 px minimum.

Use tabular numerals for all aligned values. Keep body copy concise and readable at normal playback size. No long paragraphs on screen. The narration carries the detail; on-screen copy should label, clarify, or punctuate.

## Composition principles

- 16:9 master frame, 1920 × 1080.
- At least three visual depth layers per scene: environment, hero subject, and technical annotation/accent.
- Maintain two points of visual interest: the main subject and a secondary data path, label, or measurement.
- Anchor interface and annotation elements to a clear frame edge. Avoid generic centered-card layouts.
- Use generous negative space around the hero object.
- Keep all important text within a 120 px safe margin.
- Prefer large, legible labels over dense fake terminal output.
- Use believable technical notation, but never display secrets, real user data, or unexplained pseudo-code.

## Motion language

Motion should feel like the system is operating, not like objects are randomly floating.

- **Camera:** slow dolly, controlled orbit, macro push-in, parallax drift, and decisive pull-back. Camera motion must reveal a new relationship or scale.
- **Data:** cyan packets travel along explicit paths; amber pulses indicate processing or data retrieval. Keep direction consistent.
- **Architecture:** layers separate, align, and reconnect with mechanical precision.
- **Typography:** reveal with editorial wipes, tracking compression, masked movement, or short decisive slides. Avoid default fade-up on every element.
- **Ambient motion:** subtle and deterministic—slow scan, restrained particles, low-amplitude light pulses. No uncontrolled perpetual loops.
- **Easing:** vary by meaning. Use confident ease-outs for entrances, in-out curves for camera moves, and sharper ease-ins for decisive transitions. Avoid repeating one ease and one duration throughout.

### Scene rhythm

Each scene follows **build → breathe → resolve**:
- Build: establish the environment and reveal the hero object.
- Breathe: let the viewer read the diagram or understand the mechanism.
- Resolve: complete one visual action that motivates the next scene.

## Transition system

Primary transition: **grid dissolve / structured data handoff**, used for most scene changes. It should feel like one technical environment reconfiguring into the next—not a repeating tile wipe preset.

Accents:
- **Opening:** decisive macro push / focus pull from cursor to the browser's internal layers.
- **Topic shift:** restrained mechanical shutter or staggered panel handoff.
- **Network-to-backend handoff:** camera travels along the request path; cyan shifts to amber at the system boundary.
- **Climax:** fastest and most dimensional pull-back, revealing the complete architecture.
- **Outro:** slow color dip / restrained dissolve to the final title.

No arbitrary jump cuts. Each transition must preserve spatial or conceptual continuity. Avoid using a unique transition effect in every scene.

## Sound identity

- Narration is the primary information channel: calm, assured, curious, technically literate.
- Music: restrained electronic-cinematic bed, slow pulse, no overpowering trailer impacts.
- Sound design: tactile cursor click, subtle browser tone, soft network movement, restrained server-room texture, low processing pulses, database retrieval accents, and a clean resolving tone.
- Cyan request movement may have a light, airy transient; amber processing may have a warmer, lower-frequency texture.
- Mix narration clearly above music and effects. Avoid harsh high-frequency digital noise.

## Technical / rendering constraints

- HTML is the source of truth; animation must be seekable and deterministic.
- GSAP timelines are paused and registered according to the repository's HyperFrames contract.
- Do not use Math.random(), Date.now(), asynchronous timeline construction, network fetches, or infinite repeats.
- Use finite particle cycles and seeded values where variation is needed.
- Three.js/WebGL is reserved for hero shots where 3D depth materially improves the story. Use CSS/SVG for diagrams, labels, and simple structures.
- Any WebGL scene must be tested by seeking directly to arbitrary timestamps, not only by playing from the beginning.
- Avoid reliance on live APIs or real network calls. All visual data is authored and deterministic.
- Preserve frame readability and contrast after H.264 compression.

## What NOT to do

- No generic hacker green, neon-rain code walls, or cyberpunk clichés.
- No random floating numbers with no explanatory purpose.
- No full-screen linear gradients on dark backgrounds.
- No tiny labels, unreadable fake terminal logs, or dense dashboard panels.
- No gratuitous camera spins, shaky camera, or constant zoom.
- No random particle motion or non-deterministic animation.
- No repeated identical fade-up entrance in every scene.
- No jump cuts between the ten narrative chapters.
- No claims that every browser request always follows one identical network path. Caching, DNS resolution, connection reuse, HTTP version, and CDN behavior vary.
- No implying that DNS always happens on every navigation, or that every request always reaches an origin database.

## Accessibility and legibility

- Maintain strong text/background contrast; target WCAG AA where applicable.
- Do not rely on color alone: pair cyan/amber with labels, arrows, and directional cues.
- Captions should be synchronized to narration and remain clear of the hero subject.
- Keep key visual information on screen long enough to read.
- Provide a clean final frame with title and a concise closing line.

## Approval checklist

- [x] Cinematic and technical mood approved.
- [x] Dark canvas approved.
- [x] Cyan and amber color direction approved.
- [x] 16:9, 1920 × 1080, 30 fps master approved.
- [x] Runtime target approved: 90–120 seconds; planned runtime 112 seconds.
- [ ] Narration timing recorded and reviewed against generated voice.
- [ ] Typography font availability confirmed in the HyperFrames render environment.
- [ ] First visual proof-of-concept approved before full scene production.
