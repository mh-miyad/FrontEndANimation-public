---
name: frontend-design-by-xiom
description: Master developer skill for crafting beautiful, premium, and motion-driven web experiences. Integrates elite UI/UX guidelines, distinctive frontend design paradigms, smooth scroll momentum, and 4 advanced GSAP/ScrollTrigger/SVG animation engines.
---

# frontend-design-by-xiom - Master Design & Animation Intelligence

This master skill is designed to build high-end, visual-heavy, and motion-driven websites that wow users at first glance. It consolidates professional-grade UI/UX parameters, creative custom aesthetics, and advanced animation math to ensure flawless performance, total accessibility, and unique branding.

---

## 1. Safety & Architecture Protocols

### Package Manager Detection
- Check for `pnpm-lock.yaml` $\rightarrow$ Use `pnpm`
- Check for `bun.lockb` $\rightarrow$ Use `bun` (Preferred for speed if available)
- Check for `yarn.lock` $\rightarrow$ Use `yarn`
- Default: `npm`

### Modularity & Code Quality
- **The "No 200 Lines" Rule**: Keep files small, readable, and highly focused. Break complex pages into reusable features and atomic elements (e.g., `ProductGallery.tsx`, `AddToCartButton.tsx`).
- **Refactoring Protocol**: Proactively suggest refactoring when a file grows larger than 200 lines. Propose clean components with explicit parent-child state interfaces.
- **Strict Type Safety**: Ensure 100% type safety. Never use implicit `any`. Cleanly type all data interfaces and component properties.

---

## 2. Elite UI/UX Guidelines (Consolidated Priority Rules)

When designing layouts, interaction, and styling, implement the following standard priorities:

### Priority 1: Accessibility (CRITICAL)
- **Contrast**: Maintain a minimum 4.5:1 ratio for normal body text and 3:1 for large text.
- **Focus Rings**: Interactive items (`button`, `a`, input field) must have a clean, visible `:focus-visible` outline.
- **Keyboard Navigation**: Ensure natural tab order matching the visual screen layout.
- **ARIA & Labels**: Use descriptive `aria-label` for icon-only buttons. Use descriptive `alt` tags on images.
- **Semantic HTML**: Mark structure cleanly with `<header>`, `<main>`, `<section>`, `<nav>`, `<article>`, and `<footer>`.

### Priority 2: Touch & Interaction (CRITICAL)
- **Size**: Touch targets must be at least `44x44px` on mobile screens with ample margins.
- **Cursor State**: Clickable elements must have `cursor: pointer` explicitly styled or verified.
- **Async Action Feedback**: Buttons must disable or display an active loading state (e.g., spinner) during async API processes.
- **Hover Feedback**: Never cause a layout shift on hover. Transition visual values like colors, borders, and subtle box shadows (with `transition: all 0.2s ease`).

### Priority 3: Spatial Layout & Responsive Design
- **Floating Navigation**: Float navbars slightly inside the viewport (e.g., `top: 1rem; left: 1rem; right: 1rem;`) rather than sticking them flush to `top: 0`. Use generous padding.
- **Content Padding**: Reserve space under fixed bars (e.g., matching navbar height) so no content is clipped underneath.
- **Consistent Constraints**: Standardize layout wrappers. Stick to a single container max-width (e.g., `max-w-6xl` or `max-w-7xl`).
- **Responsive Scales**: Ensure layouts degrade gracefully down to mobile screens (tested at 375px, 768px, 1024px, 1440px) without horizontal scrolls or text overflows.

### Priority 4: Performance & Hardware Acceleration
- **Image Formats**: Deliver responsive images using `next/image` or standard HTML `srcset`, preferring modern WebP/AVIF formats and lazy loading.
- **Reduced Motion**: Respect system preferences by implementing media queries:
  ```css
  @media (prefers-reduced-motion: reduce) {
    * {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
      scroll-behavior: auto !important;
    }
  }
  ```
- **GPU Rendering**: Force GPU acceleration on complex moving components by declaring `will-change: transform, opacity` and using transforms (`translate3d`, `scale`, `rotate`) rather than animating properties like `width`, `height`, or positioning offsets (`top`, `left`).

---

## 3. Premium Frontend Aesthetics (Anti-AI "Slop" Standards)

Break completely from generic, sterile designs. Build unique, high-end identities.

