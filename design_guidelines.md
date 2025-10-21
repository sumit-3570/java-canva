# Design Guidelines: Creative Professional Portfolio

## Design Approach
**Reference-Based Approach** drawing inspiration from award-winning portfolio platforms (Behance, Dribbble) and modern creative agencies, with emphasis on unique presentation and memorable visual impact.

**Core Principles:**
- Visual storytelling through intentional imagery and typography
- Asymmetric layouts that break conventional grid patterns
- Strategic use of whitespace to create breathing room
- Seamless dark/light mode integration throughout

---

## Color Palette

**Dark Mode (Primary):**
- Background: 222 15% 8% (deep charcoal)
- Surface: 222 15% 12% (elevated panels)
- Primary: 280 65% 60% (vibrant purple)
- Accent: 340 75% 55% (coral pink)
- Text: 0 0% 95% (near white)

**Light Mode:**
- Background: 0 0% 98% (soft white)
- Surface: 0 0% 100% (pure white)
- Primary: 280 70% 50% (deep purple)
- Accent: 340 80% 48% (vivid coral)
- Text: 222 20% 15% (charcoal)

---

## Typography

**Font Stack:**
- Display: Inter (700-900) for headlines and impact text
- Body: Inter (400-600) for content and descriptions
- Code/Technical: JetBrains Mono for technical details

**Scale:**
- Hero: text-6xl to text-7xl (bold, attention-grabbing)
- Section Headers: text-4xl to text-5xl
- Subsections: text-2xl to text-3xl
- Body: text-base to text-lg
- Small: text-sm for captions/meta

---

## Layout System

**Spacing Primitives:** Use Tailwind units of 4, 8, 12, 16, 20, 24 for consistent rhythm
- Component padding: p-8 to p-12
- Section spacing: py-20 to py-32 (desktop), py-12 to py-16 (mobile)
- Element gaps: gap-8 to gap-16

**Container Strategy:**
- Full-bleed sections with inner max-w-7xl
- Content max-w-6xl for balanced reading
- Asymmetric content blocks at max-w-4xl

---

## Page Structure & Components

### Hero Section (80vh)
**Layout:** Split asymmetric design - NOT centered
- Left 60%: Bold typographic statement with name, title, and CTA
- Right 40%: High-impact portrait or work montage with subtle parallax
- Floating navigation bar (glass morphism effect)
- Social links vertically aligned on left edge

### About Me
**Layout:** Staggered two-column with visual interest
- Photo gallery grid (2x2 or masonry) showing personality/workspace
- Bio content with pull quotes and skill tags
- Downloadable resume button prominently placed

### Services
**Layout:** Card grid breaking traditional 3-column pattern
- 2-column asymmetric cards on desktop (one large, two small stacked)
- Icon + title + description + micro-interaction on hover
- Subtle border animations on card focus

### Portfolio (Feature Section)
**Layout:** Masonry grid with real-time project previews
- Mixed sizes: Featured projects span 2 columns
- Hover reveals: Project title, tech stack, live preview link
- Filter tags at top (All, Web, Mobile, Design, etc.)
- Each card shows thumbnail, title, brief description, and view count/likes

### Testimonials
**Layout:** Horizontal scroll carousel (not grid)
- Quote cards with client photo, name, company
- Star ratings and project reference
- Smooth scroll snap behavior

### Blog (if included)
**Layout:** Featured + grid hybrid
- Hero blog post (latest) with large image and excerpt
- 3-column grid for recent posts below
- Reading time and date meta

### Contact
**Layout:** Split 50/50 design
- Left: Contact form (name, email, message, file upload)
- Right: Contact details, availability calendar integration placeholder, map location
- Success/error states with animation

### Footer
**Layout:** Rich footer with multiple sections
- Newsletter signup form
- Quick navigation links
- Social media icons
- Copyright and credits
- Back to top button

---

## Component Library

**Navigation:**
- Fixed glass morphism navbar with blur backdrop
- Hamburger menu on mobile with full-screen overlay
- Dark/light mode toggle (moon/sun icon)

**Buttons:**
- Primary: Filled with shadow, rounded-lg
- Secondary: Outline with hover fill transition
- Ghost: Text-only with underline animation
- When on images: Blurred background (backdrop-blur-md)

**Cards:**
- Elevated with subtle shadow (shadow-lg)
- Border radius: rounded-xl
- Hover lift effect (transform + shadow increase)

**Forms:**
- Input fields with focus ring (ring-2 ring-primary)
- Floating labels on focus
- Validation states with inline messages

**Animations:**
- Minimal, purposeful only
- Fade-in on scroll for sections
- Smooth page transitions (no jarring effects)
- Hover micro-interactions on cards/buttons

---

## Images

**Hero Image:** Yes - high-quality portrait or creative workspace shot positioned on right side, cropped artfully
**About Section:** 2-4 lifestyle/workspace images in grid format
**Portfolio:** Thumbnail previews for each project (automatically generated or custom)
**Testimonial Cards:** Client headshots (circular avatars)
**Blog Posts:** Featured images for each article

All images should be optimized WebP format with lazy loading.

---

## Accessibility & Performance
- Consistent dark mode across all inputs and text fields
- ARIA labels on all interactive elements
- Keyboard navigation support throughout
- Semantic HTML structure
- Optimized image loading (lazy + blur placeholder)
- Font subsetting for faster load

---

## Unique Differentiators
- Asymmetric hero avoiding centered clichés
- Masonry portfolio grid instead of uniform cards
- Horizontal scroll testimonials for modern feel
- Split-screen contact section for balance
- Glass morphism navigation for contemporary aesthetic

This design balances creative expression with professional polish, ensuring the portfolio stands out while maintaining usability and performance.