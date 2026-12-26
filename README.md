# Portfolio Serial 01 — Code Editor / Terminal IDE

Serial **01** of 10 portfolio demos. **This redesign replaces the previous
same-template version** ("Neon Orbit" canvas hero + generic cards) with a
completely different concept: the whole page is a code editor.

## Concept
- **Demo person:** Arif Rahman — full-stack developer, Dhaka *(fictional, labelled DEMO on-page)*
- **Platform / vibe:** dark IDE window (`#0d1117`-ish), window chrome with
  traffic-light dots, file tabs (`about.ts`, `projects.json`, `package.json`,
  `git-log`, `README.md`, `issues`, `terminal`), line-number gutter, blue
  status bar. Monospace throughout; syntax colours purple/green/orange/blue.
- **Modules:** editor hero with JS typewriter of shell commands · **animated
  3D scene** (below) · projects as public repos (language dots, stars/forks,
  topics, problem → demo outcome) · skills as a `package.json` block ·
  experience as a `git log` with hashes · services/process as `README.md`
  headings · FAQ as open issues · contact as a terminal prompt with blinking
  cursor · sticky mobile WhatsApp/projects bar.
- **Interaction:** typing animation, tab highlight, scroll reveal, pointer
  parallax on the 3D scene, native `<details>` FAQ.

## 3D scene + performance
- Custom canvas 3D projection (no library, no external assets): six lit,
  glowing **code cubes** (`{}`, `</>`, `fn`, `=>`, `npm`, `git`) with
  per-face gradient shading, gloss edges and shadows, orbiting a
  **torus-knot-like ring** drawn in three passes (halo, gradient tube,
  specular line), over a radial glow, reflection pool and particles.
- Renders at `devicePixelRatio` **capped at 2** for sharpness; resizes via
  `ResizeObserver`; **pauses when the tab is hidden**; fewer particles and
  knot segments on small screens; pointer parallax (touch-safe, passive).
- `prefers-reduced-motion`: typewriter stops, scene renders one static frame,
  reveals/blink disabled. Graceful fallback: if canvas is unavailable the
  gradient panel + caption still read as intentional artwork.

## Phone rules (built in)
Viewport meta; no horizontal overflow/clipping at 360–390px (tabs scroll
inside their own strip, code wraps); 16px+ body; 48px+ tap targets;
sticky mobile CTA; hero scene fills its panel on phone and desktop;
no external fonts/images — CSS/SVG/canvas only.

## Replace-demo checklist
1. Real name, role, city, bio, photo (if any) — remove every DEMO label only when true.
2. Real projects with permitted outcomes; fix stars/forks/topics or remove them.
3. Real stack in `package.json`, real `git log` history, real prices/process terms.
4. Real testimonial with permission, or delete the quote.
5. WhatsApp placeholder (`href="#contact"`, "add real number") → real `wa.me` link with prefilled message.
6. Domain, SEO title/description, OG image, analytics; QA buttons, slow 4G,
   360/390px + desktop, reduced-motion, share preview.

## Run / check
Open `index.html` in any browser. Check phone width first, then desktop.
JS verified with `node --check` on the extracted script.

## Signature wow moment (masterpiece pass)
Tap/click the 3D scene: code glyphs (`{} </> fn => npm git`) explode outward then reassemble. The contact terminal is live — type `help`, `work`, `contact`, `hire`, `skills`, `whoami` or `clear` (or tap the chips) and it answers/scrolls. Magnetic buttons + cursor glow on fine pointers; entrance choreography <1s; reduced-motion disables burst/glow/magnetic.