### Standard CSS Variable System
Build a CSS variable engine at the top of every design stylesheet to ensure color, background, border, and typography tokens are fully synchronized:
```css
:root {
  --bg-primary: #0f0f11;
  --bg-secondary: #161619;
  --text-primary: #f5f5f7;
  --text-secondary: #a1a1aa;
  --accent: #d1ff00; /* Neon Highlighter Accent */
  --accent-rgb: 209, 255, 0;
  --border: rgba(255, 255, 255, 0.08);
  --border-focus: rgba(209, 255, 0, 0.4);
  --font-display: 'Instrument Serif', serif;
  --font-body: 'Space Mono', monospace;
}
```

### Aesthetic Tone Choices
- **Brutalist / Industrial Raw**: Heavy dark backgrounds, solid borders (e.g., `2px solid var(--accent)`), monospaced sans-serifs, neon/lime highlights, asymmetric grid offsets, structural layouts.
- **Luxury Refined**: Sophisticated serif headings (e.g., `Playfair Display`, `Cormorant Garamond`), generous negative white space, fine sub-pixel borders, muted gold or deep navy accents.
- **Glassmorphism / Neon Dark**: Semi-transparent card styling using backing blur overlays:
  ```css
  .glass-card {
    background: rgba(255, 255, 255, 0.03);
    backdrop-filter: blur(12px);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 16px;
  }
  ```
- **Bento Grid Layouts**: Clean, modern dashboards or portfolios built using CSS grid systems that automatically scale components inside balanced spatial cards:
  ```css
  .bento-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
  }
  ```

### Typography Master Rules
- **DO NOT** use Arial, Inter, or system sans-serifs by default.
- **DO** pair a high-character, premium display font with a clean, readable body font.
- **Recommended Font Pairs**:
  - `Instrument Serif` (Italic Display) + `Space Mono` (Utility Body)
  - `Syne` (Geometric Display) + `Outfit` (Modern Sans-Serif Body)
  - `Cabinet Grotesk` (High-Contrast Sans Display) + `Satoshi` (Body)
  - `Cormorant Garamond` (Luxury Serif) + `Inter` (Sleek, low-weight Sans-serif Body)

---

## 4. Momentum Smooth Scroll & Lenis Standards

For high-end interactive websites, standard scroll momentum needs to be butter-smooth. Always pair Lenis with GSAP's ScrollTrigger logic:

```javascript
import gsap from 'gsap';
import ScrollTrigger from 'gsap/ScrollTrigger';
import Lenis from '@studio-freight/lenis';

// 1. Register Plugins
gsap.registerPlugin(ScrollTrigger);

// 2. Initialize Lenis
const lenis = new Lenis({
  duration: 1.2,
  easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)), // Smooth exponential
  orientation: 'vertical',
  gestureOrientation: 'vertical',
  smoothWheel: true,
  wheelMultiplier: 1,
  touchMultiplier: 2,
  infinite: false,
});

// 3. Synchronize Lenis with GSAP Ticker
lenis.on('scroll', ScrollTrigger.update);

gsap.ticker.add((time) => {
  lenis.raf(time * 1000);
});

// Disable lag smoothing to prevent visual desyncs
gsap.ticker.lagSmoothing(0, 0);
```

---

## 5. Elite Animation Engines

Here are the blueprints for 4 advanced, reverse-engineered animation engines.

### Engine 1: ScrollTrigger Overdrive Gallery (Pinned Set Sweeper)

**Aesthetics**: Perfect for pinned landing page sections. Cards are scattered organically in a circular band. As the user scrolls, sets of cards fly outward to the nearest edge of the screen, and new sets of cards fly in from offscreen, synchronized with smooth text changes.

```mermaid
graph TD
    A[User Scroll Action] -->|Scrub Scroll Progress| B(Pin Gallery Section)
    B --> C{Progress Triggers New Section?}
    C -->|Yes| D[Trigger Active Set Exit Animation]
    C -->|Yes| E[Trigger New Set Entrance Animation]
    C -->|Yes| F[Animate Section Heading Fade]
    D -->|Calculate Trajectory| G[Animate Cards to Nearest Screen Edge]
    E -->|Initialize Offscreen| H[Fly Cards into Organically Scattered Center]
```

#### Math & Logic (Nearest Edge Exit Trajectory)
To keep the exit animation natural and smooth, calculate the center coordinate of each card ($x, y$) relative to the viewport. Determine which of the four edges (Left, Right, Top, Bottom) is nearest, and propel the card beyond that boundary:

$$\Delta_{\text{Left}} = x \quad | \quad \Delta_{\text{Right}} = W - x \quad | \quad \Delta_{\text{Top}} = y \quad | \quad \Delta_{\text{Bottom}} = H - y$$

