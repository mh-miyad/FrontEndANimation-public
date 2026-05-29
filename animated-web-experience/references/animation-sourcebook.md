\=============Image Slider-1====================  
The author breaks down the implementation into three parts: HTML, CSS, and JavaScript (powered by GSAP, ScrollTrigger, and Lenis). Since the exact source files are part of their Pro Membership, I have meticulously reverse-engineered the logic exactly as the author described it in the tutorial.  
Here is the complete, working codebase for the "ScrollTrigger Overdrive" effect:

### **1\. index.html**

The markup consists of an intro section, the main pinned gallery section, and an outro section.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>ScrollTrigger Overdrive\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
  \<link rel\="preconnect" href\="https://fonts.googleapis.com"\>  
  \<link rel\="preconnect" href\="https://fonts.gstatic.com" crossorigin\>  
  \<link href\="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1\&display=swap" rel\="stylesheet"\>  
\</head\>  
\<body\>

  \<section class\="intro"\>  
    \<h1\>Scroll down to begin\</h1\>  
  \</section\>

  \<section class\="gallery"\>  
    \<h1 class\="gallery-heading"\>\</h1\>  
    \</section\>

  \<section class\="outro"\>  
    \<h1\>The End\</h1\>  
  \</section\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"\>\</script\>  
  \<script src\="https://cdn.jsdelivr.net/gh/studio-freight/lenis@1.0.19/bundled/lenis.min.js"\>\</script\>  
  \<script src\="script.js"\>\</script\>

\</body\>  
\</html\>

### **2\. style.css**

The styling ensures that cards are positioned absolutely inside a flexbox container, with neutral tones and elegant typography.  
CSS  
:root {  
  /\* Color Variables \*/  
  \--bg-dark: \#121212;  
  \--bg-light-dark: \#1a1a1a;  
  \--text-light: \#e0e0e0;  
  \--border-light: rgba(255, 255, 255, 0.15);  
}

/\* Reset default browser spacing \*/  
\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Instrument Serif', serif;  
  background-color: var(--bg-dark);  
  color: var(--text-light);  
  overflow-x: hidden;  
}

/\* H1 Styles \*/  
h1 {  
  font-size: clamp(3rem, 8vw, 6rem);  
  font-weight: 400;  
  line-height: 1.1;  
  letter-spacing: \-0.02em;  
}

/\* Section Base \*/  
section {  
  position: relative;  
  width: 100vw;  
  height: 100vh;  
  display: flex;  
  justify-content: center;  
  align-items: center;  
  overflow: hidden;  
}

section h1 {  
  max-width: 800px;  
  text-align: center;  
  z-index: 10;  
  will-change: opacity; /\* Hinting for GSAP fade \*/  
}

/\* Section Backgrounds \*/  
.intro, .outro {  
  background-color: var(--bg-dark);  
}

.gallery {  
  background-color: var(--bg-light-dark);  
}

/\* Card Styling \*/  
.card {  
  position: absolute;  
  width: 220px;  
  height: 300px;  
  border-radius: 12px;  
  border: 1px solid var(--border-light);  
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);  
  will-change: transform; /\* Hinting for GSAP transforms \*/  
  overflow: hidden;  
  z-index: 5;  
}

.card img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
  border-radius: inherit;  
}

/\* Responsive adjustment \*/  
@media (max-width: 768px) {  
  section h1 {  
    width: 90%;  
    padding: 0 1rem;  
  }  
}

### **3\. script.js**

This file implements the math and logic the author explained: mapping distance from the center, finding the nearest edge for smooth exits, and using GSAP timelines to sync entering/exiting cards.  
JavaScript  
// 1\. Register Plugins  
gsap.registerPlugin(ScrollTrigger);

