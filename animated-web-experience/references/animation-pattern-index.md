# Animation Pattern Index

Use this index before searching `animation-sourcebook.md`.

## Image Slider / Gallery

- `Image Slider-1`, `ScrollTrigger Overdrive`: pinned gallery, absolute cards, GSAP ScrollTrigger, Lenis, center-distance mapping, cards enter/exit by nearest edge.
- `circular image slider`: SVG donut slice masks, trigonometry path generation, wheel-controlled rotation, GSAP background fade.
- `img slider 4`, `Scroll-Powered GSAP 3D Deck Slider`: perspective stack, infinite DOM loop, scroll/swipe thresholds, custom text split replacing premium SplitText.
- `img slider 5`, `Scroll-Driven GSAP Slider`: pinned section, image swap, line title animation, vertical progress indicator, Lenis + ScrollTrigger.
- `img slider 6`, `liquid lens`: Three.js canvas, shader distortion, GSAP text reveal, split characters, WebGL transition uniforms.
- `image slider 7`, `sticky-slider`: generated horizontal strips, clip-path reveal, pinned ScrollTrigger, staggered zoom reveal.

## Text Animation

- `Awwwards-Style Text Animation Component`: Next.js reusable `AnimatedHeader`, GSAP, `@gsap/react`, ScrollTrigger, `split-type`; supports load, trigger, scrub.
- `Text animation -2`, `Overengineered GSAP Hover Animation`: GSAP hover states plus Matter.js falling tags.
- `Block Reveal Text Animation`: Next.js, GSAP, Lenis, `split-type`, masked line blocks.
- `GSAP Scroll-Driven Text Animation with an Infinite Marquee`: SplitType lines/words, Lenis velocity, cloned marquee, corner progress bar.
- `Site of the Week Scroll Animation`: CSS variable `--clip`, pseudo-element text fill, scroll-driven horizontal/vertical service headers.

## Search Keywords

Search exact strings in `animation-sourcebook.md`:

- `ScrollTrigger Overdrive`
- `circular image slider`
- `3D Deck Slider`
- `Scroll-Driven GSAP Slider`
- `liquid lens`
- `sticky-slider`
- `AnimatedHeader`
- `Overengineered GSAP Hover Animation`
- `Block Reveal Text Animation`
- `Infinite Marquee`
- `Site of the Week Scroll Animation`

## Implementation Notes

- Prefer free alternatives to paid GSAP plugins: `split-type` or custom text splitter instead of SplitText.
- Use Lenis only when smooth scroll is central to the experience; keep native scroll for simpler sites.
- For sourcebook code pasted from markdown, normalize escaped characters before using it in real files.
- Replace placeholder image URLs with project assets or stable remote URLs.
- Keep sourcebook patterns as inspiration, not blind copy; adapt layout, breakpoints, naming, and cleanup to the target codebase.