$$\Delta_{\text{Min}} = \min(\Delta_{\text{Left}}, \Delta_{\text{Right}}, \Delta_{\text{Top}}, \Delta_{\text{Bottom}})$$

```javascript
function getExitPosition(cardCx, cardCy, cardWidth, cardHeight) {
  const dLeft = cardCx;
  const dRight = window.innerWidth - cardCx;
  const dTop = cardCy;
  const dBottom = window.innerHeight - cardCy;
  
  const minDistance = Math.min(dLeft, dRight, dTop, dBottom);
  const offset = 300; // Buffer to push card fully offscreen
  const variance = () => (Math.random() - 0.5) * 300; // Secondary axis drift

  if (minDistance === dLeft) {
    return { x: -cardWidth - offset, y: cardCy + variance() };
  } else if (minDistance === dRight) {
    return { x: window.innerWidth + cardWidth + offset, y: cardCy + variance() };
  } else if (minDistance === dTop) {
    return { x: cardCx + variance(), y: -cardHeight - offset };
  } else {
    return { x: cardCx + variance(), y: window.innerHeight + cardHeight + offset };
  }
}
```

#### Core Implementation Snippet
```javascript
// Scatter and animate cards in from nearest edge
function animateCardTransition(exitingCards, enteringCards, config) {
  const tl = gsap.timeline();

  // 1. Send active cards offscreen
  exitingCards.forEach(card => {
    const exitPos = getExitPosition(card.cx, card.cy, config.width, config.height);
    tl.to(card.el, {
      x: exitPos.x - config.width / 2,
      y: exitPos.y - config.height / 2,
      rotation: card.rotation + (Math.random() - 0.5) * 120, // Tumble
      duration: 1.2,
      ease: "power3.inOut",
      onComplete: () => card.el.remove() // Clean DOM
    }, 0);
  });

  // 2. Fly in new cards from offscreen
  enteringCards.forEach(card => {
    const startPos = getExitPosition(card.cx, card.cy, config.width, config.height);
    gsap.set(card.el, {
      x: startPos.x - config.width / 2,
      y: startPos.y - config.height / 2,
      rotation: card.rotation + (Math.random() - 0.5) * 120
    });

    tl.to(card.el, {
      x: card.cx - config.width / 2,
      y: card.cy - config.height / 2,
      rotation: card.rotation,
      duration: 1.2,
      ease: "power3.inOut"
    }, 0.2); // Overlap
  });

  return tl;
}
```

---

### Engine 2: Scroll-Controlled Circular SVG Wheel Spinner

**Aesthetics**: Minimalist luxury portfolio spinner. A circular wheel segmented into custom donut slices holds preview images. In the center, a highlighted title and needle indicator remain pinned. Scrolling translates into smooth inertia rotation on both the wheel and the center indicator, updating the full-screen desaturated background image.

```mermaid
graph TD
    A[Mouse Wheel / Drag Event] --> B[Nudge Target Angles]
    B --> C[Lerp Current Angles toward Target Angles]
    C --> D[Rotate SVG Segment Groups via Matrix/CSS Transforms]
    C --> E[Rotate Central Needle Indicator Line]
    C --> F[Calculate Current Active Segment Index]
    F -->|Index Changes| G[Update Central Widget Title]
    F -->|Index Changes| H[Fade-in High-Res Background Image via GSAP]
```

#### Trigonometric SVG Arc Generation
To draw a perfect segmented ring, use polar coordinates to build custom SVG paths dynamically:

$$x = c_x + r \cdot \cos(\theta) \quad | \quad y = c_y + r \cdot \sin(\theta)$$

```javascript
function getCircularPoint(cx, cy, radius, angleInRadians) {
  return {
    x: cx + radius * Math.cos(angleInRadians),
    y: cy + radius * Math.sin(angleInRadians)
  };
}

function buildSegmentPath(cx, cy, innerR, outerR, startAngle, endAngle) {
  const p1 = getCircularPoint(cx, cy, outerR, startAngle);
  const p2 = getCircularPoint(cx, cy, outerR, endAngle);
  const p3 = getCircularPoint(cx, cy, innerR, endAngle);
  const p4 = getCircularPoint(cx, cy, innerR, startAngle);
  
  const largeArcFlag = (endAngle - startAngle) > Math.PI ? 1 : 0;
  
  return [
    `M ${p1.x} ${p1.y}`,
    `A ${outerR} ${outerR} 0 ${largeArcFlag} 1 ${p2.x} ${p2.y}`,
    `L ${p3.x} ${p3.y}`,
    `A ${innerR} ${innerR} 0 ${largeArcFlag} 0 ${p4.x} ${p4.y}`,
    `Z`
  ].join(" ");
}
```

