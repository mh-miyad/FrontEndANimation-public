---
name: animated-web-experience
description: Create, improve, or review polished animated websites, landing pages, hero sections, image sliders, text animations, scroll experiences, GSAP/ScrollTrigger/Lenis motion, Three.js/WebGL effects, React/Next.js animated components, and HTML/CSS/JS motion prototypes from a natural-language brief. Use when the user asks to make a website "nice", add animations, build Awwwards-style interactions, create sliders/carousels, animate text, improve UI/UX, check accessibility, or combine frontend design with motion quality.
---

# Animated Web Experience

Build production-grade animated web interfaces from text briefs. Combine distinctive frontend design, UI/UX rigor, and reusable motion patterns from `references/animation-sourcebook.md`.

## Core Workflow

1. Parse the brief:
   - Product/site type, audience, content, brand tone, framework, deadline.
   - Motion intent: text reveal, image slider, scroll scene, hover interaction, 3D/WebGL, dashboard micro-interactions, or full page choreography.
   - Constraints: existing codebase, accessibility, performance, mobile support, package limits.

2. Pick one strong art direction:
   - Examples: editorial, luxury, brutalist, industrial, playful, cinematic, minimal, retro-futuristic, product-focused, utility-dense.
   - Avoid generic purple gradients, bland card grids, default fonts, stock-looking decorative shapes, and repeated AI-style layouts.

3. Choose the motion system:
   - CSS only: small hover, reveal, loading, low-complexity static sites.
   - GSAP: coordinated timelines, text reveal, slider transitions, scroll-linked animation.
   - GSAP + ScrollTrigger + Lenis: pinned sections, scrubbed scroll, smooth scroll narratives.
   - React/Next.js + `@gsap/react` + `split-type`: reusable animated components.
   - Three.js/WebGL: shader distortion, immersive image transitions, full-bleed 3D scenes.
   - Matter.js or physics library: physics-based hover/tag interactions.

4. Implement working code:
   - Use the existing project stack and conventions first.
   - If no project exists, default to plain HTML/CSS/JS for standalone demos, or React/Next.js when requested.
   - Use real layout/content, not placeholder-only sections.
   - Keep animations tied to product meaning, not decoration.

5. Verify:
   - Run available build/tests/lint.
   - For frontend changes, open the page in a browser when possible and check desktop/mobile.
   - Check no overlap, no horizontal mobile scroll, visible focus states, and reduced motion support.

## Animation Pattern Selector

Read `references/animation-pattern-index.md` first when choosing a sourcebook pattern.

Load `references/animation-sourcebook.md` only when needing detailed implementation snippets. It is large; search within it by pattern name or keywords instead of loading the whole file.

Use these families:

| User asks for | Pattern family | Typical stack |
|---|---|---|
| "image slider", "carousel", "gallery" | scroll-pinned gallery, circular slider, 3D deck, strip reveal, WebGL liquid transition | GSAP, ScrollTrigger, Lenis, Three.js |
| "text animation", "Awwwards text", "heading reveal" | split text, block reveal, marquee, scroll word fill | GSAP, SplitType, ScrollTrigger |
| "website from text", "make it nice" | full art direction + page choreography | CSS/JS or React/Next.js |
| "hover animation" | elastic hover, physics tags, card expansion | GSAP, Matter.js |
| "scroll animation" | pinned sections, scrub timelines, parallax, progress indicators | GSAP, ScrollTrigger, Lenis |
| "premium visual effect" | shader, liquid lens, distortion, masked transition | Three.js/WebGL + GSAP |

## Design Rules

- Make the first viewport useful and visually specific to the product, not a generic landing page shell.
- Use distinctive typography. Avoid Arial/Roboto/Inter/system defaults unless matching an existing design system.
- Use a clear palette with restrained accents. Avoid one-note purple/blue gradient themes.
- Prefer real imagery or meaningful generated/available assets for websites; do not rely on abstract SVG decoration.
- Keep cards at `8px` radius or less unless the codebase has another design system.
- Use icons from the existing icon library or Lucide/Heroicons; avoid emoji as UI icons.
- Keep controls feature-complete: loading, empty, error, active, hover, focus, disabled states.

## Motion Rules

- Animate transform/opacity/clip-path/custom CSS variables; avoid layout-thrashing width/height/top/left animation unless deliberate and measured.
- Add `will-change` only to elements actively animated.
- Use `prefers-reduced-motion` fallback. Disable smooth scroll, scrub, big parallax, and long timelines for reduced motion.
- Keep mobile interactions touch-first. Do not depend on hover for primary actions.
- Debounce wheel/touch threshold sliders to avoid accidental rapid transitions.
- For scroll-pinned scenes, reserve enough scroll distance and avoid content being trapped behind fixed UI.
- Replace paid GSAP SplitText with `split-type` or a custom splitter unless the project already owns a license.

## Code Patterns

For plain HTML/CSS/JS:
- Include `viewport` meta.
- Use semantic sections.
- Put GSAP/ScrollTrigger/Lenis setup in one JS entry.
- Call `ScrollTrigger.refresh()` after images/fonts load if layout depends on them.

For React/Next.js:
- Mark motion components as client components.
- Use `useRef`, scoped selectors, `useGSAP`, and cleanup contexts.
- Avoid reading `window` during SSR.
- Split reusable effects into components, but keep one-off hero choreography close to the page.

For Three.js/WebGL:
- Make the canvas full-bleed and primary, not a small decorative card.
- Check image texture loading, resize handling, DPR limits, and fallback content.
- Verify the canvas is nonblank and framed correctly.

## Accessibility + UX Checks

- Text contrast at least 4.5:1 for normal text.
- Keyboard focus visible on links, buttons, menus, sliders, and custom controls.
- Icon-only buttons need `aria-label`.
- Images need meaningful `alt` unless decorative.
- Body text at least `16px` on mobile.
- Touch targets at least `44px`.
- No horizontal scroll at 375px.
- Loading buttons disabled during async actions.
- Animation must not hide essential content from keyboard or screen reader users.

## Review Mode

When the user asks to review/check/audit:

1. Inspect the relevant files.
2. If internet access is available and current rules are required, fetch the latest Web Interface Guidelines from:
   `https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md`
3. Prioritize findings by severity: broken behavior, accessibility failures, responsive bugs, performance risks, design inconsistencies.
4. Give file/line references and concrete fixes.

## References

- `references/animation-pattern-index.md` - compact selector for sourcebook examples.
- `references/animation-sourcebook.md` - user's large animation code/reference collection. Search before loading.