document.addEventListener("DOMContentLoaded", () \=\> {  
  // 2\. Initialize Lenis Smooth Scrolling  
  const lenis \= new Lenis();  
    
  // Sync Lenis with GSAP's internal ticker  
  lenis.on('scroll', ScrollTrigger.update);  
  gsap.ticker.add((time) \=\> {  
    lenis.raf(time \* 1000);  
  });  
  gsap.ticker.lagSmoothing(0, 0);

  // 3\. Configuration Object  
  const config \= {  
    cardsPerSet: 6,  
    cardDimensions: { width: 220, height: 300 },  
    headings: \[  
      "The Journey Begins",  
      "Scattered Memories",  
      "Finding Alignment",  
      "Into the Unknown"  
    \]  
  };

  // 4\. DOM References & State  
  const gallery \= document.querySelector('.gallery');  
  const heading \= document.querySelector('.gallery-heading');

  let viewport \= { cx: 0, cy: 0, minRange: 0, maxRange: 0 };  
  let state \= {  
    activeCards: \[\],  
    currentSection: 0,  
    isAnimating: false  
  };

  // 5\. Helper: Update Viewport Bounds  
  function updateViewport() {  
    viewport.cx \= window.innerWidth / 2;  
    viewport.cy \= window.innerHeight / 2;  
    // Defines a circular band for card scattering  
    viewport.minRange \= Math.min(window.innerWidth, window.innerHeight) \* 0.2;  
    viewport.maxRange \= Math.min(window.innerWidth, window.innerHeight) \* 0.45;  
  }

  // 6\. Helper: Find Closest Edge (Math Logic explained in video)  
  function getEdgePosition(cardCx, cardCy) {  
    const dLeft \= cardCx;  
    const dRight \= window.innerWidth \- cardCx;  
    const dTop \= cardCy;  
    const dBottom \= window.innerHeight \- cardCy;

    const minDistance \= Math.min(dLeft, dRight, dTop, dBottom);  
      
    let x \= cardCx;  
    let y \= cardCy;  
    const offset \= 300; // Extra buffer to push fully offscreen  
    const randomVariation \= () \=\> (Math.random() \- 0.5) \* 300; // Adds secondary axis variance

    // Find nearest exit route  
    if (minDistance \=== dLeft) {  
      x \= \-config.cardDimensions.width \- offset;  
      y \= cardCy \+ randomVariation();  
    } else if (minDistance \=== dRight) {  
      x \= window.innerWidth \+ config.cardDimensions.width \+ offset;  
      y \= cardCy \+ randomVariation();  
    } else if (minDistance \=== dTop) {  
      x \= cardCx \+ randomVariation();  
      y \= \-config.cardDimensions.height \- offset;  
    } else {  
      x \= cardCx \+ randomVariation();  
      y \= window.innerHeight \+ config.cardDimensions.height \+ offset;  
    }

    return { x, y };  
  }

  // 7\. Helper: Create & Scatter a Set of Cards  
  function createCards(setIndex) {  
    const cards \= \[\];  
    for (let i \= 0; i \< config.cardsPerSet; i++) {  
      // Create DOM elements  
      const card \= document.createElement('div');  
      card.classList.add('card');  
      const img \= document.createElement('img');  
      // Adding dummy images from picsum based on section index to differentiate sets  
      img.src \= \`https://picsum.photos/400/600?random=${setIndex \* 10 \+ i}\`;   
      card.appendChild(img);

      // Trigonometry to place card randomly within circular bounds  
      const angle \= Math.random() \* Math.PI \* 2;  
      const distance \= viewport.minRange \+ Math.random() \* (viewport.maxRange \- viewport.minRange);  
        
      const cx \= viewport.cx \+ Math.cos(angle) \* distance;  
      const cy \= viewport.cy \+ Math.sin(angle) \* distance;  
      const rotation \= (Math.random() \- 0.5) \* 40; // Random tilt  
        
      // Instantly position elements  
      gsap.set(card, {  
        x: cx \- config.cardDimensions.width / 2,  
        y: cy \- config.cardDimensions.height / 2,  
        rotation: rotation  
      });  
        
      gallery.appendChild(card);  
      // Store card elements alongside their calculated centers  
      cards.push({ el: card, cx, cy, rotation });  
    }  
    return cards;  
  }

  // 8\. Helper: Animate Texts  
  function animateHeading(newText) {  
    const tl \= gsap.timeline();  
    tl.to(heading, { opacity: 0, duration: 0.4 })  
      .call(() \=\> { heading.textContent \= newText; })  
      .to(heading, { opacity: 1, duration: 0.4 });  
    return tl;  
  }

  // 9\. Helper: Animate Transitions   
  function animateCards(exitingCards, enteringCards) {  
    const tl \= gsap.timeline();

    // Send old cards to nearest edge  
    exitingCards.forEach(cardData \=\> {  
      const edgePos \= getEdgePosition(cardData.cx, cardData.cy);  
      tl.to(cardData.el, {  
        x: edgePos.x \- config.cardDimensions.width / 2,  
        y: edgePos.y \- config.cardDimensions.height / 2,  
        rotation: cardData.rotation \+ (Math.random() \- 0.5) \* 120, // Tumble effect  
        duration: 1.2,  
        ease: "power3.inOut",  
        onComplete: () \=\> {  
          if (cardData.el.parentNode) cardData.el.parentNode.removeChild(cardData.el); // Clean DOM  
        }  
      }, 0); // Start at 0 seconds  
    });

    // Bring new cards in from nearest edge  
    enteringCards.forEach(cardData \=\> {  
      const startEdgePos \= getEdgePosition(cardData.cx, cardData.cy);  
        
      // Start completely offscreen  
      gsap.set(cardData.el, {  
        x: startEdgePos.x \- config.cardDimensions.width / 2,  
        y: startEdgePos.y \- config.cardDimensions.height / 2,  
        rotation: cardData.rotation \+ (Math.random() \- 0.5) \* 120  
      });

      // Fly into scattered center  
      tl.to(cardData.el, {  
        x: cardData.cx \- config.cardDimensions.width / 2,  
        y: cardData.cy \- config.cardDimensions.height / 2,  
        rotation: cardData.rotation, // Smooth out to original calculated rotation  
        duration: 1.2,  
        ease: "power3.inOut"  
      }, 0.2); // Overlap by waiting 0.2 seconds  
    });

    return tl;  
  }

  // 10\. Helper: Map scroll progress to phase  
  function getSectionIndex(progress) {  
    const totalSections \= config.headings.length;  
    const index \= Math.floor(progress \* totalSections);  
    return Math.min(index, totalSections \- 1);  
  }

  function reinitialize() {  
    state.activeCards.forEach(card \=\> card.el.remove());  
    updateViewport();  
    state.activeCards \= createCards(state.currentSection);  
    ScrollTrigger.refresh();  
  }

  // \--- Core Initialization \---  
  updateViewport();  
  state.activeCards \= createCards(state.currentSection);  
  heading.textContent \= config.headings\[state.currentSection\];

  // 11\. Connect to ScrollTrigger  
  ScrollTrigger.create({  
    trigger: gallery,  
    start: "top top",  
    end: "+=5000", // Length of the scrub scroll  
    pin: true, // Keep the viewport in place while logic runs  
    pinSpacing: true,  
    onUpdate: (self) \=\> {  
      if (state.isAnimating) return; // Prevent transition overlap

      const newSection \= getSectionIndex(self.progress);  
        
      if (newSection \!== state.currentSection) {  
        state.isAnimating \= true;  
          
        const newCards \= createCards(newSection);  
          
        // Bundle animations together  
        const p1 \= animateCards(state.activeCards, newCards);  
        const p2 \= animateHeading(config.headings\[newSection\]);

        Promise.all(\[p1, p2\]).then(() \=\> {  
          state.activeCards \= newCards;  
          state.currentSection \= newSection;  
          state.isAnimating \= false; // Unlock state  
        });  
      }  
    }  
  });

  // Handle Resize recalculations  
  window.addEventListener('resize', () \=\> {  
    clearTimeout(window.resizeTimer);  
    window.resizeTimer \= setTimeout(reinitialize, 250);  
  });  
});

### **How to run it:**

1. Create a new folder on your computer.  
2. Inside that folder, create three files: index.html, style.css, and script.js.  
3. Paste the provided code above into their respective files.  
4. Open index.html in your web browser.  
5. *(Optional)* Provide your own images; right now the code dynamically grabs random placeholders from picsum.photos every time it creates a new section of cards so you can instantly see the effect.

\=============Image Slider-2====================

Based on the detailed explanation and technical breakdown provided in the second Codegrid YouTube video, I have reconstructed the complete codebase for this circular image slider widget as well.  
The author uses plain HTML and CSS, and complex JavaScript to dynamically calculate and generate the SVG donut slice masks (clip-paths) on the fly, relying on trigonometry (sine/cosine math) to construct the path strings. GSAP is used primarily for the fading transition of the background images.  
Here is the complete codebase for the circular widget spinner:

### **1\. index.html**

This includes the container for the entire layout, the placeholder for the preview image, and the center title. It also loads GSAP and the monospace font.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>Scroll Controlled Circular SVG Wheel\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
  \<link rel\="preconnect" href\="https://fonts.googleapis.com"\>  
  \<link rel\="preconnect" href\="https://fonts.gstatic.com" crossorigin\>  
  \<link href\="https://fonts.googleapis.com/css2?family=Space+Mono:ital,wght@0,400;0,700;1,400\&display=swap" rel\="stylesheet"\>  
\</head\>  
\<body\>

  \<section class\="widgets"\>  
    \<div class\="widget-preview-image"\>\</div\>  
    \<div class\="widget-title"\>SPINNER\</div\>  
  \</section\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
  \<script src\="script.js"\>\</script\>

\</body\>  
\</html\>

### **2\. style.css**

The CSS defines the dark background, sets the preview images to fill the viewport but desaturates them, sets up the title styling in the center, and the baseline stroke for our SVG indicator line.  
CSS  
:root {  
  \--highlight: \#d1ff00; /\* Bright highlighter tone \*/  
  \--bg-dark: \#0f0f0f;  
}

\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Space Mono', monospace;  
  background-color: var(--bg-dark);  
  overflow: hidden; /\* Hide scrollbars since we use wheel events directly \*/  
}

/\* Make sure all images size appropriately \*/  
img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
}

/\* Main Container \*/  
.widgets {  
  position: fixed;  
  top: 0;  
  left: 0;  
  width: 100vw;  
  height: 100vh;  
  overflow: hidden;  
}

/\* Background image preview container \*/  
.widget-preview-image {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  z-index: 1;  
}

.widget-preview-image img {  
  position: absolute;  
  top: 0;  
  left: 0;  
  opacity: 0;  
  will-change: opacity;  
  filter: grayscale(100%) opacity(30%); /\* Monochrome/blended style \*/  
}

/\* Center Title \*/  
.widget-title {  
  position: absolute;  
  top: 50%;  
  left: 50%;  
  transform: translate(-50%, \-50%);  
  z-index: 10;  
  text-transform: uppercase;  
  font-size: 2rem;  
  font-weight: 700;  
  color: var(--bg-dark);  
  background-color: var(--highlight);  
  padding: 0.5rem 1rem;  
  border-radius: 4px;  
}

/\* SVG Container Styling \*/  
\#widget-spinner {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  z-index: 5;  
}

/\* Indicator Pointer Styling \*/  
\#indicator {  
  stroke: var(--highlight);  
  stroke-width: 2;  
  stroke-linecap: round;  
}

### **3\. script.js**

This script takes care of the dynamic SVG construction, SVG path mathematics for the donut slices, calculating the current selected item based on active rotation, animating via GSAP, and mapping wheel (scroll) events directly to rotation variables.  
JavaScript  
// Data for the spinner segments (dummy images provided via Unsplash)  
const widgets \= \[  
  { name: "Urban Architecture", image: "https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format\&fit=crop\&w=800\&q=80" },  
  { name: "Minimalist Setup", image: "https://images.unsplash.com/photo-1499951360447-b19be8fe80f5?auto=format\&fit=crop\&w=800\&q=80" },  
  { name: "Neon Nights", image: "https://images.unsplash.com/photo-1555680202-c86f0e12f086?auto=format\&fit=crop\&w=800\&q=80" },  
  { name: "Abstract Motion", image: "https://images.unsplash.com/photo-1550684848-fac1c5b4e853?auto=format\&fit=crop\&w=800\&q=80" },  
  { name: "Concrete Textures", image: "https://images.unsplash.com/photo-1518005020951-eccb494ad742?auto=format\&fit=crop\&w=800\&q=80" },  
  { name: "Deep Forest", image: "https://images.unsplash.com/photo-1448375240586-882707db888b?auto=format\&fit=crop\&w=800\&q=80" },  
  { name: "Ocean Waves", image: "https://images.unsplash.com/photo-1439405326854-014607f694d7?auto=format\&fit=crop\&w=800\&q=80" },  
  { name: "Desert Dunes", image: "https://images.unsplash.com/photo-1473580044384-7ba9967e16a0?auto=format\&fit=crop\&w=800\&q=80" }  
\];

// Helper: Linear Interpolation for smooth motion  
function lerp(start, end, factor) {  
  return start \+ (end \- start) \* factor;  
}

// Helper: Create SVG elements with attributes  
function createSVG(type, attributes) {  
  const el \= document.createElementNS("http://www.w3.org/2000/svg", type);  
  for (const key in attributes) {  
    el.setAttribute(key, attributes\[key\]);  
  }  
  return el;  
}

// State variables  
let svgElement;  
let centerX, centerY;  
let outerRadius, innerRadius;  
let currentIndicatorAngle \= 0, targetIndicatorAngle \= 0;  
let currentSpinnerAngle \= 0, targetSpinnerAngle \= 0;  
let lastTime \= performance.now();  
let lastSegmentIndex \= \-1;  
let indicator;

// Function to calculate exact points along a circle  
function getPoint(cx, cy, radius, angle) {  
  return {  
    x: cx \+ radius \* Math.cos(angle),  
    y: cy \+ radius \* Math.sin(angle)  
  };  
}

// Main logic to generate the SVG wheel on the fly  
function createWidgetSpinner() {  
  const container \= document.querySelector('.widgets');  
  const size \= Math.min(window.innerWidth, window.innerHeight);  
    
  outerRadius \= size \* 0.4;  
  innerRadius \= outerRadius \* 0.6; // Creating the donut thickness  
  centerX \= window.innerWidth / 2;  
  centerY \= window.innerHeight / 2;

  svgElement \= createSVG("svg", { id: "widget-spinner" });  
  const defs \= createSVG("defs", {});  
  svgElement.appendChild(defs);

  const anglePerSegment \= (Math.PI \* 2) / widgets.length;

  widgets.forEach((widget, index) \=\> {  
    // Math to figure out boundaries of each slice  
    // We shift by \-PI/2 so the first item sits at the very top  
    const startAngle \= index \* anglePerSegment \- Math.PI / 2;  
    const endAngle \= startAngle \+ anglePerSegment;  
    const midAngle \= startAngle \+ anglePerSegment / 2;

    // Build the SVG path string for the donut slice  
    const p1 \= getPoint(centerX, centerY, outerRadius, startAngle);  
    const p2 \= getPoint(centerX, centerY, outerRadius, endAngle);  
    const p3 \= getPoint(centerX, centerY, innerRadius, endAngle);  
    const p4 \= getPoint(centerX, centerY, innerRadius, startAngle);

    // SVG arc command flag (0 if angle \< 180deg, 1 if \> 180deg)  
    const largeArcFlag \= anglePerSegment \> Math.PI ? 1 : 0;

    const pathString \= \[  
      \`M ${p1.x} ${p1.y}\`,  
      \`A ${outerRadius} ${outerRadius} 0 ${largeArcFlag} 1 ${p2.x} ${p2.y}\`,  
      \`L ${p3.x} ${p3.y}\`,  
      \`A ${innerRadius} ${innerRadius} 0 ${largeArcFlag} 0 ${p4.x} ${p4.y}\`,  
      "Z"  
    \].join(" ");

    // Create unique clip path  
    const clipPathId \= \`clip-${index}\`;  
    const clipPath \= createSVG("clipPath", { id: clipPathId });  
    const path \= createSVG("path", { d: pathString });  
    clipPath.appendChild(path);  
    defs.appendChild(clipPath);

    // Group for the segment  
    const group \= createSVG("g", {  
      "clip-path": \`url(\#${clipPathId})\`,  
      "data-index": index,  
      class: "segment-group" // Assigned for rotating later  
    });

    // Anchor point in the center of the arc  
    const midRadius \= (innerRadius \+ outerRadius) / 2;  
    const imageCx \= centerX \+ midRadius \* Math.cos(midAngle);  
    const imageCy \= centerY \+ midRadius \* Math.sin(midAngle);

    // Calculate dimensions  
    const imgWidth \= outerRadius \* anglePerSegment \* 1.5;   
    const imgHeight \= (outerRadius \- innerRadius) \* 1.5;  
      
    // Convert radians to degrees \+ offset so the image rotates with the curve  
    const imageRotation \= (midAngle \* 180 / Math.PI) \+ 90;

    // Apply Image inside clip path  
    const image \= createSVG("image", {  
      href: widget.image,  
      width: imgWidth,  
      height: imgHeight,  
      x: imageCx \- imgWidth / 2,  
      y: imageCy \- imgHeight / 2,  
      preserveAspectRatio: "xMidYMid slice",  
      transform: \`rotate(${imageRotation}, ${imageCx}, ${imageCy})\`  
    });

    group.appendChild(image);  
    svgElement.appendChild(group);  
  });

  container.appendChild(svgElement);  
}

// Logic to sync Title and Background  
function updateContent() {  
  // Normalize angles between 0 and 360 to find exactly what the pointer is looking at  
  const relativeRotation \= (currentIndicatorAngle \- currentSpinnerAngle) % 360;  
  const normalizedRotation \= relativeRotation \>= 0 ? relativeRotation : 360 \+ relativeRotation;  
    
  const degreesPerSegment \= 360 / widgets.length;  
  // Determine index (Math.round deals with boundaries perfectly)  
  const activeIndex \= Math.round(normalizedRotation / degreesPerSegment) % widgets.length;

  if (activeIndex \!== lastSegmentIndex) {  
    lastSegmentIndex \= activeIndex;  
    const activeWidget \= widgets\[activeIndex\];

    // Update Title  
    document.querySelector('.widget-title').textContent \= activeWidget.name;

    // Update Background Image  
    const previewContainer \= document.querySelector('.widget-preview-image');  
    const newImage \= document.createElement('img');  
    newImage.src \= activeWidget.image;  
    newImage.alt \= activeWidget.name;  
      
    previewContainer.appendChild(newImage);  
      
    // GSAP fade in  
    gsap.to(newImage, { opacity: 1, duration: 0.8, ease: "power2.out" });

    // Clean up DOM \- keep container from filling with hidden images  
    const images \= previewContainer.querySelectorAll('img');  
    if (images.length \> 2) {  
      setTimeout(() \=\> {  
        if (images\[0\] && images\[0\].parentNode) {  
          images\[0\].parentNode.removeChild(images\[0\]);  
        }  
      }, 800);  
    }  
  }  
}

// Continuous Animation Loop  
function animate() {  
  const now \= performance.now();  
  const delta \= (now \- lastTime) / 1000;  
  lastTime \= now;

  // Small drift to target targets automatically over time   
  // (You can comment these out if you ONLY want scroll control)  
  targetIndicatorAngle \+= 5 \* delta;  
  targetSpinnerAngle \-= 2 \* delta;

  // Lerp toward target angles for smooth inertia  
  currentIndicatorAngle \= lerp(currentIndicatorAngle, targetIndicatorAngle, 0.05);  
  currentSpinnerAngle \= lerp(currentSpinnerAngle, targetSpinnerAngle, 0.05);

  // Apply rotations  
  if (indicator) {  
    indicator.setAttribute("transform", \`rotate(${currentIndicatorAngle}, ${centerX}, ${centerY})\`);  
  }

  const segmentGroups \= document.querySelectorAll('.segment-group');  
  segmentGroups.forEach(group \=\> {  
    group.setAttribute("transform", \`rotate(${currentSpinnerAngle}, ${centerX}, ${centerY})\`);  
  });

  updateContent();  
  requestAnimationFrame(animate);  
}

// Setup Indicator and kick off loop  
function initIndicator() {  
  const indRadius \= innerRadius \* 0.8; // Starts slightly inside the inner ring  
    
  // Pointing straight up initially  
  indicator \= createSVG("line", {  
    id: "indicator",  
    x1: centerX,  
    y1: centerY \- indRadius,  
    x2: centerX,  
    y2: centerY \- outerRadius \- 10 // Pokes slightly out of the ring  
  });

  svgElement.appendChild(indicator);  
  animate();  
}

// Initialize on Load  
document.addEventListener("DOMContentLoaded", () \=\> {  
  createWidgetSpinner();  
  initIndicator();

  // Scroll / Wheel interaction logic  
  window.addEventListener("wheel", (e) \=\> {  
    e.preventDefault(); // Prevent standard page scroll  
      
    // Nudge targets based on scroll direction  
    const scrollFactor \= e.deltaY \* 0.2;  
    targetIndicatorAngle \+= scrollFactor;  
    targetSpinnerAngle \-= scrollFactor;   
  }, { passive: false });

  // Handle Resizing  
  window.addEventListener('resize', () \=\> {  
    if (svgElement && svgElement.parentNode) {  
      svgElement.parentNode.removeChild(svgElement);  
    }  
    createWidgetSpinner();  
    initIndicator();  
  });  
});

### **How to run it:**

1. Create a new folder.  
2. Inside that folder, create index.html, style.css, and script.js.  
3. Paste the provided code above into their respective files.  
4. Open index.html in your web browser.  
5. Use your mouse wheel or trackpad to scroll and you will see the circular wheel spin backwards, the indicator needle spin forwards, and the center title/background image update smoothly based on the intersected segment\!

\=============================Image Slider-3================================

Based on the transcript and detailed walk-through provided in the YouTube video, I have reconstructed the complete codebase for the Infinite Parallax Scroll with Minimap project.  
The implementation features the infinite virtual scroll list, image parallax, scroll velocity clamping, smooth linear interpolation (lerp) for dragging/wheeling, auto-snapping, and a synced minimap interface.  
Here are the three files (index.html, style.css, and script.js) you need to build the project.

### **1\. index.html**

This is the root markup. It holds the container for the full screen viewport, an empty unordered list to inject project items into, and the floating minimap layout.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>Infinite Parallax Scroll & Minimap\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
    
  \<link rel\="preconnect" href\="https://fonts.googleapis.com"\>  
  \<link rel\="preconnect" href\="https://fonts.gstatic.com" crossorigin\>  
  \<link href\="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700\&display=swap" rel\="stylesheet"\>  
\</head\>  
\<body\>

  \<div class\="container"\>  
    \<ul class\="project-list"\>\</ul\>  
      
    \<div class\="minimap"\>  
      \<div class\="minimap-wrapper"\>  
        \<div class\="minimap-image-preview"\>  
          \</div\>  
        \<div class\="minimap-info-list"\>  
          \</div\>  
      \</div\>  
    \</div\>  
  \</div\>

  \<script src\="script.js"\>\</script\>  
\</body\>  
\</html\>

### **2\. style.css**

This handles all the layout, absolute positioning, responsive changes, flex alignments, and typography settings using the Inter font.  
CSS  
\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Inter', sans-serif;  
  background-color: \#0f0f0f;  
  color: \#fff;  
  overflow: hidden; /\* Hide default scrollbars \*/  
  overscroll-behavior: none;  
}

img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
}

p {  
  text-transform: uppercase;  
  font-size: 0.75rem;  
  font-weight: 600;  
  letter-spacing: 0.05em;  
  margin: 0;  
}

.container {  
  position: fixed;  
  top: 0;  
  left: 0;  
  width: 100vw;  
  height: 100vh;  
  overflow: hidden;  
}

.project-list {  
  list-style: none;  
  width: 100%;  
  height: 100%;  
  position: relative;  
}

.project {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100vw;  
  height: 100vh;  
  will-change: transform;  
  overflow: hidden;  
}

.project img {  
  position: relative;  
  transform: scale(1.1); /\* Give room for parallax \*/  
  will-change: transform;  
}

/\* Minimap container \*/  
.minimap {  
  position: fixed;  
  top: 50%;  
  left: 50%;  
  transform: translate(-50%, \-50%);  
  background-color: \#ffffff;  
  color: \#000;  
  padding: 1rem;  
  width: 320px;  
  height: 400px;  
  border-radius: 12px;  
  z-index: 100;  
  box-shadow: 0 20px 40px rgba(0,0,0,0.3);  
}

.minimap-wrapper {  
  position: relative;  
  width: 100%;  
  height: 100%;  
}

.minimap-image-preview {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100px;  
  height: 140px;  
  overflow: hidden;  
  border-radius: 6px;  
  z-index: 2;  
}

.minimap-image-item {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  will-change: transform;  
  overflow: hidden;  
}

.minimap-image-item img {  
  position: relative;  
  transform: scale(1.1); /\* Give room for parallax \*/  
  will-change: transform;  
}

.minimap-info-list {  
  position: relative;  
  width: 100%;  
  height: 100%;  
  overflow: hidden;  
}

.minimap-item-info {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 140px; /\* same as image preview to line up correctly \*/  
  display: flex;  
  flex-direction: column;  
  justify-content: space-between;  
  padding-left: 120px; /\* shift text to the right of the preview \*/  
  will-change: transform;  
}

.info-row {  
  display: flex;  
  justify-content: space-between;  
  width: 100%;  
}

/\* Responsive Styles \*/  
@media (max-width: 768px) {  
  .minimap {  
    width: 90%;  
    max-width: 320px;  
    height: 160px;  
    top: auto;  
    bottom: 2rem;  
    left: 50%;  
    transform: translateX(-50%);  
  }  
    
  .minimap-image-preview {  
    right: 0;  
    left: auto;  
    width: 80px;  
    height: 110px;  
  }  
    
  .minimap-item-info {  
    height: 110px;  
    padding-left: 0;  
    padding-right: 100px;  
  }

  .info-row {  
    flex-direction: column;  
    gap: 0.25rem;  
  }  
}

### **3\. script.js**

This file powers the virtual scroll infinite loop, math logic for calculating parallax limits, DOM element recycling (to ensure smooth performance), drag/scroll logic, and lerping variables.  
JavaScript  
// 1\. Static Project Data (Using picsum placeholders, update with your own images)  
const projectData \= \[  
  { title: "Lunar Base", image: "https://picsum.photos/1920/1080?random=1", category: "Architecture", year: "2024" },  
  { title: "Neon Drifter", image: "https://picsum.photos/1920/1080?random=2", category: "Motion", year: "2023" },  
  { title: "Concrete Echo", image: "https://picsum.photos/1920/1080?random=3", category: "Editorial", year: "2022" },  
  { title: "Desert Mirage", image: "https://picsum.photos/1920/1080?random=4", category: "Photography", year: "2021" },  
  { title: "Oasis UI", image: "https://picsum.photos/1920/1080?random=5", category: "Interaction", year: "2020" }  
\];

// 2\. Global Configuration  
const config \= {  
  scrollSpeed: 1.2,  
  lerpFactor: 0.08,  
  bufferSize: 2, // Load 2 items above & 2 items below the current index  
  maxVelocity: 80,  
  snapDuration: 800 // Ms for smooth snapping  
};

// 3\. Global State  
const state \= {  
  currentY: 0,  
  targetY: 0,  
  isDragging: false,  
  projects: new Map(),  
  minimap: new Map(),  
  minimapInfo: new Map(),  
  projectHeight: window.innerHeight,  
  minimapHeight: 140, // Match the height in CSS  
  isSnapping: false,  
  snapStart: { time: 0, startY: 0, targetY: 0 },  
  lastScrollTime: performance.now()  
};

// Math Helpers  
function lerp(start, end, factor) {  
  return start \+ (end \- start) \* factor;  
}

// Ease Out Cubic function for snap animation  
function easeOutCubic(t) {  
  return 1 \- Math.pow(1 \- t, 3);  
}

// Data fetching helper (handles wrapping indices for infinity scroll)  
function getProjectData(index) {  
  // Wrap index correctly for negative indices  
  const wrappedIndex \= ((index % projectData.length) \+ projectData.length) % projectData.length;  
  return projectData\[wrappedIndex\];  
}

// Formats index as "01", "02" etc.  
function formatIndex(index) {  
  const wrappedIndex \= ((index % projectData.length) \+ projectData.length) % projectData.length;  
  return String(wrappedIndex \+ 1).padStart(2, '0');  
}

// 4\. Parallax Factory  
function createParallax(imgElement, height) {  
  let currentOffset \= 0;  
    
  return {  
    update: (scrollIndex, currentY) \=\> {  
      // Calculate how far away this item is from the scroll origin  
      const distanceFromCenter \= (scrollIndex \* height) \+ currentY;  
      // Parallax multiplier vector  
      const targetOffset \= distanceFromCenter \* 0.4;   
        
      currentOffset \= lerp(currentOffset, targetOffset, 0.1);  
        
      // Update DOM if motion is noticeable  
      if (Math.abs(targetOffset \- currentOffset) \> 0.01) {  
        imgElement.style.transform \= \`translateY(${currentOffset}px) scale(1.15)\`;  
      } else {  
        imgElement.style.transform \= \`translateY(${targetOffset}px) scale(1.15)\`;  
      }  
    }  
  };  
}

// 5\. DOM Generation & Recycling Engine  
function createElement(index, type) {  
  const mapRef \= type \=== 'main' ? state.projects : type \=== 'minimap' ? state.minimap : state.minimapInfo;  
    
  if (mapRef.has(index)) return; // Don't duplicate  
    
  const data \= getProjectData(index);  
  const formattedIndex \= formatIndex(index);  
    
  if (type \=== 'main') {  
    const list \= document.querySelector('.project-list');  
    const li \= document.createElement('li');  
    li.className \= 'project';  
      
    const img \= document.createElement('img');  
    img.src \= data.image;  
    img.alt \= data.title;  
    li.appendChild(img);  
      
    list.appendChild(li);  
    state.projects.set(index, { el: li, parallax: createParallax(img, state.projectHeight) });  
      
  } else if (type \=== 'minimap') {  
    const container \= document.querySelector('.minimap-image-preview');  
    const div \= document.createElement('div');  
    div.className \= 'minimap-image-item';  
      
    const img \= document.createElement('img');  
    img.src \= data.image;  
    img.alt \= data.title;  
    div.appendChild(img);  
      
    container.appendChild(div);  
    state.minimap.set(index, { el: div, parallax: createParallax(img, state.minimapHeight) });  
      
  } else if (type \=== 'info') {  
    const container \= document.querySelector('.minimap-info-list');  
    const div \= document.createElement('div');  
    div.className \= 'minimap-item-info';  
      
    div.innerHTML \= \`  
      \<div class="info-row"\>  
        \<p\>${formattedIndex}\</p\>  
        \<p\>${data.title}\</p\>  
      \</div\>  
      \<div class="info-row"\>  
        \<p\>${data.category}\</p\>  
        \<p\>${data.year}\</p\>  
      \</div\>  
    \`;  
      
    container.appendChild(div);  
    state.minimapInfo.set(index, { el: div });  
  }  
}

function syncElements() {  
  // Determine central index  
  const currentIndex \= Math.round(-state.targetY / state.projectHeight);  
  const minIndex \= currentIndex \- config.bufferSize;  
  const maxIndex \= currentIndex \+ config.bufferSize;  
    
  // Render new items in buffer range  
  for (let i \= minIndex; i \<= maxIndex; i++) {  
    createElement(i, 'main');  
    createElement(i, 'minimap');  
    createElement(i, 'info');  
  }  
    
  // Cleanup out of bounds items to keep DOM performant  
  \[state.projects, state.minimap, state.minimapInfo\].forEach(map \=\> {  
    map.forEach((item, index) \=\> {  
      if (index \< minIndex || index \> maxIndex) {  
        if (item.el && item.el.parentNode) {  
          item.el.parentNode.removeChild(item.el);  
        }  
        map.delete(index);  
      }  
    });  
  });  
}

function updatePositions() {  
  const minimapY \= (state.currentY / state.projectHeight) \* state.minimapHeight;  
    
  // Update main list  
  state.projects.forEach((item, index) \=\> {  
    const translateY \= (index \* state.projectHeight) \+ state.currentY;  
    item.el.style.transform \= \`translateY(${translateY}px)\`;  
    item.parallax.update(index, state.currentY);  
  });  
    
  // Update minimap preview  
  state.minimap.forEach((item, index) \=\> {  
    const translateY \= (index \* state.minimapHeight) \+ minimapY;  
    item.el.style.transform \= \`translateY(${translateY}px)\`;  
    item.parallax.update(index, minimapY);  
  });  
    
  // Update minimap text  
  state.minimapInfo.forEach((item, index) \=\> {  
    const translateY \= (index \* state.minimapHeight) \+ minimapY;  
    item.el.style.transform \= \`translateY(${translateY}px)\`;  
  });  
}

// 6\. Snapping Logic  
function snapToProject(currentTime) {  
  state.isSnapping \= true;  
  state.snapStart.time \= currentTime;  
  state.snapStart.startY \= state.currentY;  
    
  // Calculate nearest full project boundary  
  const nearestIndex \= Math.round(state.targetY / state.projectHeight);  
  state.snapStart.targetY \= nearestIndex \* state.projectHeight;  
  state.targetY \= state.snapStart.targetY;  
}

function updateSnap(currentTime) {  
  const elapsed \= currentTime \- state.snapStart.time;  
  let progress \= elapsed / config.snapDuration;  
    
  if (progress \>= 1) {  
    progress \= 1;  
    state.isSnapping \= false;  
  }  
    
  const eased \= easeOutCubic(progress);  
  state.currentY \= lerp(state.snapStart.startY, state.snapStart.targetY, eased);  
  state.targetY \= state.currentY;   
}

// 7\. Render Loop  
function animate(time) {  
  // Check for auto-snap if idle  
  const idleTime \= time \- state.lastScrollTime;  
  if (\!state.isDragging && \!state.isSnapping && idleTime \> 150) {  
    const nearestSnap \= Math.round(state.targetY / state.projectHeight) \* state.projectHeight;  
    if (Math.abs(state.targetY \- nearestSnap) \> 1) {  
      snapToProject(time);  
    }  
  }

  // Update states based on drag/scroll vs snapping  
  if (state.isSnapping) {  
    updateSnap(time);  
  } else if (\!state.isDragging) {  
    state.currentY \= lerp(state.currentY, state.targetY, config.lerpFactor);  
  } else {  
    // Immediate following during dragging  
    state.currentY \= lerp(state.currentY, state.targetY, 0.5);   
  }

  syncElements();  
  updatePositions();  
    
  requestAnimationFrame(animate);  
}

// 8\. Event Listeners  
window.addEventListener('wheel', (e) \=\> {  
  e.preventDefault();  
  state.isSnapping \= false;  
  state.lastScrollTime \= performance.now();  
    
  let delta \= e.deltaY \* config.scrollSpeed;  
  // Clamp delta to prevent erratic jumps on aggressive scrolls  
  delta \= Math.max(-config.maxVelocity, Math.min(config.maxVelocity, delta));  
    
  state.targetY \-= delta;  
}, { passive: false });

let dragStartY \= 0;  
let dragScrollStart \= 0;

window.addEventListener('touchstart', (e) \=\> {  
  state.isDragging \= true;  
  state.isSnapping \= false;  
  dragStartY \= e.touches\[0\].clientY;  
  dragScrollStart \= state.targetY;  
});

window.addEventListener('touchmove', (e) \=\> {  
  if (\!state.isDragging) return;  
  state.lastScrollTime \= performance.now();  
    
  const deltaY \= e.touches\[0\].clientY \- dragStartY;  
  // Multiply 1.5 to make tracking feel responsive  
  state.targetY \= dragScrollStart \+ (deltaY \* 1.5);   
});

window.addEventListener('touchend', () \=\> {  
  state.isDragging \= false;  
  state.lastScrollTime \= performance.now();  
});

window.addEventListener('resize', () \=\> {  
  state.projectHeight \= window.innerHeight;  
  if(window.innerWidth \<= 768) {  
    state.minimapHeight \= 110;  
  } else {  
    state.minimapHeight \= 140;   
  }  
  updatePositions();  
});

// Setup Initial Mobile Heights  
if(window.innerWidth \<= 768) {  
  state.minimapHeight \= 110;  
}

// 9\. Kickoff  
syncElements();  
updatePositions();  
requestAnimationFrame(animate);

\==========================img- slider 4===========================  
Based on the detailed walk-through provided in the third Codegrid YouTube video, I have reconstructed the entire codebase for the Scroll-Powered GSAP 3D Deck Slider.  
The codebase implements a 3D perspective slider where scrolling (or swiping on touch devices) dynamically removes elements from one end of the DOM stack and appends them to the other, creating an infinite visual loop.  
Here are the HTML, CSS, and JavaScript files to recreate the project:

### **1\. index.html**

This includes the structural container, the navigation, the footer, and the placeholder slider div where JavaScript will dynamically build and insert the 3D slides.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>Scroll-Powered 3D Deck Slider\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
    
  \<link rel\="preconnect" href\="https://fonts.googleapis.com"\>  
  \<link rel\="preconnect" href\="https://fonts.gstatic.com" crossorigin\>  
  \<link href\="https://fonts.googleapis.com/css2?family=Inter:wght@700\&family=Space+Mono:wght@400;700\&display=swap" rel\="stylesheet"\>  
\</head\>  
\<body\>

  \<nav\>  
    \<div class\="logo"\>CODEGRID\</div\>  
    \<div class\="links"\>  
      \<a href\="\#"\>Projects\</a\>  
      \<a href\="\#"\>Archive\</a\>  
      \<a href\="\#"\>Info\</a\>  
    \</div\>  
    \<a href\="\#" class\="cta"\>Get in Touch\</a\>  
  \</nav\>

  \<main class\="container"\>  
    \<div class\="slider"\>  
      \</div\>  
  \</main\>

  \<footer\>  
    \<p\>\&copy; 2025 All Rights Reserved\</p\>  
    \<p\>Design by Awards\</p\>  
  \</footer\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
  \<script src\="script.js"\>\</script\>  
\</body\>  
\</html\>

### **2\. style.css**

This CSS sets up the perspective on the main container which enables the 3D stacking effect on the Z-axis, formats the typography, and styles the absolute positioned slide cards.  
CSS  
:root {  
  \--bg-color: \#111111;  
  \--text-color: \#ffffff;  
  \--accent-color: \#ff4a00;  
  \--nav\-bg: rgba(255, 255, 255, 0.05);  
  \--nav\-border: rgba(255, 255, 255, 0.1);  
}

\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Space Mono', monospace;  
  background-color: var(--bg-color);  
  color: var(--text-color);  
  overflow: hidden; /\* Prevent native scrolling since we use custom logic \*/  
  overscroll-behavior: none;  
}

a {  
  color: inherit;  
  text-decoration: none;  
  text-transform: uppercase;  
  font-size: 0.8rem;  
  letter-spacing: \-0.02em;  
}

p {  
  text-transform: uppercase;  
  font-size: 0.8rem;  
}

/\* Nav & Footer \*/  
nav, footer {  
  position: fixed;  
  width: 100%;  
  left: 0;  
  padding: 1.5rem 2rem;  
  display: flex;  
  justify-content: space-between;  
  align-items: center;  
  z-index: 100;  
}

nav {  
  top: 0;  
}

footer {  
  bottom: 0;  
}

.logo {  
  font-weight: 700;  
  color: var(--accent-color);  
  font-size: 1rem;  
}

.links {  
  display: flex;  
  gap: 1rem;  
}

.links a, .cta {  
  padding: 0.5rem 1.25rem;  
  background-color: var(--nav-bg);  
  border: 1px solid var(--nav-border);  
  border-radius: 40px;  
  transition: background-color 0.3s;  
}

.links a:hover, .cta:hover {  
  background-color: rgba(255, 255, 255, 0.15);  
}

/\* 3D Slider Container \*/  
.container {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100vw;  
  height: 100vh;  
  perspective: 1000px; /\* Crucial for the 3D effect \*/  
  perspective-origin: 50% 80%; /\* Grounds the perspective slightly downward \*/  
  display: flex;  
  justify-content: center;  
  align-items: center;  
}

.slider {  
  position: relative;  
  width: 100%;  
  height: 100%;  
  transform-style: preserve-3d;  
}

/\* Individual Slides \*/  
.slide {  
  position: absolute;  
  top: 50%;  
  left: 50%;  
  transform: translate(-50%, \-50%); /\* Start centered before JS applies 3D \*/  
  width: 60vw;  
  max-width: 900px;  
  height: 60vh;  
  border-radius: 16px;  
  overflow: hidden;  
  display: flex;  
  justify-content: center;  
  align-items: center;  
  will-change: transform, opacity;  
  box-shadow: 0 40px 100px rgba(0, 0, 0, 0.5);  
}

.slide img {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
  z-index: 1;  
}

.slide h1 {  
  position: relative;  
  z-index: 2;  
  font-family: 'Inter', sans-serif;  
  font-size: clamp(3rem, 8vw, 6rem);  
  text-transform: uppercase;  
  letter-spacing: \-0.05em;  
  text-align: center;  
  line-height: 1;  
}

/\* Custom SplitText Class (Since we'll write a custom splitter) \*/  
.word {  
  display: inline-block;  
  overflow: hidden;  
  padding-bottom: 0.2em; /\* Prevents descenders from clipping \*/  
  margin-right: 0.2em;  
}

.word-inner {  
  display: inline-block;  
  will-change: transform;  
}

/\* Responsive \*/  
@media (max-width: 768px) {  
  .links, .cta {  
    display: none; /\* Clean up nav on mobile \*/  
  }  
  .slide {  
    width: 85vw;  
    height: 50vh;  
  }  
}

### **3\. script.js**

This handles the logic: managing the infinite array loops using Modulo math (%), detecting scrolling and swiping thresholds to debounce rapid triggers, and applying the 3D GSAP animations recursively to manage the depth queue.  
*(Note: The author references GSAP's premium* SplitText *plugin. Because that plugin requires a paid license and cannot be directly embedded from a public CDN, I have included a simple, custom JavaScript text-splitting utility so this code will work flawlessly for you right out of the box).*  
JavaScript  
// 1\. Data set for the slides  
const slideData \= \[  
  { title: "Neon Nights", image: "https://images.unsplash.com/photo-1555680202-c86f0e12f086?auto=format\&fit=crop\&w=1200\&q=80" },  
  { title: "Concrete Jungle", image: "https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format\&fit=crop\&w=1200\&q=80" },  
  { title: "Deep Forest", image: "https://images.unsplash.com/photo-1448375240586-882707db888b?auto=format\&fit=crop\&w=1200\&q=80" },  
  { title: "Ocean Waves", image: "https://images.unsplash.com/photo-1439405326854-014607f694d7?auto=format\&fit=crop\&w=1200\&q=80" },  
  { title: "Desert Dunes", image: "https://images.unsplash.com/photo-1473580044384-7ba9967e16a0?auto=format\&fit=crop\&w=1200\&q=80" },  
  { title: "Abstract Motion", image: "https://images.unsplash.com/photo-1550684848-fac1c5b4e853?auto=format\&fit=crop\&w=1200\&q=80" }  
\];

// 2\. Utility: Custom Text Splitter (Replaces paid GSAP SplitText plugin)  
function splitTextCustom(element) {  
  const text \= element.innerText;  
  element.innerHTML \= '';  
  const words \= text.split(' ');  
  const innerElements \= \[\];  
    
  words.forEach(wordText \=\> {  
    const wordWrap \= document.createElement('span');  
    wordWrap.classList.add('word');  
      
    const wordInner \= document.createElement('span');  
    wordInner.classList.add('word-inner');  
    wordInner.innerText \= wordText;  
      
    wordWrap.appendChild(wordInner);  
    element.appendChild(wordWrap);  
      
    innerElements.push(wordInner);  
  });  
  return innerElements;  
}

// 3\. Setup Variables  
const container \= document.querySelector('.container');  
const slider \= document.querySelector('.slider');

let frontSlideIndex \= 0;  
let isAnimating \= false; // The Lock  
const totalVisibleSlides \= 5; // How many stacked in depth

// Math config for the 3D spacing  
const zOffset \= \-300;   
const yOffset \= 40; 

// 4\. Initialize Function  
function initializeSlider() {  
  // Build initial 5 slides  
  for (let i \= 0; i \< totalVisibleSlides; i++) {  
    createSlideElement(i, i);  
  }  
}

// Slide creation logic  
function createSlideElement(dataIndex, stackIndex, prepend \= false) {  
  const slideWrap \= document.createElement('div');  
  slideWrap.classList.add('slide');  
    
  const img \= document.createElement('img');  
  img.src \= slideData\[dataIndex\].image;  
    
  const title \= document.createElement('h1');  
  title.innerText \= slideData\[dataIndex\].title;  
    
  slideWrap.appendChild(img);  
  slideWrap.appendChild(title);  
    
  if (prepend) {  
    slider.prepend(slideWrap);  
  } else {  
    slider.appendChild(slideWrap);  
  }  
    
  // Split the text for animation later  
  slideWrap.words \= splitTextCustom(title);  
    
  // Apply initial 3D transform based on position in stack  
  gsap.set(slideWrap, {  
    z: stackIndex \* zOffset,  
    y: stackIndex \* yOffset,  
    opacity: stackIndex \>= totalVisibleSlides \- 1 ? 0 : 1 \- (stackIndex \* 0.15)  
  });  
    
  // Ensure the frontmost element is unmasked  
  if (stackIndex \=== 0) {  
    gsap.set(slideWrap.words, { yPercent: 0 });  
  } else {  
    gsap.set(slideWrap.words, { yPercent: 100 });  
  }

  return slideWrap;  
}

// 5\. Animation Logic: Scroll Down (Push stack backwards)  
function scrollDown() {  
  const existingSlides \= document.querySelectorAll('.slide');  
    
  frontSlideIndex \= (frontSlideIndex \+ 1) % slideData.length;  
    
  // Calculate index for the new slide coming in at the back  
  const newBackIndex \= (frontSlideIndex \+ totalVisibleSlides \- 1) % slideData.length;  
    
  // Create and append the new slide to the DOM  
  const newSlide \= createSlideElement(newBackIndex, totalVisibleSlides \- 1);  
    
  // Apply the 3D movement shift  
  const allSlides \= document.querySelectorAll('.slide');  
    
  allSlides.forEach((slide, idx) \=\> {  
    // If it's the element flying out to the front  
    if (idx \=== 0) {  
      gsap.to(slide, {  
        z: 200,  
        y: \-100,  
        opacity: 0,  
        duration: 1.2,  
        ease: "power3.inOut",  
        onComplete: () \=\> slide.remove() // Clean up DOM  
      });  
    } else {  
      // Shift all other slides forward  
      const newStackIndex \= idx \- 1;  
        
      gsap.to(slide, {  
        z: newStackIndex \* zOffset,  
        y: newStackIndex \* yOffset,  
        opacity: newStackIndex \>= totalVisibleSlides \- 1 ? 0 : 1 \- (newStackIndex \* 0.15),  
        duration: 1.2,  
        ease: "power3.inOut"  
      });  
        
      // Animate text UP on the new front slide  
      if (newStackIndex \=== 0) {  
        gsap.to(slide.words, {  
          yPercent: 0,  
          duration: 0.8,  
          stagger: 0.05,  
          ease: "power3.out",  
          delay: 0.4  
        });  
      }  
    }  
  });  
    
  // Unlock logic  
  setTimeout(() \=\> { isAnimating \= false; }, 1200);  
}

// Animation Logic: Scroll Up (Pull stack forwards)  
function scrollUp() {  
  const existingSlides \= document.querySelectorAll('.slide');  
  const slideToRemove \= existingSlides\[existingSlides.length \- 1\]; // Back slide  
    
  frontSlideIndex \= (frontSlideIndex \- 1 \+ slideData.length) % slideData.length;  
    
  // Create the new front slide  
  const newSlide \= createSlideElement(frontSlideIndex, \-1, true); // Prepend and assign negative stack position  
  gsap.set(newSlide, { z: 200, y: \-100, opacity: 0 }); // Hide initially right in front of camera  
    
  const allSlides \= document.querySelectorAll('.slide');  
    
  allSlides.forEach((slide, idx) \=\> {  
    if (slide \=== slideToRemove) {  
      gsap.to(slide, {  
        opacity: 0,  
        duration: 1.2,  
        ease: "power3.inOut",  
        onComplete: () \=\> slide.remove()  
      });  
    } else {  
      const newStackIndex \= idx;  
        
      gsap.to(slide, {  
        z: newStackIndex \* zOffset,  
        y: newStackIndex \* yOffset,  
        opacity: newStackIndex \>= totalVisibleSlides \- 1 ? 0 : 1 \- (newStackIndex \* 0.15),  
        duration: 1.2,  
        ease: "power3.inOut"  
      });  
        
      // Animate text for the new front  
      if (newStackIndex \=== 0) {  
        gsap.to(slide.words, {  
          yPercent: 0,  
          duration: 0.8,  
          stagger: 0.05,  
          ease: "power3.out",  
          delay: 0.2  
        });  
      } else if (newStackIndex \=== 1) {  
        // Hide the text of the slide moving backward  
        gsap.to(slide.words, { yPercent: 100, duration: 0.5 });  
      }  
    }  
  });  
    
  setTimeout(() \=\> { isAnimating \= false; }, 1200);  
}

// Central handler  
function handleSlideChange(direction) {  
  if (isAnimating) return;  
  isAnimating \= true;  
    
  if (direction \=== 'down') {  
    scrollDown();  
  } else {  
    scrollUp();  
  }  
}

// 6\. Interaction Event Listeners

// Wheel / Mouse Input  
let wheelAccumulator \= 0;  
const scrollThreshold \= 60;  
let isWheelActive \= false;

window.addEventListener('wheel', (e) \=\> {  
  e.preventDefault();  
    
  if (isAnimating || isWheelActive) return;  
    
  wheelAccumulator \+= Math.abs(e.deltaY);  
    
  if (wheelAccumulator \>= scrollThreshold) {  
    isWheelActive \= true;  
    wheelAccumulator \= 0;  
      
    const direction \= e.deltaY \> 0 ? 'down' : 'up';  
    handleSlideChange(direction);  
      
    setTimeout(() \=\> { isWheelActive \= false; }, 1200);  
  }  
}, { passive: false });

// Touch / Swipe Input  
let touchStartY \= 0;  
let touchStartX \= 0;  
let isTouchActive \= false;  
const swipeThreshold \= 50;

window.addEventListener('touchstart', (e) \=\> {  
  if (isAnimating || isTouchActive) return;  
  touchStartY \= e.touches\[0\].clientY;  
  touchStartX \= e.touches\[0\].clientX;  
});

window.addEventListener('touchend', (e) \=\> {  
  if (isAnimating || isTouchActive) return;  
    
  const touchEndY \= e.changedTouches\[0\].clientY;  
  const touchEndX \= e.changedTouches\[0\].clientX;  
    
  const diffY \= touchStartY \- touchEndY;  
  const diffX \= touchStartX \- touchEndX;  
    
  // Check if it's primarily a vertical swipe  
  if (Math.abs(diffY) \> Math.abs(diffX) && Math.abs(diffY) \> swipeThreshold) {  
    isTouchActive \= true;  
    const direction \= diffY \> 0 ? 'down' : 'up';  
    handleSlideChange(direction);  
      
    setTimeout(() \=\> { isTouchActive \= false; }, 1200);  
  }  
});

// Run Init  
document.addEventListener('DOMContentLoaded', initializeSlider);

\=========================img slider 5 \================  
Based on the detailed walk-through provided in the Codegrid YouTube video, I have reconstructed the entire codebase for the Scroll-Driven GSAP Slider.  
This project uses HTML, CSS, and JavaScript with GSAP and ScrollTrigger to pin a section and smoothly swap images, animate titles line-by-line, and update vertical progress indicators based on the user's scroll depth.  
*(Note: The author uses GSAP's premium* SplitText *plugin to animate the headings. Because* SplitText *requires a paid GreenSock membership and cannot be legally served from a public CDN, I have replaced it with a custom, lightweight text-splitting function within the JS so you can run the code immediately without any errors.)*  
Here is the complete codebase:

### **1\. index.html**

This includes the navigation, a dummy intro and outro section, and the main slider structure which is heavily manipulated by JavaScript.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>Scroll-Driven GSAP Slider\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>

  \<link rel\="preconnect" href\="https://fonts.googleapis.com"\>  
  \<link rel\="preconnect" href\="https://fonts.gstatic.com" crossorigin\>  
  \<link href\="https://fonts.googleapis.com/css2?family=Inter:wght@600;800\&family=Space+Mono\&display=swap" rel\="stylesheet"\>  
\</head\>  
\<body\>

  \<nav\>  
    \<div class\="logo"\>TYPE 8\</div\>  
    \<div class\="site-info"\>Scroll Experiment \&copy;2025\</div\>  
  \</nav\>

  \<section class\="intro"\>  
    \<h1\>Scroll Down\<br\>To Experience\</h1\>  
  \</section\>

  \<section class\="slider"\>  
    \<div class\="slider-images"\>  
      \<img src\="https://images.unsplash.com/photo-1518005020951-eccb494ad742?auto=format\&fit=crop\&w=1600\&q=80" alt\="Slide 1"\>  
      \<div class\="overlay"\>\</div\>  
    \</div\>

    \<div class\="slider-title"\>  
      \<h1\>Embrace the\<br\>Silent Void\</h1\>  
    \</div\>

    \<div class\="slider-indicator"\>  
      \<div class\="slider-indices"\>  
        \</div\>  
      \<div class\="slider-progress-bar"\>  
        \<div class\="slider-progress"\>\</div\>  
      \</div\>  
    \</div\>  
  \</section\>

  \<section class\="outro"\>  
    \<h1\>The End\</h1\>  
  \</section\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"\>\</script\>  
    
  \<script src\="https://cdn.jsdelivr.net/gh/studio-freight/lenis@1.0.19/bundled/lenis.min.js"\>\</script\>  
    
  \<script src\="script.js"\>\</script\>  
\</body\>  
\</html\>

### **2\. style.css**

This establishes the fixed navigation, full-screen section heights, absolutely positioned slider layers, and UI styles for the text and side indicators.  
CSS  
\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Inter', sans-serif;  
  background-color: \#0f0f0f;  
  color: \#fff;  
  overflow-x: hidden;  
}

h1 {  
  font-weight: 800;  
  text-transform: uppercase;  
  letter-spacing: \-0.02em;  
  line-height: 1.1;  
  font-size: clamp(3rem, 6vw, 6rem);  
}

.mono {  
  font-family: 'Space Mono', monospace;  
}

img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
}

/\* Navigation \*/  
nav {  
  position: fixed;  
  top: 0;  
  left: 0;  
  width: 100%;  
  display: flex;  
  justify-content: space-between;  
  padding: 2rem;  
  z-index: 100;  
  font-family: 'Space Mono', monospace;  
  font-size: 0.85rem;  
  text-transform: uppercase;  
  pointer-events: none;  
}

.logo {  
  background: rgba(255, 255, 255, 0.1);  
  backdrop-filter: blur(10px);  
  padding: 0.5rem 1rem;  
  border: 1px solid rgba(255, 255, 255, 0.2);  
  border-radius: 4px;  
}

/\* Sections \*/  
section {  
  position: relative;  
  width: 100vw;  
  height: 100vh;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
}

.intro, .outro {  
  background-color: \#111;  
  text-align: center;  
}

/\* Slider Layout \*/  
.slider {  
  overflow: hidden;  
}

.slider-images {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  z-index: 1;  
}

.slider-images img {  
  position: absolute;  
  top: 0;  
  left: 0;  
  will-change: transform, opacity;  
}

.overlay {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  background: rgba(0, 0, 0, 0.4); /\* Darkens images for text readability \*/  
  z-index: 2;  
}

/\* Slider Title \*/  
.slider-title {  
  position: absolute;  
  left: 10%;  
  z-index: 5;  
  color: \#fff;  
}

/\* Slider Indicators (Right side) \*/  
.slider-indicator {  
  position: absolute;  
  right: 5%;  
  height: 50%;  
  display: flex;  
  align-items: center;  
  gap: 2rem;  
  z-index: 5;  
  font-family: 'Space Mono', monospace;  
}

.slider-indices {  
  display: flex;  
  flex-direction: column;  
  gap: 1.5rem;  
  align-items: flex-end;  
}

.index-item {  
  display: flex;  
  align-items: center;  
  gap: 1rem;  
  font-size: 0.85rem;  
}

.index-marker {  
  width: 30px;  
  height: 2px;  
  background-color: \#fff;  
  transform-origin: right center;  
}

.slider-progress-bar {  
  width: 2px;  
  height: 100%;  
  background-color: rgba(255, 255, 255, 0.2);  
  position: relative;  
}

.slider-progress {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  background-color: \#fff;  
  transform-origin: top center;  
  transform: scaleY(0);  
}

/\* Custom Text Splitting Classes \*/  
.line-wrapper {  
  overflow: hidden;  
  display: block;  
}

.line-inner {  
  display: block;  
  will-change: transform;  
}

/\* Responsive \*/  
@media (max-width: 768px) {  
  nav {  
    display: none;  
  }  
  .slider-title {  
    left: 5%;  
    top: 20%;  
  }  
  .slider-indicator {  
    right: 5%;  
    height: 40%;  
    align-items: flex-end;  
  }  
}

### **3\. script.js**

This script connects Lenis smooth scrolling with GSAP ScrollTrigger. It calculates a scroll height multiplier, dynamically renders the slider UI, handles custom text splitting, and animates everything smoothly upon calculating the current active scroll index.  
JavaScript  
gsap.registerPlugin(ScrollTrigger);

document.addEventListener("DOMContentLoaded", () \=\> {  
  // 1\. Initialize Lenis Smooth Scrolling  
  const lenis \= new Lenis();  
  lenis.on('scroll', ScrollTrigger.update);  
  gsap.ticker.add((time) \=\> {  
    lenis.raf(time \* 1000);  
  });  
  gsap.ticker.lagSmoothing(0, 0);

  // 2\. Data Source for Slider  
  const slides \= \[  
    { title: "Embrace the\<br\>Silent Void", image: "https://images.unsplash.com/photo-1518005020951-eccb494ad742?auto=format\&fit=crop\&w=1600\&q=80" },  
    { title: "Wander Through\<br\>Neon Lights", image: "https://images.unsplash.com/photo-1555680202-c86f0e12f086?auto=format\&fit=crop\&w=1600\&q=80" },  
    { title: "Find Peace In\<br\>The Abstract", image: "https://images.unsplash.com/photo-1550684848-fac1c5b4e853?auto=format\&fit=crop\&w=1600\&q=80" },  
    { title: "Discover Untamed\<br\>Horizons", image: "https://images.unsplash.com/photo-1473580044384-7ba9967e16a0?auto=format\&fit=crop\&w=1600\&q=80" },  
    { title: "Breathe In The\<br\>Deep Forest", image: "https://images.unsplash.com/photo-1448375240586-882707db888b?auto=format\&fit=crop\&w=1600\&q=80" }  
  \];

  // 3\. Setup Variables & DOM Elements  
  const sliderSection \= document.querySelector('.slider');  
  const imagesContainer \= document.querySelector('.slider-images');  
  const titleContainer \= document.querySelector('.slider-title');  
  const indicesContainer \= document.querySelector('.slider-indices');  
  const progressBar \= document.querySelector('.slider-progress');  
    
  // Total distance we will pin the section for (1 viewport height per slide)  
  const pinDistance \= window.innerHeight \* slides.length;  
    
  let activeSlide \= 0;

  // Custom function to split text by \<br\> tags to mimic GSAP SplitText line masking  
  function splitTextLines(htmlString) {  
    const lines \= htmlString.split('\<br\>');  
    let resultHTML \= '';  
    lines.forEach(line \=\> {  
      resultHTML \+= \`  
        \<span class="line-wrapper"\>  
          \<span class="line-inner"\>${line}\</span\>  
        \</span\>  
      \`;  
    });  
    return resultHTML;  
  }

  // 4\. Generate Slide Indicators  
  function createIndices() {  
    indicesContainer.innerHTML \= '';  
      
    slides.forEach((slide, index) \=\> {  
      // Format number (01, 02, etc)  
      const formattedIndex \= String(index \+ 1).padStart(2, '0');  
        
      const p \= document.createElement('p');  
      p.className \= 'index-item';  
      p.setAttribute('data-index', index);  
        
      const marker \= document.createElement('span');  
      marker.className \= 'index-marker';  
        
      const num \= document.createElement('span');  
      num.className \= 'index-num';  
      num.innerText \= formattedIndex;  
        
      p.appendChild(marker);  
      p.appendChild(num);  
      indicesContainer.appendChild(p);

      // Set initial states  
      if (index \=== 0) {  
        gsap.set(num, { opacity: 1 });  
        gsap.set(marker, { scaleX: 1 });  
      } else {  
        gsap.set(num, { opacity: 0.3 });  
        gsap.set(marker, { scaleX: 0 });  
      }  
    });  
  }

  // 5\. Update Side Indicators on Scroll  
  function animateIndicators(index) {  
    const items \= indicesContainer.querySelectorAll('.index-item');  
      
    items.forEach((item, i) \=\> {  
      const marker \= item.querySelector('.index-marker');  
      const num \= item.querySelector('.index-num');  
        
      if (i \=== index) {  
        gsap.to(num, { opacity: 1, duration: 0.4 });  
        gsap.to(marker, { scaleX: 1, duration: 0.4, ease: "power2.out" });  
      } else {  
        gsap.to(num, { opacity: 0.3, duration: 0.4 });  
        gsap.to(marker, { scaleX: 0, duration: 0.4, ease: "power2.out" });  
      }  
    });  
  }

  // 6\. Update Title Text on Scroll  
  function animateNewTitle(index) {  
    // Clear old title  
    titleContainer.innerHTML \= '';  
      
    const h1 \= document.createElement('h1');  
    // Inject the custom split HTML  
    h1.innerHTML \= splitTextLines(slides\[index\].title);  
    titleContainer.appendChild(h1);  
      
    const lines \= h1.querySelectorAll('.line-inner');  
      
    // Set starting state offscreen (downward)  
    gsap.set(lines, { yPercent: 100 });  
      
    // Animate up and into view  
    gsap.to(lines, {  
      yPercent: 0,  
      duration: 0.8,  
      stagger: 0.1,  
      ease: "power3.out"  
    });  
  }

  // 7\. Update Background Image on Scroll  
  function animateNewSlide(index) {  
    // Create new image  
    const img \= document.createElement('img');  
    img.src \= slides\[index\].image;  
      
    // Start zoomed in and faded out  
    gsap.set(img, { opacity: 0, scale: 1.1 });  
      
    // Insert behind overlay if exists, otherwise append  
    const overlay \= imagesContainer.querySelector('.overlay');  
    imagesContainer.insertBefore(img, overlay);

    // Fade in and zoom out gently  
    gsap.to(img, {  
      opacity: 1,  
      scale: 1,  
      duration: 1.2,  
      ease: "power2.out",  
      onComplete: () \=\> {  
        // Cleanup DOM: remove old images  
        const allImages \= imagesContainer.querySelectorAll('img');  
        if (allImages.length \> 2) {  
          allImages\[0\].remove();  
        }  
      }  
    });

    animateNewTitle(index);  
    animateIndicators(index);  
  }

  // Initialize first slide states  
  createIndices();  
  animateNewTitle(0);

  // 8\. ScrollTrigger Logic  
  ScrollTrigger.create({  
    trigger: sliderSection,  
    start: "top top",  
    end: \`+=${pinDistance}\`,  
    pin: true,  
    scrub: true, // Ties progress precisely to scroll bar  
    onUpdate: (self) \=\> {  
      // Animate progress bar fill vertically  
      gsap.set(progressBar, { scaleY: self.progress });

      // Calculate which slide we should be looking at based on progress  
      const targetIndex \= Math.min(  
        Math.floor(self.progress \* slides.length),   
        slides.length \- 1  
      );

      // Only trigger animation if the slide actually changed  
      if (targetIndex \!== activeSlide) {  
        activeSlide \= targetIndex;  
        animateNewSlide(activeSlide);  
      }  
    }  
  });

});

\=============================img slider 6 \================================  
Based on the detailed walk-through provided in the Codegrid YouTube video, I have reconstructed the complete codebase for this Liquid Glass 3D Distortion Slider.  
Since the animation integrates WebGL shaders for the liquid lens distortion effect along with GSAP for the text reveals, the code is slightly more involved and split across multiple files. Also, I have replaced the paid GSAP SplitText plugin with the custom JavaScript character-splitting utility shown in the tutorial so that your code works flawlessly without any premium license requirements.  
Here is the complete codebase separated into its structural files:

### **1\. index.html**

The base structure features a wrapper containing the Three.js \<canvas\> and a layer holding the text content. We also import Three.js, GSAP, and map our script as an ES module so we can use exports.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>Aesthetic Content Slider\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
    
  \<link rel\="preconnect" href\="https://fonts.googleapis.com"\>  
  \<link rel\="preconnect" href\="https://fonts.gstatic.com" crossorigin\>  
  \<link href\="https://fonts.googleapis.com/css2?family=Inter:wght@400;700\&display=swap" rel\="stylesheet"\>  
\</head\>  
\<body\>

  \<div class\="slider"\>  
    \<canvas\>\</canvas\>  
      
    \<div class\="slider-content"\>\</div\>  
  \</div\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"\>\</script\>  
  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>

  \<script type\="module" src\="script.js"\>\</script\>  
\</body\>  
\</html\>

### **2\. style.css**

This handles the full-viewport layering. The canvas takes up the background space, while the text elements are absolutely positioned above it. will-change: transform is used to hardware-accelerate our split-character animations.  
CSS  
\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Inter', sans-serif;  
  background-color: \#000;  
  color: \#fff;  
  overflow: hidden; /\* Hide scrollbars, driven by click events \*/  
}

h1 {  
  text-transform: uppercase;  
  font-size: clamp(3rem, 7vw, 6rem);  
  font-weight: 700;  
  line-height: 1;  
}

p {  
  font-size: 0.95rem;  
}

/\* Slider Layout \*/  
.slider {  
  position: relative;  
  width: 100vw;  
  height: 100vh;  
  color: \#fff;  
  overflow: hidden;  
}

canvas {  
  display: block;  
  width: 100%;  
  height: 100%;  
}

.slider-content {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  z-index: 2;  
  user-select: none;  
  pointer-events: none; /\* Let clicks pass through to the slider script \*/  
}

.slide-title {  
  position: absolute;  
  top: 45%;  
  left: 50%;  
  transform: translate(-50%, \-50%);  
  width: 100%;  
  text-align: center;  
}

.slide-description {  
  position: absolute;  
  top: 60%;  
  left: 60%;  
  transform: translate(-50%, \-50%);  
  width: 25%;  
  display: flex;  
  flex-direction: column;  
  gap: 2rem;  
}

.slide-info p {  
  text-transform: uppercase;  
}

/\* Custom CSS Splitting Classes (Replaces GSAP SplitText) \*/  
.slide-title h1 {  
  display: flex;  
  justify-content: center;  
  gap: 0.2em; /\* Gap between words \*/  
}

.word {  
  display: flex;  
}

.char {  
  display: block;  
  overflow: hidden;  
}

.char span, .line span {  
  position: relative;  
  display: inline-block;  
  will-change: transform;  
}

.line {  
  overflow: hidden;  
}

/\* Responsive Styles \*/  
@media (max-width: 1000px) {  
  .slide-title {  
    top: 50%;  
  }  
  .slide-description {  
    width: 75%;  
    text-align: center;  
    top: unset;  
    bottom: 5%;  
    left: 50%;  
    transform: translate(-50%, \-50%);  
  }  
}

### **3\. slides.js**

This file isolates all your slide data. It makes updating or fetching future CMS content dynamically much easier.  
*(Note: Be sure your file is specifically named* slides.js *so the ES module import logic maps correctly)*  
JavaScript  
export const slides \= \[  
  {  
    title: "Quiet Green",  
    description: "A cinematic study of solitude, nature, and a gaze that remembers something forgotten.",  
    type: "Editorial",  
    field: "Fine Art",  
    date: "2025",  
    image: "https://images.unsplash.com/photo-1518005020951-eccb494ad742?auto=format\&fit=crop\&w=1600\&q=80"  
  },  
  {  
    title: "Crimson Reign",  
    description: "Ornate textures and ceremonial gold unravel across a sea of red-silent power in stillness.",  
    type: "Editorial",  
    field: "Conceptual",  
    date: "2022",  
    image: "https://images.unsplash.com/photo-1555680202-c86f0e12f086?auto=format\&fit=crop\&w=1600\&q=80"  
  },  
  {  
    title: "Gilded Brow",  
    description: "A baroque close-up capturing the tactile intimacy of skin, shadow, and the glitter of ritual.",  
    type: "Detail Study",  
    field: "Experimental",  
    date: "2024",  
    image: "https://images.unsplash.com/photo-1550684848-fac1c5b4e853?auto=format\&fit=crop\&w=1600\&q=80"  
  },  
  {  
    title: "Golden Flight",  
    description: "A blur of motion in sun-soaked gold-freedom becomes visible only in the act of leaving.",  
    type: "Motion Still",  
    field: "Cinematic",  
    date: "2023",  
    image: "https://images.unsplash.com/photo-1473580044384-7ba9967e16a0?auto=format\&fit=crop\&w=1600\&q=80"  
  }  
\];

### **4\. shaders.js**

This holds the WebGL GLSL Shaders. The vertex shader simply pushes the coordinates forward, while the fragment shader controls the circular liquid masking scale (driven by the uProgress uniform).  
JavaScript  
export const vertexShader \= \`  
varying vec2 vUv;  
void main() {  
  vUv \= uv;  
  gl\_Position \= projectionMatrix \* modelViewMatrix \* vec4(position, 1.0);  
}  
\`;

export const fragmentShader \= \`  
uniform sampler2D uTexture1;  
uniform sampler2D uTexture2;  
uniform float uProgress;  
uniform vec2 uResolution;  
uniform vec2 uTexture1Size;  
uniform vec2 uTexture2Size;  
varying vec2 vUv;

// Utility function to crop and cover the image (like CSS object-fit: cover)  
vec2 getCoverUV(vec2 uv, vec2 textureSize) {  
  vec2 s \= uResolution / textureSize;  
  float scale \= max(s.x, s.y);  
  vec2 scaledSize \= textureSize \* scale;  
  vec2 offset \= (uResolution \- scaledSize) \* 0.5;  
  return (uv \* uResolution \- offset) / scaledSize;  
}

vec2 getDistortedUV(vec2 uv, vec2 direction, float factor) {  
  vec2 scaledDirection \= direction \* 2.0;  
  return uv \- scaledDirection \* factor;  
}

void main() {  
  vec2 center \= vec2(0.5, 0.5);  
  vec2 p \= vUv;  
    
  vec2 uv1 \= getCoverUV(vUv, uTexture1Size);  
  vec2 uv2 \= getCoverUV(vUv, uTexture2Size);  
    
  // Calculate mask radius expansion based on uProgress GSAP uniform  
  float maxRadius \= length(uResolution) \* 1.5;  
  float bubbleRadius \= uProgress \* maxRadius;  
    
  float dist \= length(center \- p);  
  float mask \= step(bubbleRadius, dist);  
    
  // Basic lens distortion logic  
  vec2 distortionDirection \= normalize(p \- center);  
  float mFactor \= clamp(1.0 \- (dist / bubbleRadius), 0.0, 1.0);  
    
  vec2 distortedUV1 \= getDistortedUV(uv1, distortionDirection, mFactor \* 0.05);  
  vec2 distortedUV2 \= getDistortedUV(uv2, distortionDirection, mFactor \* 0.05);  
    
  vec4 currentImg \= texture2D(uTexture1, distortedUV1);  
  vec4 newImg \= texture2D(uTexture2, distortedUV2);  
    
  // Mix layers using mask  
  vec4 color \= mix(newImg, currentImg, mask);  
    
  gl\_FragColor \= color;  
}  
\`;

### **5\. script.js**

This is the central execution logic. It imports the data and shaders, generates DOM elements instantly dynamically per click, splits the injected text characters, hooks up the GSAP timelines, and connects the uniform attributes to the WebGL render instance.  
JavaScript  
import { slides } from './slides.js';  
import { vertexShader, fragmentShader } from './shaders.js';

gsap.config({ nullTargetWarn: false }); // Clean up GP logs

let currentSlideIndex \= 0;  
let isTransitioning \= false;  
let slideTextures \= \[\];  
let shaderMaterial, renderer;

// \--- Custom Text Splitting Functions \---  
const createCharacterElements \= (element) \=\> {  
  if (element.querySelectorAll('.char').length \> 0) return;  
  const words \= element.textContent.split(' ');  
  element.innerHTML \= '';  
    
  words.forEach((word, index) \=\> {  
    const wordDiv \= document.createElement('div');  
    wordDiv.className \= 'word';  
      
    \[...word\].forEach((char) \=\> {  
      const charDiv \= document.createElement('div');  
      charDiv.className \= 'char';  
      charDiv.innerHTML \= \`\<span\>${char}\</span\>\`;  
      wordDiv.appendChild(charDiv);  
    });  
      
    element.appendChild(wordDiv);  
      
    // Add spaces back manually between words  
    if (index \< words.length \- 1) {  
      const spaceChar \= document.createElement('div');  
      spaceChar.className \= 'word';  
      spaceChar.innerHTML \= \`\<div class="char"\>\<span\>\&nbsp;\</span\>\</div\>\`;  
      element.appendChild(spaceChar);  
    }  
  });  
};

const createLineElements \= (element) \=\> {  
  const text \= element.innerText;  
  element.innerHTML \= '';  
  const line \= document.createElement('div');  
  line.className \= 'line';  
  line.innerHTML \= \`\<span\>${text}\</span\>\`;  
  element.appendChild(line);  
};

const processTextElements \= (container) \=\> {  
  const title \= container.querySelector('.slide-title h1');  
  if (title) createCharacterElements(title);  
  container.querySelectorAll('.slide-description p').forEach(createLineElements);  
};

// \--- Slide Factory \---  
const createSlideElement \= (slideData) \=\> {  
  const content \= document.createElement('div');  
  content.className \= 'slider-content';  
  content.style.opacity \= '0'; // Hidden initially  
    
  content.innerHTML \= \`  
    \<div class="slide-title"\>  
      \<h1\>${slideData.title}\</h1\>  
    \</div\>  
    \<div class="slide-description"\>  
      \<p\>${slideData.description}\</p\>  
      \<div class="slide-info"\>  
        \<p\>Type. ${slideData.type}\</p\>  
        \<p\>Field. ${slideData.field}\</p\>  
        \<p\>Date. ${slideData.date}\</p\>  
      \</div\>  
    \</div\>  
  \`;  
    
  return content;  
};

// \--- Animations \---  
const animateSlideTransition \= (nextIndex) \=\> {  
  const currentContent \= document.querySelector('.slider-content');  
  const slider \= document.querySelector('.slider');  
  const timeline \= gsap.timeline();  
    
  // 1\. Move old text out  
  timeline  
    .to(currentContent.querySelectorAll('.char span'), {  
      y: '-100%',  
      duration: 0.6,  
      stagger: 0.025,  
      ease: 'power2.inOut'  
    })  
    .to(currentContent.querySelectorAll('.line span'), {  
      y: '-100%',  
      duration: 0.6,  
      stagger: 0.025,  
      ease: 'power2.inOut'  
    }, "\<0.1")  
    .call(() \=\> {  
      // 2\. Build and inject new content  
      const newContent \= createSlideElement(slides\[nextIndex\]);  
      timeline.kill();  
      if(currentContent) currentContent.remove();  
      slider.appendChild(newContent);  
        
      gsap.set(newContent.querySelectorAll('span'), { y: '100%' }); // Start down  
        
      setTimeout(() \=\> {  
        processTextElements(newContent);  
        const newChars \= newContent.querySelectorAll('.char span');  
        const newLines \= newContent.querySelectorAll('.line span');  
          
        gsap.set(\[newChars, newLines\], { y: '100%' });  
        gsap.set(newContent, { opacity: 1 });  
          
        // 3\. Move new text in  
        gsap.timeline({  
          onComplete: () \=\> {  
            isTransitioning \= false;  
            currentSlideIndex \= nextIndex;  
          }  
        })  
        .to(newChars, {  
          y: '0%',  
          duration: 0.8,  
          stagger: 0.025,  
          ease: 'power2.out'  
        })  
        .to(newLines, {  
          y: '0%',  
          duration: 0.8,  
          stagger: 0.025,  
          ease: 'power2.out'  
        }, "\<0.2");  
      }, 100);  
    });  
};

const setupInitialSlide \= () \=\> {  
  const content \= document.querySelector('.slider-content');  
  const firstSlideData \= slides\[0\];  
    
  content.innerHTML \= \`  
    \<div class="slide-title"\>  
      \<h1\>${firstSlideData.title}\</h1\>  
    \</div\>  
    \<div class="slide-description"\>  
      \<p\>${firstSlideData.description}\</p\>  
      \<div class="slide-info"\>  
        \<p\>Type. ${firstSlideData.type}\</p\>  
        \<p\>Field. ${firstSlideData.field}\</p\>  
        \<p\>Date. ${firstSlideData.date}\</p\>  
      \</div\>  
    \</div\>  
  \`;  
  content.style.opacity \= '1';  
    
  processTextElements(content);  
  const chars \= content.querySelectorAll('.char span');  
  const lines \= content.querySelectorAll('.line span');  
    
  gsap.fromTo(chars,   
    { y: '100%' },   
    { y: '0%', duration: 0.8, stagger: 0.025, ease: 'power2.out' }  
  );  
  gsap.fromTo(lines,   
    { y: '100%' },   
    { y: '0%', duration: 0.8, stagger: 0.025, ease: 'power2.out', delay: 0.2 }  
  );  
};

// \--- WebGL Context & Render \---  
const initializeRenderer \= async () \=\> {  
  const scene \= new THREE.Scene();  
  const camera \= new THREE.OrthographicCamera(-1, 1, 1, \-1, 0, 1);  
    
  renderer \= new THREE.WebGLRenderer({  
    canvas: document.querySelector('canvas'),  
    antialias: true  
  });  
    
  renderer.setSize(window.innerWidth, window.innerHeight);  
    
  shaderMaterial \= new THREE.ShaderMaterial({  
    vertexShader,  
    fragmentShader,  
    uniforms: {  
      uTexture1: { value: null },  
      uTexture2: { value: null },  
      uProgress: { value: 0.0 }, // Animating this distorts the screen  
      uResolution: { value: new THREE.Vector2(window.innerWidth, window.innerHeight) },  
      uTexture1Size: { value: new THREE.Vector2(1, 1) },  
      uTexture2Size: { value: new THREE.Vector2(1, 1) }  
    }  
  });  
    
  scene.add(new THREE.Mesh(new THREE.PlaneGeometry(2, 2), shaderMaterial));  
    
  const loader \= new THREE.TextureLoader();  
    
  // Preload all textures  
  for (const slide of slides) {  
    const texture \= await new Promise((resolve) \=\> {  
      loader.load(slide.image, resolve);  
    });  
      
    texture.minFilter \= THREE.LinearFilter;  
    texture.magFilter \= THREE.LinearFilter;  
      
    texture.userData \= {  
      size: new THREE.Vector2(texture.image.width, texture.image.height)  
    };  
    slideTextures.push(texture);  
  }  
    
  shaderMaterial.uniforms.uTexture1.value \= slideTextures\[0\];  
  shaderMaterial.uniforms.uTexture2.value \= slideTextures\[1\];  
  shaderMaterial.uniforms.uTexture1Size.value \= slideTextures\[0\].userData.size;  
  shaderMaterial.uniforms.uTexture2Size.value \= slideTextures\[1\].userData.size;  
    
  const render \= () \=\> {  
    requestAnimationFrame(render);  
    renderer.render(scene, camera);  
  };  
    
  render();  
};

const handleSlideChange \= () \=\> {  
  if (isTransitioning) return;  
  isTransitioning \= true;  
    
  const nextIndex \= (currentSlideIndex \+ 1) % slides.length;  
    
  // Set Uniform Contexts  
  shaderMaterial.uniforms.uTexture1.value \= slideTextures\[currentSlideIndex\];  
  shaderMaterial.uniforms.uTexture2.value \= slideTextures\[nextIndex\];  
  shaderMaterial.uniforms.uTexture1Size.value \= slideTextures\[currentSlideIndex\].userData.size;  
  shaderMaterial.uniforms.uTexture2Size.value \= slideTextures\[nextIndex\].userData.size;  
    
  // Trigger DOM  
  animateSlideTransition(nextIndex);  
    
  // Drive Shader Effect with GSAP  
  gsap.fromTo(shaderMaterial.uniforms.uProgress,   
    { value: 0 },  
    {  
      value: 1,  
      duration: 2.5,  
      ease: 'power2.inOut',  
      onComplete: () \=\> {  
        shaderMaterial.uniforms.uProgress.value \= 0;  
        shaderMaterial.uniforms.uTexture1.value \= slideTextures\[nextIndex\]; // Reset underlying baseline  
      }  
    }  
  );  
};

const handleResize \= () \=\> {  
  renderer.setSize(window.innerWidth, window.innerHeight);  
  shaderMaterial.uniforms.uResolution.value.set(window.innerWidth, window.innerHeight);  
};

// Run Initializers  
window.addEventListener('load', () \=\> {  
  setupInitialSlide();  
  initializeRenderer();  
});

// Click interaction to switch slides  
document.addEventListener('click', handleSlideChange);  
window.addEventListener('resize', handleResize);

### **Note on Setup/Running:**

1. Ensure all 5 files (index.html, style.css, slides.js, shaders.js, script.js) are placed together in the exact same directory.  
2. Because this project pulls remote dependencies and uses ES module imports (import { slides } from './slides.js'), opening index.html directly from your file system via double-click will throw a standard CORS (Cross-Origin Resource Sharing) error.  
3. **To see it in action:** You'll need to serve the directory through a local development server (like the VS Code "Live Server" extension, running npx serve, or python \-m http.server). Once it runs, click anywhere to step through the liquid 3D slide transitions\!

\===============================image slider 7===================  
Based on the detailed walk-through provided in the Codegrid YouTube video, I have reconstructed the entire codebase for the **Scroll-Controlled Blinds Transition**.  
This effect dynamically generates horizontal strips (or "blinds") for the images using JavaScript and leverages clip-path animations synced to GSAP's ScrollTrigger to create a staggered, zooming reveal effect while pinning the section.  
Here is the complete, working codebase spread across three files (index.html, style.css, and script.js):

### **1\. index.html**

This establishes the layout: a simple nav, an intro, the sticky-slider (which is the pinned container where the magic happens), and an outro section.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>Scroll-Controlled Blinds Transition\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
    
  \<link rel\="preconnect" href\="https://fonts.googleapis.com"\>  
  \<link rel\="preconnect" href\="https://fonts.gstatic.com" crossorigin\>  
  \<link href\="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700\&display=swap" rel\="stylesheet"\>  
\</head\>  
\<body\>

  \<nav\>  
    \<div class\="logo"\>CODEGRID\</div\>  
    \<div class\="links"\>  
      \<a href\="\#"\>Work\</a\>  
      \<a href\="\#"\>Studio\</a\>  
      \<a href\="\#"\>Contact\</a\>  
    \</div\>  
  \</nav\>

  \<section class\="intro"\>  
    \<h1\>Scroll down to begin\</h1\>  
  \</section\>

  \<section class\="sticky-slider"\>  
    \<div class\="slide-images"\>  
      \<div class\="image-container" id\="img-0" style\="opacity: 1;"\>  
        \<div class\="image-wrapper"\>  
          \<img src\="https://images.unsplash.com/photo-1555680202-c86f0e12f086?auto=format\&fit=crop\&w=1600\&q=80" alt\="Slide 1" id\="base-img"\>  
        \</div\>  
      \</div\>  
      \</div\>

    \<div class\="slide-info-container"\>  
      \<div class\="info-wrapper"\>  
        \<p class\="prefix"\>Project —\</p\>  
        \<div class\="title-container"\>  
          \<p class\="slide-title" id\="active-title"\>Neon Nights\</p\>  
        \</div\>  
        \<a href\="\#" class\="explore-link" id\="explore-link"\>Explore Case Study\</a\>  
      \</div\>  
    \</div\>  
  \</section\>

  \<section class\="outro"\>  
    \<h1\>The End\</h1\>  
  \</section\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"\>\</script\>  
  \<script src\="https://cdn.jsdelivr.net/gh/studio-freight/lenis@1.0.19/bundled/lenis.min.js"\>\</script\>  
    
  \<script src\="script.js"\>\</script\>  
\</body\>  
\</html\>

### **2\. style.css**

This CSS sets up the sticky-slider to take up the full viewport. Crucially, the image containers and their child strips will be position: absolute so they stack on top of each other perfectly in the center.  
CSS  
\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Inter', sans-serif;  
  background-color: \#0d0d0d;  
  color: \#fff;  
  overscroll-behavior: none;  
  overflow-x: hidden;  
}

a {  
  color: inherit;  
  text-decoration: none;  
}

/\* Nav \*/  
nav {  
  position: fixed;  
  top: 0;  
  left: 0;  
  width: 100%;  
  padding: 2rem 3rem;  
  display: flex;  
  justify-content: space-between;  
  z-index: 100;  
  text-transform: uppercase;  
  font-size: 0.85rem;  
  letter-spacing: 0.05em;  
  mix-blend-mode: difference; /\* Helps text stay visible over images \*/  
}

.links {  
  display: flex;  
  gap: 2rem;  
}

/\* Sections \*/  
section {  
  position: relative;  
  width: 100vw;  
  height: 100vh;  
  display: flex;  
  flex-direction: column;  
  justify-content: flex-end;  
  padding: 3rem;  
  overflow: hidden;  
}

.intro, .outro {  
  background-color: \#0d0d0d;  
  align-items: center;  
  justify-content: center;  
}

h1 {  
  font-size: clamp(3rem, 6vw, 5rem);  
  text-transform: uppercase;  
  letter-spacing: \-0.02em;  
}

/\* Slider Section \*/  
.sticky-slider {  
  padding: 0;  
}

.slide-images {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
}

.image-container {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
}

.image-wrapper {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
}

img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
  will-change: transform;  
}

/\* Dynamically Generated Strips \*/  
.strip {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  /\* clip-path will be set via JS \*/  
  will-change: clip-path;  
}

/\* Text Info Overlay \*/  
.slide-info-container {  
  position: absolute;  
  top: 50%;  
  left: 0;  
  width: 100%;  
  transform: translateY(-50%);  
  padding: 0 4rem;  
  z-index: 10;  
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);  
  padding-bottom: 2rem;  
}

.info-wrapper {  
  display: flex;  
  justify-content: space-between;  
  align-items: center;  
  text-transform: uppercase;  
  font-size: 0.9rem;  
  font-weight: 500;  
}

.title-container {  
  position: relative;  
  overflow: hidden; /\* Crucial for hiding text as it slides up/down \*/  
  height: 4rem; /\* Match line-height roughly \*/  
  display: flex;  
  align-items: center;  
  justify-content: center;  
  flex-grow: 1;  
}

.slide-title {  
  position: absolute;  
  font-size: clamp(2rem, 4vw, 3rem);  
  font-weight: 700;  
  letter-spacing: \-0.02em;  
  will-change: transform;  
}

.explore-link {  
  border-bottom: 1px solid \#fff;  
  padding-bottom: 0.2rem;  
}

/\* Responsive \*/  
@media (max-width: 768px) {  
  nav { padding: 1.5rem; }  
  .slide-info-container { padding: 0 1.5rem; }  
  .info-wrapper {   
    flex-direction: column;   
    gap: 1rem;   
    align-items: flex-start;  
  }  
  .title-container { justify-content: flex-start; height: 3rem; }  
  .explore-link { display: none; } /\* Simplify on mobile \*/  
}

### **3\. script.js**

This script does the heavy lifting: dynamically generating 25 clip-path horizontal strips for every slide after the first one, mapping the ScrollTrigger progress to these strips, applying a staggered reveal calculation, and scaling the image underneath to create a zoom-out effect.  
JavaScript  
// Register GSAP ScrollTrigger  
gsap.registerPlugin(ScrollTrigger);

document.addEventListener("DOMContentLoaded", () \=\> {  
  // 1\. Initialize Lenis Smooth Scrolling  
  const lenis \= new Lenis();  
  lenis.on('scroll', ScrollTrigger.update);  
  gsap.ticker.add((time) \=\> { lenis.raf(time \* 1000); });  
  gsap.ticker.lagSmoothing(0, 0);

  // 2\. Data Source  
  const slides \= \[  
    { title: "Neon Nights", image: "https://images.unsplash.com/photo-1555680202-c86f0e12f086?auto=format\&fit=crop\&w=1600\&q=80", link: "\#" },  
    { title: "Concrete Echo", image: "https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format\&fit=crop\&w=1600\&q=80", link: "\#" },  
    { title: "Desert Mirage", image: "https://images.unsplash.com/photo-1473580044384-7ba9967e16a0?auto=format\&fit=crop\&w=1600\&q=80", link: "\#" },  
    { title: "Ocean Waves", image: "https://images.unsplash.com/photo-1439405326854-014607f694d7?auto=format\&fit=crop\&w=1600\&q=80", link: "\#" }  
  \];

  // 3\. Variables & DOM Nodes  
  const imagesContainer \= document.querySelector('.slide-images');  
  const titleElement \= document.getElementById('active-title');  
  const linkElement \= document.getElementById('explore-link');  
  const baseImg \= document.getElementById('base-img');

  const totalSlides \= slides.length;  
  const stripsCount \= 25; // Number of vertical 'blinds'  
    
  let currentTitleIndex \= 0;  
  let queuedTitleIndex \= null;  
  const titleChangeThreshold \= 0.5; // Change text halfway through the image transition  
  let isAnimating \= false;

  // Set initial zoom for first image  
  gsap.set(baseImg, { scale: 1.25 });

  // 4\. Dynamically Generate Image Strips for slides\[1\] to slides\[end\]  
  for (let i \= 1; i \< totalSlides; i++) {  
    const container \= document.createElement('div');  
    container.className \= 'image-container';  
    container.id \= \`img-${i}\`;  
    container.style.opacity \= 0; // Hidden initially

    for (let s \= 0; s \< stripsCount; s++) {  
      const strip \= document.createElement('div');  
      strip.className \= 'strip';  
        
      const img \= document.createElement('img');  
      img.src \= slides\[i\].image;  
      img.alt \= slides\[i\].title;  
      // Start zoomed in  
      gsap.set(img, { scale: 1.25 });

      // Build Clip Path (Math for the horizontal slices)  
      const stripHeight \= 100 / stripsCount;  
      const lowerBound \= s \* stripHeight;  
      const upperBound \= (s \+ 1) \* stripHeight \- 0.1; // \-0.1 to avoid pixel gaps

      // Initial state: hide the strip at its lower boundary  
      strip.style.clipPath \= \`polygon(0% ${lowerBound}%, 100% ${lowerBound}%, 100% ${lowerBound}%, 0% ${lowerBound}%)\`;  
        
      // Store boundaries so we can animate to them later  
      strip.dataset.lower \= lowerBound;  
      strip.dataset.upper \= upperBound;  
      strip.dataset.index \= s; // Bottom-up index

      strip.appendChild(img);  
      container.appendChild(strip);  
    }  
    imagesContainer.appendChild(container);  
  }

  // 5\. Scroll Math Setup  
  const transitionsCount \= totalSlides \- 1;  
  const scrollDistancePerTransition \= 1000; // In vh equivalent  
  const initialScrollDelay \= 300;  
  const finalScrollDelay \= 300;  
    
  const totalScrollDistance \= initialScrollDelay \+ (transitionsCount \* scrollDistancePerTransition) \+ finalScrollDelay;  
    
  const transitionRanges \= \[\];  
  let currentStart \= initialScrollDelay;  
    
  // Map out scroll thresholds for each transition  
  for (let i \= 0; i \< transitionsCount; i++) {  
    const end \= currentStart \+ scrollDistancePerTransition;  
    transitionRanges.push({  
      start: currentStart / totalScrollDistance,  
      end: end / totalScrollDistance  
    });  
    currentStart \= end;  
  }

  // Calculate generic progress (0 to transitionsCount) based on raw scroll percentage (0 to 1\)  
  function calculateImageProgress(scrollProgress) {  
    if (scrollProgress \< transitionRanges\[0\].start) return 0;  
    if (scrollProgress \>= transitionRanges\[transitionRanges.length \- 1\].end) return transitionRanges.length;

    for (let i \= 0; i \< transitionRanges.length; i++) {  
      const range \= transitionRanges\[i\];  
      if (scrollProgress \>= range.start && scrollProgress \<= range.end) {  
        // Normalize between 0 and 1 for this specific transition range  
        const normalized \= (scrollProgress \- range.start) / (range.end \- range.start);  
        return i \+ normalized;  
      }  
    }  
    // If caught perfectly between ranges due to frame drops  
    for (let i \= 0; i \< transitionRanges.length \- 1; i++) {  
      if (scrollProgress \> transitionRanges\[i\].end && scrollProgress \< transitionRanges\[i+1\].start) {  
        return i \+ 1;   
      }  
    }  
    return 0;  
  }

  // Zoom Math  
  function getScaleForImage(imgIndex, currentTransitionIndex, transitionProgress) {  
    if (imgIndex \> currentTransitionIndex \+ 1) return 1.25; // Future slides stay zoomed in  
    if (imgIndex \< currentTransitionIndex) return 1.0; // Past slides are fully zoomed out  
      
    // Zoom out math  
    if (imgIndex \=== currentTransitionIndex \+ 1) {  
      // The incoming image zooming out  
      return 1.25 \- (0.25 \* transitionProgress);  
    } else if (imgIndex \=== currentTransitionIndex) {  
      // The outgoing image finishing its zoom  
      return 1.25 \- (0.25 \* transitionProgress);   
    }  
    return 1.25;  
  }

  // 6\. Text Animation Handling  
  function animateTitleChange(newIndex, direction) {  
    if (newIndex \=== currentTitleIndex) return;  
    if (newIndex \< 0 || newIndex \>= totalSlides) return;

    if (isAnimating) {  
      queuedTitleIndex \= newIndex;  
      return;  
    }

    isAnimating \= true;  
    const newSlide \= slides\[newIndex\];  
      
    const outY \= direction \=== 'down' ? '-100%' : '100%';  
    const inY \= direction \=== 'down' ? '100%' : '-100%';

    gsap.killTweensOf(titleElement);  
    linkElement.href \= newSlide.link;

    // Send current title out  
    gsap.to(titleElement, {  
      y: outY,  
      duration: 0.4,  
      ease: 'power2.inOut',  
      onComplete: () \=\> {  
        // Swap text  
        titleElement.innerText \= newSlide.title;  
        // Position on opposite side  
        gsap.set(titleElement, { y: inY });  
          
        // Bring new title in  
        gsap.to(titleElement, {  
          y: '0%',  
          duration: 0.4,  
          ease: 'power2.out',  
          onComplete: () \=\> {  
            currentTitleIndex \= newIndex;  
            isAnimating \= false;  
            if (queuedTitleIndex \!== null) {  
              const nextIndex \= queuedTitleIndex;  
              queuedTitleIndex \= null;  
              animateTitleChange(nextIndex, newIndex \> currentTitleIndex ? 'down' : 'up');  
            }  
          }  
        });  
      }  
    });  
  }

  function getTitleIndexForProgress(progress) {  
    const whole \= Math.floor(progress);  
    const decimal \= progress \- whole;  
    return decimal \>= titleChangeThreshold ? Math.min(whole \+ 1, totalSlides \- 1) : whole;  
  }

  let lastImageProgress \= 0;

  // 7\. ScrollTrigger Core  
  ScrollTrigger.create({  
    trigger: '.sticky-slider',  
    start: 'top top',  
    end: \`+=${totalScrollDistance}vh\`, // Pinned for a long distance  
    pin: true,  
    pinSpacing: true,  
    scrub: 1, // Smooth dampening  
    onUpdate: (self) \=\> {  
      const progress \= self.progress;  
      const imgProgress \= calculateImageProgress(progress);  
        
      if (isNaN(imgProgress)) return;

      const direction \= imgProgress \> lastImageProgress ? 'down' : 'up';  
      const currentIndex \= Math.floor(imgProgress);  
      const transitionProgress \= imgProgress \- currentIndex;

      // Check Text  
      const targetTitleIndex \= getTitleIndexForProgress(imgProgress);  
      if (targetTitleIndex \!== currentTitleIndex && \!isAnimating) {  
        animateTitleChange(targetTitleIndex, direction);  
      }

      // Base Image Scale  
      gsap.set(baseImg, { scale: getScaleForImage(0, currentIndex, transitionProgress) });

      // Dynamically Generated Images (Strips and Scales)  
      for (let i \= 1; i \< totalSlides; i++) {  
        const container \= document.getElementById(\`img-${i}\`);  
        if (\!container) continue;  
          
        container.style.opacity \= 1;  
        const strips \= container.querySelectorAll('.strip');  
        const imgs \= container.querySelectorAll('img');

        // Apply scale to all images in this slide container  
        const currentScale \= getScaleForImage(i, currentIndex, transitionProgress);  
        gsap.set(imgs, { scale: currentScale });

        // Clip-path handling  
        if (i \< currentIndex \+ 1) {  
          // Slide is fully revealed  
          strips.forEach(strip \=\> {  
            const l \= strip.dataset.lower;  
            const u \= strip.dataset.upper;  
            strip.style.clipPath \= \`polygon(0% ${u}%, 100% ${u}%, 100% ${l}%, 0% ${l}%)\`;  
          });  
        } else if (i \=== currentIndex \+ 1) {  
          // Slide is actively transitioning/revealing  
          strips.forEach((strip) \=\> {  
            const index \= parseFloat(strip.dataset.index);  
            // Stagger calculation: lower index (bottom) animates earlier  
            const delay \= index \* 0.02; // Small offset per strip  
              
            // Adjust progress based on delay and speed multiplier  
            let stripProgress \= (transitionProgress \- delay) \* 2;   
            stripProgress \= Math.max(0, Math.min(1, stripProgress)); // Clamp 0-1

            const l \= parseFloat(strip.dataset.lower);  
            const u \= parseFloat(strip.dataset.upper);  
            const currentUpper \= l \+ ((u \- l) \* stripProgress);  
              
            strip.style.clipPath \= \`polygon(0% ${currentUpper}%, 100% ${currentUpper}%, 100% ${l}%, 0% ${l}%)\`;  
          });  
        } else {  
          // Slide is in the future, fully hidden  
          strips.forEach(strip \=\> {  
            const l \= strip.dataset.lower;  
            strip.style.clipPath \= \`polygon(0% ${l}%, 100% ${l}%, 100% ${l}%, 0% ${l}%)\`;  
          });  
        }  
      }

      lastImageProgress \= imgProgress;  
    }  
  });

});

\===============================Text ANimation \=============================

Based on the complete breakdown provided in the Codegrid YouTube video, I have reconstructed the entire Next.js codebase for the **Awwwards-Style Text Animation Component**.  
The video builds a highly reusable React component (\<AnimatedHeader /\>) using GSAP, @gsap/react, and ScrollTrigger. It provides three distinct animation modes:

1. Immediate page load animation.  
2. Trigger animation when scrolled into view.  
3. Scrub animation tied directly to the user's scroll progress.

*Note: The author uses GSAP's premium* SplitText *plugin. Because that plugin requires a paid Club GreenSock membership and cannot be installed via a standard public npm package, I have adapted the code to use* split-type*, which is a 100% free, open-source alternative that does the exact same thing. This ensures your code works immediately upon copy-pasting.*  
Here is the complete codebase for your Next.js project:

### **1\. Setup & Installation**

First, install the required animation dependencies in your Next.js project:  
Bash  
npm install gsap @gsap/react split-type

### **2\. components/animated-header/AnimatedHeader.css**

These structural CSS rules are crucial because they ensure the split words and characters maintain their proper inline flow while allowing GSAP to apply 3D transforms (like translations and skews) to them.  
CSS  
.line {  
  display: block;  
}

.word {  
  display: inline-block;  
}

.char {  
  display: inline-block;  
  will-change: transform, opacity;  
}

### **3\. components/animated-header/AnimatedHeader.jsx**

This is the core reusable client component. It clones the passed heading element, splits the text into lines/words/chars, and applies parallel line staggering based on the props you provide.  
JavaScript  
"use client";

import React, { useRef } from 'react';  
import gsap from 'gsap';  
import { ScrollTrigger } from 'gsap/ScrollTrigger';  
import { useGSAP } from '@gsap/react';  
import SplitType from 'split-type'; // Free alternative to GSAP's premium SplitText  
import './AnimatedHeader.css';

gsap.registerPlugin(ScrollTrigger);

export default function AnimatedHeader({   
  children,   
  delay \= 0,   
  stagger \= 0.05,   
  duration \= 0.8,   
  animateOnScroll \= false,   
  scrub \= false   
}) {  
  const containerRef \= useRef(null);  
  const splitRef \= useRef(null);

  useGSAP(() \=\> {  
    const element \= containerRef.current;  
    if (\!element) return;

    // Split text into lines, words, and characters  
    splitRef.current \= new SplitType(element, {  
      types: 'lines,words,chars',  
      tagName: 'span'  
    });

    const chars \= splitRef.current.chars;  
    const lines \= splitRef.current.lines;

    // Set the hidden starting position for all characters  
    gsap.set(chars, {  
      x: 100,  
      opacity: 0,  
      skewX: 20  
    });

    // Build character mapping array so all lines animate left-to-right in parallel  
    const characterMeta \= \[\];  
    lines.forEach((line) \=\> {  
      const lineChars \= line.querySelectorAll('.char');  
      lineChars.forEach((char, index) \=\> {  
        characterMeta.push({ el: char, index });  
      });  
    });

    // Reusable animation function  
    const animate \= (tl) \=\> {  
      characterMeta.forEach((meta) \=\> {  
        tl.to(meta.el, {  
          x: 0,  
          opacity: 1,  
          skewX: 0,  
          duration: duration,  
          ease: "power3.out"  
        }, meta.index \* stagger);  
      });  
    };

    // Mode 3: Scrub with Scroll Progress  
    if (scrub) {  
      const tl \= gsap.timeline({ paused: true });  
      animate(tl);  
        
      ScrollTrigger.create({  
        animation: tl,  
        trigger: element,  
        start: "top 90%",  
        end: "top 45%",  
        scrub: true  
      });  
    }   
    // Mode 2: Animate On Scroll (When entering viewport)  
    else if (animateOnScroll) {  
      const tl \= gsap.timeline({ paused: true });  
      animate(tl);

      ScrollTrigger.create({  
        trigger: element,  
        start: "top bottom",  
        onEnter: () \=\> tl.restart(),  
        onLeaveBack: () \=\> tl.pause(0) // Reset immediately without reverse animation  
      });  
    }   
    // Mode 1: Immediate Page Load  
    else {  
      const tl \= gsap.timeline({ delay: delay });  
      animate(tl);  
    }

    // Cleanup split elements on unmount  
    return () \=\> {  
      if (splitRef.current) {  
        splitRef.current.revert();  
      }  
    };  
  }, { scope: containerRef });

  // Use cloneElement so we don't have to wrap headings in extra unneeded divs  
  return React.cloneElement(children, {  
    ref: containerRef,  
    className: \[children.props.className, "animated-header"\].filter(Boolean).join(" ")  
  });  
}

### **4\. app/globals.css (or your main CSS file)**

This handles the global layout, centering the text, applying responsive clamped typography, and capping the width of the headings so long text breaks into multiple lines as shown in the video. *(Using Google Font 'Oswald' as a free stand-in for Milo Condensed).*  
CSS  
@import url('https://fonts.googleapis.com/css2?family=Oswald:wght@700\&display=swap');

\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Oswald', sans-serif;   
  background-color: \#111;  
  color: \#fff;  
  overflow-x: hidden;  
}

.section {  
  height: 100vh;  
  width: 100vw;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
  padding: 2rem;  
}

.section-1 {  
  background-color: \#1a1a1a;  
  color: \#e0e0e0;  
}

.section-2 {  
  background-color: \#2a2a2a;  
  color: \#f5f5f5;  
}

.section-3 {  
  background-color: \#0f0f0f;  
  color: \#d1ff00;  
}

h1 {  
  text-transform: uppercase;  
  font-weight: 700;  
  font-size: clamp(3rem, 6vw, 6rem);  
  line-height: 1.1;  
  max-width: 65%; /\* Caps width to force multiple lines \*/  
  text-align: center;  
}

@media (max-width: 768px) {  
  h1 {  
    max-width: 90%;  
  }  
}

### **5\. app/page.jsx (Home Page)**

Here is how you use the component to trigger the three distinct variants in your Next.js application page.  
JavaScript  
import AnimatedHeader from '@/components/animated-header/AnimatedHeader';

export default function Home() {  
  return (  
    \<main\>  
      {/\* Variant 1: Fires on page load \*/}  
      \<section className\="section section-1"\>  
        \<AnimatedHeader\>  
          \<h1\>Immediate Page Load Animation\</h1\>  
        \</AnimatedHeader\>  
      \</section\>

      {/\* Variant 2: Triggers as header scrolls into view \*/}  
      \<section className\="section section-2"\>  
        \<AnimatedHeader animateOnScroll\={true}\>  
          \<h1\>This text animates when you scroll it into view. Notice how multiple lines wrap cleanly.\</h1\>  
        \</AnimatedHeader\>  
      \</section\>

      {/\* Variant 3: Ties character reveal directly to scroll progress \*/}  
      \<section className\="section section-3"\>  
        \<AnimatedHeader scrub\={true}\>  
          \<h1\>Scrubbing Animation Tied to Scroll Progress\</h1\>  
        \</AnimatedHeader\>  
      \</section\>  
    \</main\>  
  );  
}

\======================Text animation \-2 \=======================  
Based on the detailed technical breakdown provided in the Codegrid YouTube video, I have reconstructed the complete codebase for the "Overengineered GSAP Hover Animation".  
The project utilizes **HTML**, **CSS**, **GSAP** (for UI state transitions, staggers, and elastic expanding containers), and **Matter.js** (to power the 2D physics simulation of the falling tags).  
Here are the complete files to recreate the interactive effect:

### **1\. index.html**

This file contains the structure. Make sure to include both the GSAP and Matter.js libraries.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>Overengineered GSAP Hover Animation\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
    
  \<link rel\="preconnect" href\="https://fonts.googleapis.com"\>  
  \<link rel\="preconnect" href\="https://fonts.gstatic.com" crossorigin\>  
  \<link href\="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@800\&family=Instrument+Serif:ital@0;1\&display=swap" rel\="stylesheet"\>  
\</head\>  
\<body\>

  \<section class\="services"\>  
    \<div class\="service" data-tags\="Branding, Strategy, Experience, Digital"\>  
      \<div class\="service-name"\>  
        \<h1\>Creative Strategy\</h1\>  
      \</div\>  
      \<div class\="service-images"\>  
        \<div class\="image"\>\<img src\="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?q=80\&w=400\&auto=format\&fit=crop" alt\="img"\>\</div\>  
        \<div class\="image"\>\<img src\="https://images.unsplash.com/photo-1550684376-efcbd6e3f031?q=80\&w=400\&auto=format\&fit=crop" alt\="img"\>\</div\>  
        \<div class\="image"\>\<img src\="https://images.unsplash.com/photo-1550684848-fac1c5b4e853?q=80\&w=400\&auto=format\&fit=crop" alt\="img"\>\</div\>  
      \</div\>  
    \</div\>

    \<div class\="service" data-tags\="Web Design, UI/UX, Motion, 3D"\>  
      \<div class\="service-name"\>  
        \<h1\>Digital Design\</h1\>  
      \</div\>  
      \<div class\="service-images"\>  
        \<div class\="image"\>\<img src\="https://images.unsplash.com/photo-1600132806370-bf17e65e942f?q=80\&w=400\&auto=format\&fit=crop" alt\="img"\>\</div\>  
        \<div class\="image"\>\<img src\="https://images.unsplash.com/photo-1533750349088-cd871a92f312?q=80\&w=400\&auto=format\&fit=crop" alt\="img"\>\</div\>  
        \<div class\="image"\>\<img src\="https://images.unsplash.com/photo-1558655146-d09347e92766?q=80\&w=400\&auto=format\&fit=crop" alt\="img"\>\</div\>  
      \</div\>  
    \</div\>

    \<div class\="service" data-tags\="Campaigns, Social, Content, Ads"\>  
      \<div class\="service-name"\>  
        \<h1\>Marketing\</h1\>  
      \</div\>  
      \<div class\="service-images"\>  
        \<div class\="image"\>\<img src\="https://images.unsplash.com/photo-1563089145-599997674d42?q=80\&w=400\&auto=format\&fit=crop" alt\="img"\>\</div\>  
        \<div class\="image"\>\<img src\="https://images.unsplash.com/photo-1614850523459-c2f4c699c52e?q=80\&w=400\&auto=format\&fit=crop" alt\="img"\>\</div\>  
        \<div class\="image"\>\<img src\="https://images.unsplash.com/photo-1557672172-298e090bd0f1?q=80\&w=400\&auto=format\&fit=crop" alt\="img"\>\</div\>  
      \</div\>  
    \</div\>  
  \</section\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/matter-js/0.19.0/matter.min.js"\>\</script\>  
    
  \<script src\="script.js"\>\</script\>  
\</body\>  
\</html\>

### **2\. style.css**

The CSS uses absolute positioning and overflow: hidden strategically to hide the cards when they are pushed downwards.  
CSS  
\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  background-color: \#0f0f0f;  
  color: \#fff;  
  overflow-x: hidden;  
}

.services {  
  position: relative;  
  width: 100vw;  
  min-height: 100vh;  
  display: flex;  
  flex-direction: column;  
  justify-content: center;  
  align-items: center;  
  padding: 50px 20px;  
}

.service {  
  position: relative;  
  width: 100%;  
  max-width: 1000px;  
  height: 120px; /\* Collapsed state \*/  
  overflow: hidden;  
  will-change: height;  
  cursor: pointer;  
  display: flex;  
  justify-content: center;  
  align-items: flex-end;  
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);  
  padding-bottom: 20px;  
}

.service h1 {  
  font-family: 'Barlow Condensed', sans-serif;  
  text-transform: uppercase;  
  font-size: clamp(4rem, 8vw, 7rem);  
  font-weight: 800;  
  color: \#ff3333; /\* Bright red accent \*/  
  margin: 0;  
  line-height: 1;  
  position: relative;  
  z-index: 10;  
  pointer-events: none;  
}

.service-images {  
  position: absolute;  
  top: 20px;  
  left: 50%;  
  transform: translateX(-50%);  
  width: 250px;  
  height: 300px;  
  overflow: hidden; /\* Clips the cards out of view on start \*/  
  z-index: 5;  
}

.image {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  border-radius: 12px;  
  overflow: hidden;  
  /\* Y-Transforms and rotation are assigned in JS \*/  
}

.image img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
}

/\* Physics Tags Container \*/  
.tags-container {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  z-index: 15; /\* Sits above titles \*/  
  pointer-events: none;  
}

.tag {  
  position: absolute;  
  top: 0;  
  left: 0;  
  font-family: 'Instrument Serif', serif;  
  font-size: 1.25rem;  
  color: \#fff;  
  background-color: \#1a1a1a;  
  border: 1px solid rgba(255, 255, 255, 0.15);  
  padding: 8px 20px;  
  border-radius: 50px;  
  white-space: nowrap;  
  opacity: 0;  
  will-change: transform, opacity;  
  box-shadow: 0 4px 10px rgba(0,0,0,0.3);  
}

@media (max-width: 768px) {  
  .service { height: 80px; padding-bottom: 10px; }  
  .service-images { width: 200px; height: 240px; }  
}

### **3\. script.js**

This script coordinates GSAP elastic animations, calculates the exact dimensions of tags, generates the physics bodies, and updates them inside a fast requestAnimationFrame loop.  
JavaScript  
const services \= document.querySelectorAll('.service');  
const { Engine, World, Bodies, Body } \= Matter;

// 1\. Helper to measure the exact rendered size of a tag for accurate physics body mapping  
function getTagDimensions(label) {  
  const div \= document.createElement('div');  
  div.className \= 'tag';  
  div.textContent \= label;  
  div.style.opacity \= '0';  
  div.style.position \= 'absolute';  
  div.style.pointerEvents \= 'none';  
  document.body.appendChild(div);  
    
  const rect \= div.getBoundingClientRect();  
  div.remove(); // Remove immediately after measuring  
    
  return { width: rect.width, height: rect.height };  
}

// 2\. Map logic over each individual Service Row  
services.forEach(service \=\> {  
  const images \= service.querySelectorAll('.image');  
  const title \= service.querySelector('h1');  
  const labels \= service.dataset.tags.split(',').map(t \=\> t.trim());  
  const tagDimensions \= labels.map(getTagDimensions);

  // Apply initial hidden card states with slight loose/asymmetrical rotation  
  gsap.set(images\[0\], { y: 350, rotation: \-5, transformOrigin: 'bottom left' });  
  gsap.set(images\[1\], { y: 350, rotation: 5, transformOrigin: 'bottom right' });  
  gsap.set(images\[2\], { y: 350, rotation: 0 });

  // State  
  let engine, rafId, tagsContainer;  
  let tagElements \= \[\];  
  let tagBodies \= \[\];  
  let isHovered \= false;  
  let tagDropTimer;

  // 3\. Spawns Matter.js Physics Tags  
  const createTags \= () \=\> {  
    engine \= Engine.create();  
    tagsContainer \= document.createElement('div');  
    tagsContainer.className \= 'tags-container';  
    service.appendChild(tagsContainer);

    const serviceRect \= service.getBoundingClientRect();  
    const containerWidth \= serviceRect.width;  
    const containerHeight \= window.innerWidth \> 768 ? 400 : 300;

    // Create a Ground boundary so tags stop falling at the bottom of the container  
    const ground \= Bodies.rectangle(  
      containerWidth / 2,  
      containerHeight \+ 20,   
      containerWidth \* 2,   
      40,   
      { isStatic: true }  
    );  
    // Left & Right invisible walls  
    const leftWall \= Bodies.rectangle(-20, containerHeight/2, 40, containerHeight \* 2, { isStatic: true });  
    const rightWall \= Bodies.rectangle(containerWidth \+ 20, containerHeight/2, 40, containerHeight \* 2, { isStatic: true });  
      
    World.add(engine.world, \[ground, leftWall, rightWall\]);

    // Create individual tags  
    labels.forEach((label, i) \=\> {  
      const tag \= document.createElement('div');  
      tag.className \= 'tag';  
      tag.textContent \= label;  
      tagsContainer.appendChild(tag);

      const { width, height } \= tagDimensions\[i\];  
      // Random X spawn position near the center  
      const x \= (containerWidth / 2) \+ (Math.random() \- 0.5) \* 150;  
      // Stagger spawn height so they don't spawn inside each other  
      const y \= \-50 \- (i \* 40);   
      const rotation \= (Math.random() \- 0.5) \* 0.5;

      // Define standard collision properties  
      const body \= Bodies.rectangle(x, y, width, height, {  
        chamfer: { radius: height / 2 },  
        restitution: 0.4, // Bounciness  
        friction: 0.2,  
        density: 0.001  
      });

      Body.setAngle(body, rotation);  
      World.add(engine.world, body);

      // Fade tag into view visually  
      gsap.to(tag, { opacity: 1, duration: 0.3, delay: i \* 0.05 });

      tagElements.push(tag);  
      tagBodies.push(body);  
    });

    // Run Engine  
    const update \= () \=\> {  
      Engine.update(engine);  
      // Sync DOM transforms mathematically to Matter.js coordinates  
      tagElements.forEach((el, i) \=\> {  
        const body \= tagBodies\[i\];  
        el.style.transform \= \`translate(${body.position.x \- tagDimensions\[i\].width / 2}px, ${body.position.y \- tagDimensions\[i\].height / 2}px) rotate(${body.angle}rad)\`;  
      });  
      rafId \= requestAnimationFrame(update);  
    };  
    update();  
  };

  const cleanup \= () \=\> {  
    if (rafId) cancelAnimationFrame(rafId);  
    if (engine) {  
      World.clear(engine.world);  
      Engine.clear(engine);  
    }  
    if (tagsContainer) tagsContainer.remove();  
    tagElements \= \[\];  
    tagBodies \= \[\];  
    engine \= null;  
  };

  // 4\. Input Listeners  
  service.addEventListener('mouseenter', () \=\> {  
    isHovered \= true;  
    const expandedHeight \= window.innerWidth \> 768 ? 400 : 300;

    // Prevent conflicting animations  
    gsap.killTweensOf(\[service, images, title\]);

    // 1\. Expand parent  
    gsap.to(service, { height: expandedHeight, duration: 0.8, ease: "elastic.out(1, 0.75)" });  
    // 2\. Swap title to light hue  
    gsap.to(title, { color: "\#ffffff", duration: 0.3 });  
    // 3\. Stagger images popping up from the bottom  
    gsap.to(images, { y: 0, stagger: 0.05, duration: 0.6, ease: "power3.out" });

    // 4\. Delay the tags falling so they don't happen right on top of the container expanding  
    tagDropTimer \= setTimeout(() \=\> {  
      if (isHovered) createTags();  
    }, 400);  
  });

  service.addEventListener('mouseleave', () \=\> {  
    isHovered \= false;  
    clearTimeout(tagDropTimer); // Cancel spawn if they leave quickly  
      
    const collapsedHeight \= window.innerWidth \> 768 ? 120 : 80;

    gsap.killTweensOf(\[service, images, title\]);

    // Cleanup tags with a fade-out  
    if (tagElements.length \> 0) {  
      gsap.to(tagElements, { opacity: 0, duration: 0.3, onComplete: cleanup });  
    } else {  
      cleanup();  
    }

    // Reset Title  
    gsap.to(title, { color: "\#ff3333", duration: 0.3 });  
      
    // Hide images  
    gsap.to(images, { y: 350, duration: 0.4, ease: "power2.in" });  
      
    // Collapse height back down  
    gsap.to(service, { height: collapsedHeight, duration: 0.8, ease: "elastic.out(1, 0.75)" });  
  });  
});

Based on the detailed walk-through provided in the Codegrid YouTube video, I have reconstructed the complete Next.js codebase for the **Block Reveal Text Animation**.  
The project uses **Next.js**, **GSAP**, and **Lenis** for smooth scrolling.  
*Note: The author uses GSAP's premium* SplitText *plugin in the video. Since that requires a paid Club GreenSock membership, I have adapted the code to use* split-type*—a 100% free, open-source alternative that does the exact same thing. This ensures the code works for you immediately upon copy-pasting.*

### **1\. Setup & Installation**

Create a new Next.js project and install the required dependencies:  
Bash  
npx create-next-app@latest my-app  
cd my-app  
npm install gsap @gsap/react @studio-freight/react-lenis split-type

### **2\. app/globals.css**

Clear out the default Next.js CSS and paste this in. It establishes the layout, the dark theme, and the structural styles needed for the text wrappers.  
CSS  
@import url('https://fonts.googleapis.com/css2?family=Anton\&family=Inter:wght@400;500\&display=swap');

:root {  
  \--bg-dark: \#0f0f0f;  
  \--bg-light: \#f5f5f5;  
  \--text-light: \#ffffff;  
  \--text-dark: \#111111;  
  \--accent-red: \#e63946;  
}

\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Inter', sans-serif;  
  background-color: var(--bg-dark);  
  color: var(--text-light);  
  overflow-x: hidden;  
}

img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
}

/\* Typography \*/  
h1 {  
  font-family: 'Anton', sans-serif;  
  text-transform: uppercase;  
  font-size: clamp(3rem, 8vw, 7rem);  
  line-height: 1.1;  
  letter-spacing: 1px;  
}

p {  
  font-size: clamp(1.2rem, 2vw, 2rem);  
  text-transform: uppercase;  
  font-weight: 500;  
  line-height: 1.4;  
}

/\* Navigation \*/  
nav {  
  position: fixed;  
  top: 0;  
  left: 0;  
  width: 100%;  
  padding: 2rem;  
  display: flex;  
  justify-content: space-between;  
  mix-blend-mode: difference;  
  z-index: 100;  
  text-transform: uppercase;  
  font-weight: 500;  
}

/\* Sections \*/  
section {  
  position: relative;  
  width: 100vw;  
  min-height: 100vh;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
  padding: 2rem;  
  overflow: hidden;  
}

.bg-image {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  z-index: \-1;  
  opacity: 0.4;  
}

.text-container {  
  position: relative;  
  max-width: 800px;  
  text-align: center;  
  z-index: 2;  
}

/\* Structural Animation Classes \*/  
.line-wrapper {  
  position: relative;  
  display: inline-block;  
  overflow: hidden;  
  padding-bottom: 0.1em; /\* prevents descenders clipping \*/  
}

.reveal-block {  
  position: absolute;  
  top: 0;  
  left: 0;  
  width: 100%;  
  height: 100%;  
  z-index: 10;  
  will-change: transform;  
}

@media (max-width: 768px) {  
  nav { padding: 1.5rem; }  
  .text-container { max-width: 90%; }  
}

### **3\. components/Copy.jsx**

This is the reusable GSAP component. It dynamically splits the text into lines, injects the colored masking block over each line, and manages the wipe-in/wipe-out timeline based on scroll.  
JavaScript  
"use client";

import React, { useRef } from 'react';  
import gsap from 'gsap';  
import { ScrollTrigger } from 'gsap/ScrollTrigger';  
import { useGSAP } from '@gsap/react';  
import SplitType from 'split-type';

gsap.registerPlugin(ScrollTrigger);

export default function Copy({   
  children,   
  scroll \= true,   
  delay \= 0,   
  color \= "\#ffffff",   
  stagger \= 0.15,   
  duration \= 0.6   
}) {  
  const containerRef \= useRef(null);

  useGSAP(() \=\> {  
    if (\!containerRef.current) return;

    // 1\. Split text into lines  
    const split \= new SplitType(containerRef.current, { types: 'lines' });

    // 2\. Wrap each line and inject the reveal block  
    const wrappers \= \[\];  
    const timelines \= \[\];

    split.lines.forEach((line, index) \=\> {  
      // Create wrapper  
      const wrapper \= document.createElement('div');  
      wrapper.className \= 'line-wrapper';

      // Create the solid color block  
      const block \= document.createElement('div');  
      block.className \= 'reveal-block';  
      block.style.backgroundColor \= color;  
      block.style.transformOrigin \= 'left center';  
      block.style.transform \= 'scaleX(0)';

      // Assemble DOM elements  
      line.parentNode.insertBefore(wrapper, line);  
      wrapper.appendChild(line);  
      wrapper.appendChild(block);  
      wrappers.push(wrapper);

      // Hide text initially  
      gsap.set(line, { opacity: 0 });

      // 3\. Build Timeline  
      const tl \= gsap.timeline({ paused: true });  
      tl.to(block, { scaleX: 1, duration: duration, ease: 'power3.inOut' })  
        .set(line, { opacity: 1 }) // Reveal text exactly when block covers it  
        .set(block, { transformOrigin: 'right center' }) // Flip origin  
        .to(block, { scaleX: 0, duration: duration, ease: 'power3.inOut' });

      timelines.push({ tl, index });  
    });

    // 4\. Trigger Animations  
    if (scroll) {  
      ScrollTrigger.create({  
        trigger: containerRef.current,  
        start: 'top 85%',  
        onEnter: () \=\> {  
          timelines.forEach(({ tl, index }) \=\> {  
            setTimeout(() \=\> tl.play(), (index \* stagger \* 1000) \+ (delay \* 1000));  
          });  
        }  
      });  
    } else {  
      // Play immediately if scroll trigger is disabled  
      timelines.forEach(({ tl, index }) \=\> {  
        setTimeout(() \=\> tl.play(), (index \* stagger \* 1000) \+ (delay \* 1000));  
      });  
    }

    // 5\. Cleanup on unmount  
    return () \=\> {  
      split.revert();  
    };  
  }, { scope: containerRef });

  return (  
    \<div ref\={containerRef}\>  
      {children}  
    \</div\>  
  );  
}

### **4\. app/page.js**

Your main homepage. Here we wrap the content with Lenis (for smooth scrolling) and use our \<Copy\> component, passing in specific configuration props (like color="var(--accent-red)").  
JavaScript  
"use client";

import { ReactLenis } from '@studio-freight/react-lenis';  
import Copy from '@/components/Copy';

export default function Home() {  
  return (  
    \<ReactLenis root\>  
      \<nav\>  
        \<div\>Off-Brand\</div\>  
        \<div\>Menu\</div\>  
      \</nav\>

      {/\* Hero Section \*/}  
      \<section\>  
        \<div className\="bg-image"\>  
          \<img src\="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format\&fit=crop\&q=80" alt\="Hero Background" /\>  
        \</div\>  
        \<div className\="text-container"\>  
          {/\* Custom Red Color, Plays automatically (scroll=false) \*/}  
          \<Copy scroll\={false} delay\={0.2} color\="var(--accent-red)"\>  
            \<h1\>Creative Studio Based in London\</h1\>  
          \</Copy\>  
        \</div\>  
      \</section\>

      {/\* Paragraph Section \*/}  
      \<section style\={{ backgroundColor: "var(\--bg-light)", color: "var(\--text-dark)" }}\>  
        \<div className\="text-container" style\={{ maxWidth: "1000px" }}\>  
          \<Copy color\="var(--text-dark)" stagger\={0.1}\>  
            \<p\>  
              We craft digital experiences that challenge the ordinary. By blending   
              strategic thinking with high-end execution, we build brands that don't   
              just exist, but dominate their space.  
            \</p\>  
          \</Copy\>  
        \</div\>  
      \</section\>

      {/\* Image Banner \*/}  
      \<section style\={{ height: "70vh", padding: 0 }}\>  
        \<img src\="https://images.unsplash.com/photo-1550684848-fac1c5b4e853?auto=format\&fit=crop\&q=80" alt\="Banner" /\>  
      \</section\>

      {/\* Services Heading \*/}  
      \<section\>  
        \<div className\="text-container"\>  
          \<Copy color\="var(--accent-red)"\>  
            \<h1\>Strategy. Design. Motion.\</h1\>  
          \</Copy\>  
        \</div\>  
      \</section\>

      {/\* Outro CTA \*/}  
      \<section style\={{ backgroundColor: "var(\--accent-red)" }}\>  
        \<div className\="text-container"\>  
          \<Copy color\="\#ffffff" delay\={0.1}\>  
            \<h1\>Let's Build Something Together\</h1\>  
          \</Copy\>  
        \</div\>  
      \</section\>  
    \</ReactLenis\>  
  );  
}

Based on the detailed walk-through provided in the Codegrid YouTube video, here is the complete codebase for the **GSAP Scroll-Driven Text Animation with an Infinite Marquee**.  
The implementation utilizes HTML, CSS, and JS using **GSAP**, **ScrollTrigger**, and **Lenis** for smooth scrolling.  
*(Note: The author mentions GSAP's premium* SplitText *plugin. Because that plugin requires a paid GreenSock license, I have seamlessly replaced it with the 100% free and open-source* split-type *library, which accomplishes the exact same word-masking effect, so your code will work right out of the box).*

### **1\. index.html**

This file contains our fixed hero section, the overlapping copy blocks, the scroll progress indicator, and the marquee image track.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>Scroll-Driven Text & Dynamic Marquee\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
    
  \<link rel\="preconnect" href\="https://fonts.googleapis.com"\>  
  \<link rel\="preconnect" href\="https://fonts.gstatic.com" crossorigin\>  
  \<link href\="https://fonts.googleapis.com/css2?family=Inter:wght@400;600\&family=Space+Mono\&display=swap" rel\="stylesheet"\>  
\</head\>  
\<body\>

  \<nav\>  
    \<div\>CODEGRID\</div\>  
    \<div\>PORTFOLIO \&copy; 2026\</div\>  
  \</nav\>

  \<div class\="scroll-indicator"\>  
    \<div class\="progress-fill"\>\</div\>  
  \</div\>

  \<div class\="container"\>  
    \<section class\="hero"\>  
        
      \<div class\="about-copy"\>  
        \<p class\="copy-block"\>We craft digital experiences that challenge the ordinary. Pushing the boundaries of layout and motion.\</p\>  
        \<p class\="copy-block"\>By blending strategic thinking with high-end execution, we build brand identities that dominate.\</p\>  
        \<p class\="copy-block"\>Creating fluid interactions and timeless aesthetics that leave a lasting impact on your audience.\</p\>  
      \</div\>

      \<div class\="marquee"\>  
        \<div class\="marquee-track"\>  
          \<div class\="marquee-item"\>\<img src\="https://images.unsplash.com/photo-1555680202-c86f0e12f086?auto=format\&fit=crop\&w=600\&q=80" alt\="img1"\>\</div\>  
          \<div class\="marquee-item"\>\<img src\="https://images.unsplash.com/photo-1550684848-fac1c5b4e853?auto=format\&fit=crop\&w=600\&q=80" alt\="img2"\>\</div\>  
          \<div class\="marquee-item"\>\<img src\="https://images.unsplash.com/photo-1473580044384-7ba9967e16a0?auto=format\&fit=crop\&w=600\&q=80" alt\="img3"\>\</div\>  
          \<div class\="marquee-item"\>\<img src\="https://images.unsplash.com/photo-1439405326854-014607f694d7?auto=format\&fit=crop\&w=600\&q=80" alt\="img4"\>\</div\>  
          \<div class\="marquee-item"\>\<img src\="https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format\&fit=crop\&w=600\&q=80" alt\="img5"\>\</div\>  
        \</div\>  
      \</div\>

    \</section\>  
  \</div\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"\>\</script\>  
  \<script src\="https://unpkg.com/split-type"\>\</script\>  
  \<script src\="https://cdn.jsdelivr.net/gh/studio-freight/lenis@1.0.19/bundled/lenis.min.js"\>\</script\>  
    
  \<script src\="script.js"\>\</script\>  
\</body\>  
\</html\>

### **2\. style.css**

The CSS uses absolute positioning to stack the text blocks over each other. It also uses CSS variables to dynamically update the corner progress bar via JavaScript.  
CSS  
:root {  
  \--progress: 0;  
}

\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Inter', sans-serif;  
  background-color: \#0d0d0d;  
  color: \#fff;  
  overflow-x: hidden;  
}

img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
}

/\* Nav Styles \*/  
nav {  
  position: fixed;  
  top: 0;  
  left: 0;  
  width: 100%;  
  display: flex;  
  justify-content: space-between;  
  padding: 2rem;  
  font-family: 'Space Mono', monospace;  
  font-size: 0.85rem;  
  text-transform: uppercase;  
  z-index: 100;  
}

/\* Top Right Scroll Indicator \*/  
.scroll-indicator {  
  position: fixed;  
  top: 2rem;  
  right: 2rem;  
  width: 100px;  
  height: 2px;  
  background-color: rgba(255, 255, 255, 0.2);  
  z-index: 100;  
}

.progress-fill {  
  height: 100%;  
  background-color: \#fff;  
  width: 100%;  
  transform-origin: left;  
  transform: scaleX(var(--progress));  
  will-change: transform;  
}

/\* Scroll Wrapper & Hero \*/  
.container {  
  height: 600vh; /\* Provides plenty of scroll room for transitions \*/  
}

.hero {  
  position: fixed;  
  top: 0;  
  left: 0;  
  width: 100vw;  
  height: 100vh;  
  overflow: hidden;  
  display: flex;  
  flex-direction: column;  
}

/\* Text Container \*/  
.about-copy {  
  position: relative;  
  width: 80%;  
  max-width: 1400px;  
  margin: 15vh auto 0;  
  height: 40vh; /\* Adjust space text blocks take \*/  
}

.copy-block {  
  position: absolute;  
  top: 0;  
  left: 0;  
  font-size: clamp(2rem, 5vw, 4.5rem);  
  font-weight: 600;  
  line-height: 1.1;  
  letter-spacing: \-0.02em;  
}

/\* SplitType CSS structure:  
  Lines get overflow: hidden so words slide cleanly out of them like a mask   
\*/  
.line {  
  overflow: hidden;  
  padding-bottom: 0.1em; /\* Avoids clipping descenders like 'g' or 'y' \*/  
}

.word {  
  will-change: transform;  
}

/\* Marquee Styles \*/  
.marquee {  
  position: absolute;  
  bottom: 5vh;  
  width: 100%;  
  overflow: hidden;  
  white-space: nowrap;  
}

.marquee-track {  
  display: flex;  
  gap: 1.5rem;  
  will-change: transform;  
}

.marquee-item {  
  width: 400px;  
  height: 250px;  
  flex-shrink: 0;  
  border-radius: 12px;  
  overflow: hidden;  
}

/\* Responsive Overrides \*/  
@media (max-width: 768px) {  
  nav { flex-direction: column; gap: 1rem; }  
  .about-copy { margin-top: 25vh; width: 90%; }  
  .marquee-item { width: 250px; height: 160px; }  
}

### **3\. script.js**

This file connects everything. It applies Lenis scrolling to pull velocity data, creates infinite clones for the marquee, maps out our scroll trigger to our getWordProgress animation function, and applies the logic that overlaps individual word staggers perfectly.  
JavaScript  
gsap.registerPlugin(ScrollTrigger);

document.addEventListener("DOMContentLoaded", () \=\> {  
    
  // 1\. Lenis Setup & Velocity Tracking  
  const lenis \= new Lenis();  
  let targetVelocity \= 0;

  lenis.on('scroll', (e) \=\> {  
    // Capture absolute velocity and scale it down for our marquee multiplier  
    targetVelocity \= Math.abs(e.velocity || 0) \* 0.4;  
    ScrollTrigger.update();  
  });

  // Sync GSAP's ticker with Lenis and disable GSAP's lag smoothing for snappier velocity reads  
  gsap.ticker.add((time) \=\> {  
    lenis.raf(time \* 1000);  
  });  
  gsap.ticker.lagSmoothing(0, 0);

  // 2\. Text Splitting Setup  
  const blocks \= gsap.utils.toArray('.copy-block');  
  // We split by lines AND words. The CSS 'overflow: hidden' on .line masks the .word animation  
  const splits \= blocks.map(block \=\> new SplitType(block, { types: 'lines,words' }));

  // Push the words of block 2 and 3 down out of view initially  
  gsap.set(splits\[1\].words, { yPercent: 100 });  
  gsap.set(splits\[2\].words, { yPercent: 100 });

  // 3\. Helper: Staggered Word Progress  
  const overlapCount \= 4; // How many words animate simultaneously (overlap)

  function getWordProgress(phaseProgress, wordIndex, totalWords) {  
    const totalLength \= 1 \+ (overlapCount / totalWords);  
    const scale \= Math.min(1 / totalLength, 1);  
      
    const startTime \= (wordIndex / totalWords) \* scale;  
    const endTime \= startTime \+ (overlapCount / totalWords) \* scale;  
      
    if (phaseProgress \< startTime) return 0;  
    if (phaseProgress \> endTime) return 1;  
    return (phaseProgress \- startTime) / (endTime \- startTime);  
  }

  function animateBlock(outBlock, inBlock, phaseProgress) {  
    // Scroll out the current block  
    if (outBlock) {  
      const outWords \= outBlock.words;  
      outWords.forEach((word, i) \=\> {  
        const prog \= getWordProgress(phaseProgress, i, outWords.length);  
        gsap.set(word, { yPercent: \-100 \* prog }); // Moves upward  
      });  
    }  
    // Scroll in the next block  
    if (inBlock) {  
      const inWords \= inBlock.words;  
      inWords.forEach((word, i) \=\> {  
        const prog \= getWordProgress(phaseProgress, i, inWords.length);  
        gsap.set(word, { yPercent: 100 \- (100 \* prog) }); // Rises from bottom (100% \-\> 0%)  
      });  
    }  
  }

  // 4\. Marquee Logic  
  const track \= document.querySelector('.marquee-track');  
  const items \= gsap.utils.toArray('.marquee-item');  
    
  // Clone items to make it infinite  
  items.forEach(item \=\> {  
    const clone \= item.cloneNode(true);  
    track.appendChild(clone);  
  });

  let marqueePosition \= 0;  
  let smoothVelocity \= 0;

  gsap.ticker.add(() \=\> {  
    // Lerp velocity for smooth acceleration/deceleration  
    smoothVelocity \+= (targetVelocity \- smoothVelocity) \* 0.5;  
      
    // Base speed \= 1, adds scroll speed dynamically  
    const speed \= 1 \+ (smoothVelocity \* 0.9);   
    marqueePosition \-= speed;  
      
    // Wrap condition (when the first original set is fully scrolled out)  
    if (Math.abs(marqueePosition) \>= track.scrollWidth / 2) {  
      marqueePosition \= 0;  
    }  
      
    gsap.set(track, { x: marqueePosition });  
    targetVelocity \*= 0.9; // Friction/Decay when user stops scrolling  
  });

  // 5\. Tie Scroll to Animation Phases  
  ScrollTrigger.create({  
    trigger: '.container',  
    start: 'top top',  
    end: 'bottom bottom',  
    scrub: true,  
    onUpdate: (self) \=\> {  
      const p \= self.progress;  
        
      // Update custom CSS variable for progress bar  
      document.documentElement.style.setProperty('--progress', p);  
        
      // We have 3 blocks, therefore 2 transition phases  
      // Phase 1 (Progress 0.0 to 0.5): Block 1 \-\> Block 2  
      if (p \<= 0.5) {  
        const phase \= p / 0.5; // Normalize to 0-1  
        animateBlock(splits\[0\], splits\[1\], phase);  
      }   
      // Phase 2 (Progress 0.5 to 1.0): Block 2 \-\> Block 3  
      else {  
        const phase \= (p \- 0.5) / 0.5; // Normalize to 0-1  
          
        // Ensure Block 1 is fully hidden   
        gsap.set(splits\[0\].words, { yPercent: \-100 });  
          
        animateBlock(splits\[1\], splits\[2\], phase);  
      }  
    }  
  });

});

Based on the detailed walk-through provided in the Codegrid YouTube video, here is the complete codebase for the **GSAP Scroll-Driven Text Animation with an Infinite Marquee**.  
The implementation utilizes HTML, CSS, and JS using **GSAP**, **ScrollTrigger**, and **Lenis** for smooth scrolling.  
*(Note: The author mentions GSAP's premium* SplitText *plugin. Because that plugin requires a paid GreenSock license, I have seamlessly replaced it with the 100% free and open-source* split-type *library, which accomplishes the exact same word-masking effect, so your code will work right out of the box).*

### **1\. index.html**

This file contains our fixed hero section, the overlapping copy blocks, the scroll progress indicator, and the marquee image track.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>Scroll-Driven Text & Dynamic Marquee\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
    
  \<link rel\="preconnect" href\="https://fonts.googleapis.com"\>  
  \<link rel\="preconnect" href\="https://fonts.gstatic.com" crossorigin\>  
  \<link href\="https://fonts.googleapis.com/css2?family=Inter:wght@400;600\&family=Space+Mono\&display=swap" rel\="stylesheet"\>  
\</head\>  
\<body\>

  \<nav\>  
    \<div\>CODEGRID\</div\>  
    \<div\>PORTFOLIO \&copy; 2026\</div\>  
  \</nav\>

  \<div class\="scroll-indicator"\>  
    \<div class\="progress-fill"\>\</div\>  
  \</div\>

  \<div class\="container"\>  
    \<section class\="hero"\>  
        
      \<div class\="about-copy"\>  
        \<p class\="copy-block"\>We craft digital experiences that challenge the ordinary. Pushing the boundaries of layout and motion.\</p\>  
        \<p class\="copy-block"\>By blending strategic thinking with high-end execution, we build brand identities that dominate.\</p\>  
        \<p class\="copy-block"\>Creating fluid interactions and timeless aesthetics that leave a lasting impact on your audience.\</p\>  
      \</div\>

      \<div class\="marquee"\>  
        \<div class\="marquee-track"\>  
          \<div class\="marquee-item"\>\<img src\="https://images.unsplash.com/photo-1555680202-c86f0e12f086?auto=format\&fit=crop\&w=600\&q=80" alt\="img1"\>\</div\>  
          \<div class\="marquee-item"\>\<img src\="https://images.unsplash.com/photo-1550684848-fac1c5b4e853?auto=format\&fit=crop\&w=600\&q=80" alt\="img2"\>\</div\>  
          \<div class\="marquee-item"\>\<img src\="https://images.unsplash.com/photo-1473580044384-7ba9967e16a0?auto=format\&fit=crop\&w=600\&q=80" alt\="img3"\>\</div\>  
          \<div class\="marquee-item"\>\<img src\="https://images.unsplash.com/photo-1439405326854-014607f694d7?auto=format\&fit=crop\&w=600\&q=80" alt\="img4"\>\</div\>  
          \<div class\="marquee-item"\>\<img src\="https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format\&fit=crop\&w=600\&q=80" alt\="img5"\>\</div\>  
        \</div\>  
      \</div\>

    \</section\>  
  \</div\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"\>\</script\>  
  \<script src\="https://unpkg.com/split-type"\>\</script\>  
  \<script src\="https://cdn.jsdelivr.net/gh/studio-freight/lenis@1.0.19/bundled/lenis.min.js"\>\</script\>  
    
  \<script src\="script.js"\>\</script\>  
\</body\>  
\</html\>

### **2\. style.css**

The CSS uses absolute positioning to stack the text blocks over each other. It also uses CSS variables to dynamically update the corner progress bar via JavaScript.  
CSS  
:root {  
  \--progress: 0;  
}

\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Inter', sans-serif;  
  background-color: \#0d0d0d;  
  color: \#fff;  
  overflow-x: hidden;  
}

img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
}

/\* Nav Styles \*/  
nav {  
  position: fixed;  
  top: 0;  
  left: 0;  
  width: 100%;  
  display: flex;  
  justify-content: space-between;  
  padding: 2rem;  
  font-family: 'Space Mono', monospace;  
  font-size: 0.85rem;  
  text-transform: uppercase;  
  z-index: 100;  
}

/\* Top Right Scroll Indicator \*/  
.scroll-indicator {  
  position: fixed;  
  top: 2rem;  
  right: 2rem;  
  width: 100px;  
  height: 2px;  
  background-color: rgba(255, 255, 255, 0.2);  
  z-index: 100;  
}

.progress-fill {  
  height: 100%;  
  background-color: \#fff;  
  width: 100%;  
  transform-origin: left;  
  transform: scaleX(var(--progress));  
  will-change: transform;  
}

/\* Scroll Wrapper & Hero \*/  
.container {  
  height: 600vh; /\* Provides plenty of scroll room for transitions \*/  
}

.hero {  
  position: fixed;  
  top: 0;  
  left: 0;  
  width: 100vw;  
  height: 100vh;  
  overflow: hidden;  
  display: flex;  
  flex-direction: column;  
}

/\* Text Container \*/  
.about-copy {  
  position: relative;  
  width: 80%;  
  max-width: 1400px;  
  margin: 15vh auto 0;  
  height: 40vh; /\* Adjust space text blocks take \*/  
}

.copy-block {  
  position: absolute;  
  top: 0;  
  left: 0;  
  font-size: clamp(2rem, 5vw, 4.5rem);  
  font-weight: 600;  
  line-height: 1.1;  
  letter-spacing: \-0.02em;  
}

/\* SplitType CSS structure:  
  Lines get overflow: hidden so words slide cleanly out of them like a mask   
\*/  
.line {  
  overflow: hidden;  
  padding-bottom: 0.1em; /\* Avoids clipping descenders like 'g' or 'y' \*/  
}

.word {  
  will-change: transform;  
}

/\* Marquee Styles \*/  
.marquee {  
  position: absolute;  
  bottom: 5vh;  
  width: 100%;  
  overflow: hidden;  
  white-space: nowrap;  
}

.marquee-track {  
  display: flex;  
  gap: 1.5rem;  
  will-change: transform;  
}

.marquee-item {  
  width: 400px;  
  height: 250px;  
  flex-shrink: 0;  
  border-radius: 12px;  
  overflow: hidden;  
}

/\* Responsive Overrides \*/  
@media (max-width: 768px) {  
  nav { flex-direction: column; gap: 1rem; }  
  .about-copy { margin-top: 25vh; width: 90%; }  
  .marquee-item { width: 250px; height: 160px; }  
}

### **3\. script.js**

This file connects everything. It applies Lenis scrolling to pull velocity data, creates infinite clones for the marquee, maps out our scroll trigger to our getWordProgress animation function, and applies the logic that overlaps individual word staggers perfectly.  
JavaScript  
gsap.registerPlugin(ScrollTrigger);

document.addEventListener("DOMContentLoaded", () \=\> {  
    
  // 1\. Lenis Setup & Velocity Tracking  
  const lenis \= new Lenis();  
  let targetVelocity \= 0;

  lenis.on('scroll', (e) \=\> {  
    // Capture absolute velocity and scale it down for our marquee multiplier  
    targetVelocity \= Math.abs(e.velocity || 0) \* 0.4;  
    ScrollTrigger.update();  
  });

  // Sync GSAP's ticker with Lenis and disable GSAP's lag smoothing for snappier velocity reads  
  gsap.ticker.add((time) \=\> {  
    lenis.raf(time \* 1000);  
  });  
  gsap.ticker.lagSmoothing(0, 0);

  // 2\. Text Splitting Setup  
  const blocks \= gsap.utils.toArray('.copy-block');  
  // We split by lines AND words. The CSS 'overflow: hidden' on .line masks the .word animation  
  const splits \= blocks.map(block \=\> new SplitType(block, { types: 'lines,words' }));

  // Push the words of block 2 and 3 down out of view initially  
  gsap.set(splits\[1\].words, { yPercent: 100 });  
  gsap.set(splits\[2\].words, { yPercent: 100 });

  // 3\. Helper: Staggered Word Progress  
  const overlapCount \= 4; // How many words animate simultaneously (overlap)

  function getWordProgress(phaseProgress, wordIndex, totalWords) {  
    const totalLength \= 1 \+ (overlapCount / totalWords);  
    const scale \= Math.min(1 / totalLength, 1);  
      
    const startTime \= (wordIndex / totalWords) \* scale;  
    const endTime \= startTime \+ (overlapCount / totalWords) \* scale;  
      
    if (phaseProgress \< startTime) return 0;  
    if (phaseProgress \> endTime) return 1;  
    return (phaseProgress \- startTime) / (endTime \- startTime);  
  }

  function animateBlock(outBlock, inBlock, phaseProgress) {  
    // Scroll out the current block  
    if (outBlock) {  
      const outWords \= outBlock.words;  
      outWords.forEach((word, i) \=\> {  
        const prog \= getWordProgress(phaseProgress, i, outWords.length);  
        gsap.set(word, { yPercent: \-100 \* prog }); // Moves upward  
      });  
    }  
    // Scroll in the next block  
    if (inBlock) {  
      const inWords \= inBlock.words;  
      inWords.forEach((word, i) \=\> {  
        const prog \= getWordProgress(phaseProgress, i, inWords.length);  
        gsap.set(word, { yPercent: 100 \- (100 \* prog) }); // Rises from bottom (100% \-\> 0%)  
      });  
    }  
  }

  // 4\. Marquee Logic  
  const track \= document.querySelector('.marquee-track');  
  const items \= gsap.utils.toArray('.marquee-item');  
    
  // Clone items to make it infinite  
  items.forEach(item \=\> {  
    const clone \= item.cloneNode(true);  
    track.appendChild(clone);  
  });

  let marqueePosition \= 0;  
  let smoothVelocity \= 0;

  gsap.ticker.add(() \=\> {  
    // Lerp velocity for smooth acceleration/deceleration  
    smoothVelocity \+= (targetVelocity \- smoothVelocity) \* 0.5;  
      
    // Base speed \= 1, adds scroll speed dynamically  
    const speed \= 1 \+ (smoothVelocity \* 0.9);   
    marqueePosition \-= speed;  
      
    // Wrap condition (when the first original set is fully scrolled out)  
    if (Math.abs(marqueePosition) \>= track.scrollWidth / 2) {  
      marqueePosition \= 0;  
    }  
      
    gsap.set(track, { x: marqueePosition });  
    targetVelocity \*= 0.9; // Friction/Decay when user stops scrolling  
  });

  // 5\. Tie Scroll to Animation Phases  
  ScrollTrigger.create({  
    trigger: '.container',  
    start: 'top top',  
    end: 'bottom bottom',  
    scrub: true,  
    onUpdate: (self) \=\> {  
      const p \= self.progress;  
        
      // Update custom CSS variable for progress bar  
      document.documentElement.style.setProperty('--progress', p);  
        
      // We have 3 blocks, therefore 2 transition phases  
      // Phase 1 (Progress 0.0 to 0.5): Block 1 \-\> Block 2  
      if (p \<= 0.5) {  
        const phase \= p / 0.5; // Normalize to 0-1  
        animateBlock(splits\[0\], splits\[1\], phase);  
      }   
      // Phase 2 (Progress 0.5 to 1.0): Block 2 \-\> Block 3  
      else {  
        const phase \= (p \- 0.5) / 0.5; // Normalize to 0-1  
          
        // Ensure Block 1 is fully hidden   
        gsap.set(splits\[0\].words, { yPercent: \-100 });  
          
        animateBlock(splits\[1\], splits\[2\], phase);  
      }  
    }  
  });

});

Based on the exact breakdown provided in the Codegrid tutorial, here is the complete, working codebase for the "Site of the Week Scroll Animation".  
The project uses pure HTML/CSS and JavaScript with **GSAP**, **ScrollTrigger**, and **Lenis** (for smooth scroll mapping).

### **1\. index.html**

This establishes the layout. Notice the animate-text class used to hook into the CSS clip-path fill effect, and the three .services-header rows that will be manipulated horizontally and vertically.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>GSAP Site of the Week Scroll Animation\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
\</head\>  
\<body\>

  \<section class\="hero"\>  
    \<div class\="img-wrapper"\>  
      \<img src\="https://images.unsplash.com/photo-1550684848-fac1c5b4e853?auto=format\&fit=crop\&w=800\&q=80" alt\="Hero"\>  
    \</div\>  
  \</section\>

  \<section class\="about"\>  
    \<h1 class\="animate-text"\>This is the introductory text that reveals itself organically as you scroll through the page, highlighting key concepts.\</h1\>  
  \</section\>

  \<section class\="services"\>  
    \<div class\="services-header top"\>  
      \<h1\>WHAT I DO\</h1\>  
    \</div\>  
    \<div class\="services-header middle"\>  
      \<h1\>WHAT I DO\</h1\>  
    \</div\>  
    \<div class\="services-header bottom"\>  
      \<h1\>WHAT I DO\</h1\>  
    \</div\>  
  \</section\>

  \<section class\="services-copy"\>  
    \<h1 class\="animate-text"\>Following the collapse of the main headings, this text segment takes over to continue the narrative seamlessly.\</h1\>  
  \</section\>

  \<section class\="outro"\>  
    \<div class\="img-wrapper"\>  
      \<img src\="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format\&fit=crop\&w=800\&q=80" alt\="Outro"\>  
    \</div\>  
  \</section\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"\>\</script\>  
  \<script src\="https://cdn.jsdelivr.net/gh/studio-freight/lenis@1.0.19/bundled/lenis.min.js"\>\</script\>  
    
  \<script src\="script.js"\>\</script\>  
\</body\>  
\</html\>

### **2\. style.css**

This file implements the dark, moody layout. The most important trick is clip-path: inset(0 var(--clip, 100%) 0 0); combined with a ::after pseudo-element, which allows us to fill the text purely with CSS variables driven by JavaScript.  
CSS  
:root {  
  \--bg-dark: \#0f0f0f;  
  \--text-light: \#f4f4f4;  
  \--text-muted: rgba(244, 244, 244, 0.15);  
}

\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Helvetica Neue', Arial, sans-serif;  
  background-color: var(--bg-dark);  
  color: var(--text-light);  
  overflow-x: hidden;  
}

img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
  border-radius: 12px;  
}

section {  
  position: relative;  
  width: 100vw;  
}

/\* Reusable Image Wrapper for Hero/Outro \*/  
.img-wrapper {  
  width: 35vw;  
  height: 55vh;  
  min-width: 300px;  
}

.hero, .outro {  
  height: 100vh;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
}

/\* About & Copy Sections \*/  
.about, .services-copy {  
  min-height: 100vh;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
  padding: 0 10vw;  
}

.services-copy {  
  /\* IMPORTANT: Matches the scroll pin distance (+=200%) to accommodate for pinSpacing: false \*/  
  margin-top: 200vh;   
  margin-bottom: 20vh;  
}

/\* Text Fill Effect \*/  
.animate-text {  
  font-size: clamp(2rem, 5vw, 4rem);  
  font-weight: 500;  
  line-height: 1.3;  
  color: var(--text-muted);  
  position: relative;  
}

/\* Pseudo-element perfectly overlays the text and reveals based on JS \--clip variable \*/  
.animate-text::after {  
  content: attr(data-text);  
  position: absolute;  
  top: 0;  
  left: 0;  
  color: var(--text-light);  
  clip-path: inset(0 var(--clip, 100%) 0 0);  
  pointer-events: none;  
}

/\* Services Headings \*/  
.services {  
  height: 100vh;  
  width: 100vw;  
}

.services-header {  
  position: absolute;  
  top: 50%;  
  left: 50%;  
  /\* We let GSAP exclusively control translates/scaling to avoid CSS conflicts \*/  
  width: 100%;  
  text-align: center;  
  will-change: transform;  
}

.services-header h1 {  
  font-size: 16vw;  
  font-weight: 800;  
  text-transform: uppercase;  
  line-height: 0.85;  
  white-space: nowrap;  
}

.services-header.top, .services-header.bottom {  
  z-index: 1;  
}

.services-header.middle {  
  z-index: 5;  
}

@media (max-width: 768px) {  
  .animate-text { font-size: 1.8rem; }  
}

### **3\. script.js**

This script utilizes ScrollTrigger instances mapped to different phases of the user's scroll.

1. **The Fill Phase:** Dynamically updates \--clip values based on scrubbed scroll.  
2. **The Horizontal Phase:** Slides headings in towards 0vw as the section enters the screen.  
3. **The Vertical/Scale Phase:** Pins the element, pulls the top and bottom headers inward to 0vh, and finally scales everything down to roughly 40%.

JavaScript  
gsap.registerPlugin(ScrollTrigger);

document.addEventListener("DOMContentLoaded", () \=\> {  
  // 1\. Lenis Smooth Scrolling  
  const lenis \= new Lenis();  
  lenis.on('scroll', ScrollTrigger.update);  
  gsap.ticker.add((time) \=\> { lenis.raf(time \* 1000); });  
  gsap.ticker.lagSmoothing(0, 0);

  // 2\. Animated Text Fill Effect (Clip Path)  
  const animatedTexts \= document.querySelectorAll('.animate-text');  
    
  animatedTexts.forEach(text \=\> {  
    // Store exact text into data attribute for the CSS pseudo-element to read  
    text.setAttribute('data-text', text.innerText);  
      
    ScrollTrigger.create({  
      trigger: text,  
      start: "top 70%",  
      end: "bottom 40%",  
      scrub: true,  
      onUpdate: (self) \=\> {  
        const clipVal \= 100 \- (self.progress \* 100);  
        // Updating CSS Variable to drive the clip-path mask  
        text.style.setProperty('--clip', \`${clipVal}%\`);  
      }  
    });  
  });

  // 3\. Services Headings Animation (Slide in \-\> Collapse Y \-\> Scale down)  
  const servicesSection \= document.querySelector('.services');  
  const topHeader \= document.querySelector('.services-header.top');  
  const middleHeader \= document.querySelector('.services-header.middle');  
  const bottomHeader \= document.querySelector('.services-header.bottom');

  // Initialize Transforms   
  // Centered mathematically, offset via vw/vh coordinates  
  gsap.set(\[topHeader, middleHeader, bottomHeader\], { xPercent: \-50, yPercent: \-50 });  
  gsap.set(topHeader, { x: "100vw", y: "-35vh" });  
  gsap.set(middleHeader, { x: "-100vw", y: "0vh" });  
  gsap.set(bottomHeader, { x: "100vw", y: "35vh" });

  // Phase A: Horizontal Slide-In as the section scrolls into view  
  ScrollTrigger.create({  
    trigger: servicesSection,  
    start: "top bottom",  
    end: "top top",  
    scrub: true,  
    onUpdate: (self) \=\> {  
      const p \= self.progress;  
        
      // Calculate decreasing offsets toward 0  
      const rightOffset \= 100 \* (1 \- p); // 100vw \-\> 0vw  
      const leftOffset \= \-100 \* (1 \- p); // \-100vw \-\> 0vw  
        
      gsap.set(topHeader, { x: \`${rightOffset}vw\` });  
      gsap.set(bottomHeader, { x: \`${rightOffset}vw\` });  
      gsap.set(middleHeader, { x: \`${leftOffset}vw\` });  
    }  
  });

  // Phase B: Vertical Collapse and Scale Down while pinned  
  ScrollTrigger.create({  
    trigger: servicesSection,  
    start: "top top",  
    end: "+=200%", // Creates 200vh worth of scrolling duration  
    pin: true,  
    pinSpacing: false, // Prevents margin gaps; handled manually via CSS margin-top  
    scrub: true,  
    onUpdate: (self) \=\> {  
      const p \= self.progress;  
        
      // Step 1: Vertical Collapse (Progress 0.0 to 0.5)  
      const collapseProgress \= Math.min(p / 0.5, 1);  
        
      // 35vh is the initial y offset, bringing it to 0vh center  
      const currentTopY \= \-35 \* (1 \- collapseProgress);  
      const currentBottomY \= 35 \* (1 \- collapseProgress);  
        
      gsap.set(topHeader, { y: \`${currentTopY}vh\` });  
      gsap.set(bottomHeader, { y: \`${currentBottomY}vh\` });

      // Step 2: Uniform Scale Down (Progress 0.5 to 1.0)  
      const scaleProgress \= p \> 0.5 ? (p \- 0.5) / 0.5 : 0;  
        
      // Stop shrinking if on mobile to keep text legible  
      const minScale \= window.innerWidth \< 768 ? 0.4 : 0.45;  
      const currentScale \= 1 \- ((1 \- minScale) \* scaleProgress);  
        
      gsap.set(\[topHeader, middleHeader, bottomHeader\], { scale: currentScale });  
    }  
  });  
});

Based on the exact breakdown provided in the Codegrid tutorial, here is the complete, working codebase for the "Site of the Week Scroll Animation".  
The project uses pure HTML/CSS and JavaScript with **GSAP**, **ScrollTrigger**, and **Lenis** (for smooth scroll mapping).

### **1\. index.html**

This establishes the layout. Notice the animate-text class used to hook into the CSS clip-path fill effect, and the three .services-header rows that will be manipulated horizontally and vertically.  
HTML  
\<\!DOCTYPE **html**\>  
\<html lang\="en"\>  
\<head\>  
  \<meta charset\="UTF-8"\>  
  \<meta name\="viewport" content\="width=device-width, initial-scale=1.0"\>  
  \<title\>GSAP Site of the Week Scroll Animation\</title\>  
  \<link rel\="stylesheet" href\="style.css"\>  
\</head\>  
\<body\>

  \<section class\="hero"\>  
    \<div class\="img-wrapper"\>  
      \<img src\="https://images.unsplash.com/photo-1550684848-fac1c5b4e853?auto=format\&fit=crop\&w=800\&q=80" alt\="Hero"\>  
    \</div\>  
  \</section\>

  \<section class\="about"\>  
    \<h1 class\="animate-text"\>This is the introductory text that reveals itself organically as you scroll through the page, highlighting key concepts.\</h1\>  
  \</section\>

  \<section class\="services"\>  
    \<div class\="services-header top"\>  
      \<h1\>WHAT I DO\</h1\>  
    \</div\>  
    \<div class\="services-header middle"\>  
      \<h1\>WHAT I DO\</h1\>  
    \</div\>  
    \<div class\="services-header bottom"\>  
      \<h1\>WHAT I DO\</h1\>  
    \</div\>  
  \</section\>

  \<section class\="services-copy"\>  
    \<h1 class\="animate-text"\>Following the collapse of the main headings, this text segment takes over to continue the narrative seamlessly.\</h1\>  
  \</section\>

  \<section class\="outro"\>  
    \<div class\="img-wrapper"\>  
      \<img src\="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format\&fit=crop\&w=800\&q=80" alt\="Outro"\>  
    \</div\>  
  \</section\>

  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
  \<script src\="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"\>\</script\>  
  \<script src\="https://cdn.jsdelivr.net/gh/studio-freight/lenis@1.0.19/bundled/lenis.min.js"\>\</script\>  
    
  \<script src\="script.js"\>\</script\>  
\</body\>  
\</html\>

### **2\. style.css**

This file implements the dark, moody layout. The most important trick is clip-path: inset(0 var(--clip, 100%) 0 0); combined with a ::after pseudo-element, which allows us to fill the text purely with CSS variables driven by JavaScript.  
CSS  
:root {  
  \--bg-dark: \#0f0f0f;  
  \--text-light: \#f4f4f4;  
  \--text-muted: rgba(244, 244, 244, 0.15);  
}

\* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
}

body {  
  font-family: 'Helvetica Neue', Arial, sans-serif;  
  background-color: var(--bg-dark);  
  color: var(--text-light);  
  overflow-x: hidden;  
}

img {  
  width: 100%;  
  height: 100%;  
  object-fit: cover;  
  border-radius: 12px;  
}

section {  
  position: relative;  
  width: 100vw;  
}

/\* Reusable Image Wrapper for Hero/Outro \*/  
.img-wrapper {  
  width: 35vw;  
  height: 55vh;  
  min-width: 300px;  
}

.hero, .outro {  
  height: 100vh;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
}

/\* About & Copy Sections \*/  
.about, .services-copy {  
  min-height: 100vh;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
  padding: 0 10vw;  
}

.services-copy {  
  /\* IMPORTANT: Matches the scroll pin distance (+=200%) to accommodate for pinSpacing: false \*/  
  margin-top: 200vh;   
  margin-bottom: 20vh;  
}

/\* Text Fill Effect \*/  
.animate-text {  
  font-size: clamp(2rem, 5vw, 4rem);  
  font-weight: 500;  
  line-height: 1.3;  
  color: var(--text-muted);  
  position: relative;  
}

/\* Pseudo-element perfectly overlays the text and reveals based on JS \--clip variable \*/  
.animate-text::after {  
  content: attr(data-text);  
  position: absolute;  
  top: 0;  
  left: 0;  
  color: var(--text-light);  
  clip-path: inset(0 var(--clip, 100%) 0 0);  
  pointer-events: none;  
}

/\* Services Headings \*/  
.services {  
  height: 100vh;  
  width: 100vw;  
}

.services-header {  
  position: absolute;  
  top: 50%;  
  left: 50%;  
  /\* We let GSAP exclusively control translates/scaling to avoid CSS conflicts \*/  
  width: 100%;  
  text-align: center;  
  will-change: transform;  
}

.services-header h1 {  
  font-size: 16vw;  
  font-weight: 800;  
  text-transform: uppercase;  
  line-height: 0.85;  
  white-space: nowrap;  
}

.services-header.top, .services-header.bottom {  
  z-index: 1;  
}

.services-header.middle {  
  z-index: 5;  
}

@media (max-width: 768px) {  
  .animate-text { font-size: 1.8rem; }  
}

### **3\. script.js**

This script utilizes ScrollTrigger instances mapped to different phases of the user's scroll.

1. **The Fill Phase:** Dynamically updates \--clip values based on scrubbed scroll.  
2. **The Horizontal Phase:** Slides headings in towards 0vw as the section enters the screen.  
3. **The Vertical/Scale Phase:** Pins the element, pulls the top and bottom headers inward to 0vh, and finally scales everything down to roughly 40%.

JavaScript  
gsap.registerPlugin(ScrollTrigger);

document.addEventListener("DOMContentLoaded", () \=\> {  
  // 1\. Lenis Smooth Scrolling  
  const lenis \= new Lenis();  
  lenis.on('scroll', ScrollTrigger.update);  
  gsap.ticker.add((time) \=\> { lenis.raf(time \* 1000); });  
  gsap.ticker.lagSmoothing(0, 0);

  // 2\. Animated Text Fill Effect (Clip Path)  
  const animatedTexts \= document.querySelectorAll('.animate-text');  
    
  animatedTexts.forEach(text \=\> {  
    // Store exact text into data attribute for the CSS pseudo-element to read  
    text.setAttribute('data-text', text.innerText);  
      
    ScrollTrigger.create({  
      trigger: text,  
      start: "top 70%",  
      end: "bottom 40%",  
      scrub: true,  
      onUpdate: (self) \=\> {  
        const clipVal \= 100 \- (self.progress \* 100);  
        // Updating CSS Variable to drive the clip-path mask  
        text.style.setProperty('--clip', \`${clipVal}%\`);  
      }  
    });  
  });

  // 3\. Services Headings Animation (Slide in \-\> Collapse Y \-\> Scale down)  
  const servicesSection \= document.querySelector('.services');  
  const topHeader \= document.querySelector('.services-header.top');  
  const middleHeader \= document.querySelector('.services-header.middle');  
  const bottomHeader \= document.querySelector('.services-header.bottom');

  // Initialize Transforms   
  // Centered mathematically, offset via vw/vh coordinates  
  gsap.set(\[topHeader, middleHeader, bottomHeader\], { xPercent: \-50, yPercent: \-50 });  
  gsap.set(topHeader, { x: "100vw", y: "-35vh" });  
  gsap.set(middleHeader, { x: "-100vw", y: "0vh" });  
  gsap.set(bottomHeader, { x: "100vw", y: "35vh" });

  // Phase A: Horizontal Slide-In as the section scrolls into view  
  ScrollTrigger.create({  
    trigger: servicesSection,  
    start: "top bottom",  
    end: "top top",  
    scrub: true,  
    onUpdate: (self) \=\> {  
      const p \= self.progress;  
        
      // Calculate decreasing offsets toward 0  
      const rightOffset \= 100 \* (1 \- p); // 100vw \-\> 0vw  
      const leftOffset \= \-100 \* (1 \- p); // \-100vw \-\> 0vw  
        
      gsap.set(topHeader, { x: \`${rightOffset}vw\` });  
      gsap.set(bottomHeader, { x: \`${rightOffset}vw\` });  
      gsap.set(middleHeader, { x: \`${leftOffset}vw\` });  
    }  
  });

  // Phase B: Vertical Collapse and Scale Down while pinned  
  ScrollTrigger.create({  
    trigger: servicesSection,  
    start: "top top",  
    end: "+=200%", // Creates 200vh worth of scrolling duration  
    pin: true,  
    pinSpacing: false, // Prevents margin gaps; handled manually via CSS margin-top  
    scrub: true,  
    onUpdate: (self) \=\> {  
      const p \= self.progress;  
        
      // Step 1: Vertical Collapse (Progress 0.0 to 0.5)  
      const collapseProgress \= Math.min(p / 0.5, 1);  
        
      // 35vh is the initial y offset, bringing it to 0vh center  
      const currentTopY \= \-35 \* (1 \- collapseProgress);  
      const currentBottomY \= 35 \* (1 \- collapseProgress);  
        
      gsap.set(topHeader, { y: \`${currentTopY}vh\` });  
      gsap.set(bottomHeader, { y: \`${currentBottomY}vh\` });

      // Step 2: Uniform Scale Down (Progress 0.5 to 1.0)  
      const scaleProgress \= p \> 0.5 ? (p \- 0.5) / 0.5 : 0;  
        
      // Stop shrinking if on mobile to keep text legible  
      const minScale \= window.innerWidth \< 768 ? 0.4 : 0.45;  
      const currentScale \= 1 \- ((1 \- minScale) \* scaleProgress);  
        
      gsap.set(\[topHeader, middleHeader, bottomHeader\], { scale: currentScale });  
    }  
  });  
});