#### Core Inertial Loop (Lerping wheel rotation)
```javascript
let currentSpinnerAngle = 0, targetSpinnerAngle = 0;
let currentIndicatorAngle = 0, targetIndicatorAngle = 0;

function updatePhysicsLoop() {
  // Linear interpolation for silky smooth deceleration
  currentSpinnerAngle = currentSpinnerAngle + (targetSpinnerAngle - currentSpinnerAngle) * 0.05;
  currentIndicatorAngle = currentIndicatorAngle + (targetIndicatorAngle - currentIndicatorAngle) * 0.05;

  // Apply transformations
  svgWheelElement.setAttribute("transform", `rotate(${currentSpinnerAngle}, ${cx}, ${cy})`);
  svgNeedleElement.setAttribute("transform", `rotate(${currentIndicatorAngle}, ${cx}, ${cy})`);

  // Detect index of intersecting element
  const degreesPerSegment = 360 / totalSegments;
  const relativeAngle = (currentIndicatorAngle - currentSpinnerAngle) % 360;
  const normalizedAngle = relativeAngle >= 0 ? relativeAngle : 360 + relativeAngle;
  const activeIndex = Math.round(normalizedAngle / degreesPerSegment) % totalSegments;

  updateActiveContent(activeIndex);
  requestAnimationFrame(updatePhysicsLoop);
}

// Wheel Scroll Listener
window.addEventListener("wheel", (e) => {
  e.preventDefault();
  const scrollFactor = e.deltaY * 0.2;
  targetIndicatorAngle += scrollFactor;
  targetSpinnerAngle -= scrollFactor; // Rotate opposite directions
}, { passive: false });
```

---

### Engine 3: Infinite Parallax Scroll & Sync'd Minimap

**Aesthetics**: Avant-garde catalog slider. Complete virtual scrolling that enables an infinite viewport list. Dynamic parallax shift updates the positioning of image content. In the center, a floating minimalist minimap mirrors the active slide's thumbnail, metrics, and details.

```mermaid
graph TD
    A[Scroll / Touch Input] --> B[Recalculate Scroll TargetY]
    B --> C[Interpolate currentY towards targetY]
    C --> D[Determine Central Slide Index]
    D --> E[Dynamically Generate Elements inside Buffer Bounds]
    D --> F[Recycle / Destroy Offscreen Elements]
    C --> G[Translate Slides & Apply Parallax Transform to Inner Images]
    C --> H[Sync Minimap Thumbnail & Slide Details List]
```

#### Math & Logic (Virtual Buffer & Wrap Indexing)
To maintain 60FPS on web pages, load only active and nearby slides (the buffer) and reuse DOM nodes dynamically. Calculate wrapped indices to construct an infinite loop seamlessly:

$$\text{WrappedIndex} = \left((i \bmod N) + N\right) \bmod N$$

$$\text{ParallaxShift} = \text{distanceFromCenter} \cdot \mu_{\text{parallax}}$$

```javascript
function getWrappedData(index, dataArray) {
  const wrapped = ((index % dataArray.length) + dataArray.length) % dataArray.length;
  return dataArray[wrapped];
}

function updateParallax(imageElement, elementIndex, currentY, itemHeight) {
  // Distance from center of screen
  const distanceFromCenter = (elementIndex * itemHeight) + currentY;
  const shiftOffset = distanceFromCenter * 0.45; // 0.45 multiplier for depth
  
  // Update transform with small scaling to avoid border gaps
  imageElement.style.transform = `translateY(${shiftOffset}px) scale(1.15)`;
}
```

#### Node Recycling Engine
```javascript
const activeNodes = new Map();
const bufferSize = 2; // Buffer nodes above and below viewport

function recycleElements(currentY, itemHeight, dataset) {
  const currentIndex = Math.round(-currentY / itemHeight);
  const minBound = currentIndex - bufferSize;
  const maxBound = currentIndex + bufferSize;

  // 1. Create newly in-bound elements
  for (let i = minBound; i <= maxBound; i++) {
    if (!activeNodes.has(i)) {
      const data = getWrappedData(i, dataset);
      const li = document.createElement('li');
      li.className = 'project-item';
      li.innerHTML = `<img src="${data.img}" alt="${data.title}" />`;
      
      container.appendChild(li);
      activeNodes.set(i, {
        el: li,
        img: li.querySelector('img')
      });
    }
  }

  // 2. Clean up out-of-bound nodes to optimize memory
  activeNodes.forEach((node, index) => {
    if (index < minBound || index > maxBound) {
      node.el.remove();
      activeNodes.delete(index);
    }
  });
}
```

---

### Engine 4: Scroll-Powered GSAP 3D Deck Slider

**Aesthetics**: Sleek 3D presentation stack. Slide decks are layered deep on the Z-axis. Dragging, swiping, or scrolling triggers a dynamic transition where the frontmost card lifts, flies offscreen, and the remaining stack shifts forward. A custom word-splitting engine transitions the typography in coordinate synchronization.

```mermaid
graph TD
    A[Swipe / Scroll Event] --> B{Animation Locked?}
    B -->|Yes| C[Ignore Input]
    B -->|No| D[Lock Action]
    D --> E[Lift & Fly Out Frontmost Card]
    D --> F[Shift & Scale Remaining Stack Elements Forward]
    D --> G[Generate New Card at Rear of Depth Queue]
    D --> H[Run Custom SplitText In-Line Word Transition]
    E & F & G & H -->|GSAP OnComplete| I[Unlock Action & Recycle DOM Nodes]
```

#### Math & Logic (3D Layering Depth Queue)
Create high-fidelity perspective using mathematical depth parameters:

$$\text{Z-Position}(idx) = idx \cdot Z_{\text{offset}}$$

$$\text{Y-Position}(idx) = idx \cdot Y_{\text{offset}}$$

$$\text{Opacity}(idx) = 1.0 - (idx \cdot \alpha_{\text{step}})$$

```javascript
// Shift stack configuration
const zOffset = -300; 
const yOffset = 40;   
const totalVisible = 5;

function arrangeStack(slides, duration = 1.2) {
  slides.forEach((slide, index) => {
    // Frontmost is 0, rear is N
    const targetZ = index * zOffset;
    const targetY = index * yOffset;
    const targetOpacity = index >= totalVisible - 1 ? 0 : 1 - (index * 0.15);

    gsap.to(slide, {
      z: targetZ,
      y: targetY,
      opacity: targetOpacity,
      duration: duration,
      ease: "power3.inOut"
    });
    
    // Reveal header words only on front card
    gsap.to(slide.wordInners, {
      yPercent: index === 0 ? 0 : 100,
      duration: 0.8,
      ease: "power2.out",
      stagger: 0.05
    });
  });
}
```

#### Custom Inline Word-Splitting Utility
To avoid commercial license dependencies (like GSAP's proprietary SplitText plugin), use this highly reliable, custom DOM text-splitter utility:
```javascript
function splitTextCustom(element) {
  const text = element.innerText;
  element.innerHTML = '';
  const words = text.split(' ');
  const innerElements = [];
    
  words.forEach(wordText => {
    const wordWrap = document.createElement('span');
    wordWrap.style.display = 'inline-block';
    wordWrap.style.overflow = 'hidden';
    wordWrap.style.paddingBottom = '0.15em'; // Prevent letter descenders clipping
    wordWrap.style.marginRight = '0.25em';
      
    const wordInner = document.createElement('span');
    wordInner.style.display = 'inline-block';
    wordInner.style.willChange = 'transform';
    wordInner.innerText = wordText;
      
    wordWrap.appendChild(wordInner);
    element.appendChild(wordWrap);
    innerElements.push(wordInner);
  });
  
  return innerElements; // Return references to animate using yPercent
}
```

---

## 6. Pre-Delivery Quality Checklist

Before finalizing any frontend codebase, verify that:
1. [ ] **No Emojis**: Emojis are completely absent from UI structures; all icons are implemented using custom inline SVG pathways.
2. [ ] **Cursor State**: Every card, slider container, and clickable action element has `cursor: pointer` declared.
3. [ ] **Stable Hover states**: Hover animations apply transform/color shifts that never cause adjacent flex/grid shifts.
4. [ ] **Light Mode Contrast**: Standard font contrast on light backgrounds measures at least 4.5:1 (Slate-900 `#0F172A` text over transparent cards; no light-gray text on white).
5. [ ] **Mobile Responsiveness**: Layouts are fully fluid down to `375px` width without horizontal scrollbars, utilizing standard fluid font utilities (`clamp()`).
6. [ ] **Prefers-Reduced-Motion**: CSS standard resets properly override moving components if reduced motion is requested.
7. [ ] **Memory Leaks**: All global resize listeners and ScrollTrigger systems are cleared inside cleanup modules (e.g., `ScrollTrigger.getAll().forEach(t => t.kill())`).
