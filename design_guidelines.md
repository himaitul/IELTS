# IELTS MasterPrep - Design Guidelines

## Design Approach

**Hybrid Educational Platform Design** - Drawing inspiration from Khan Academy's clarity, Duolingo's friendly approachability, and Material Design principles for content-rich educational experiences. This approach prioritizes learning efficiency while maintaining an encouraging, student-friendly atmosphere.

## Core Design Principles

1. **Learning-First Hierarchy** - Content and actionable study materials take visual priority
2. **Guided Navigation** - Clear pathways through complex educational content
3. **Encouraging Interaction** - Friendly, motivational UI that reduces test anxiety
4. **Information Clarity** - Dense content presented in digestible, scannable formats

## Typography System

**Primary Font:** Inter (Google Fonts) - Clean, highly legible for extended reading
**Accent Font:** Poppins - Friendly, rounded for headings and CTAs

**Type Scale:**
- Hero Headings: text-5xl md:text-6xl, font-bold
- Section Headings: text-3xl md:text-4xl, font-semibold
- Subsection Headings: text-xl md:text-2xl, font-semibold
- Body Text: text-base md:text-lg, leading-relaxed
- Captions/Labels: text-sm, font-medium

## Layout System

**Spacing Units:** Consistently use Tailwind units of **4, 6, 8, 12, 16, 20** for predictable rhythm

**Container Strategy:**
- Content sections: max-w-6xl mx-auto
- Reading content: max-w-3xl for optimal readability
- Full-width sections: w-full with inner max-w-7xl padding

**Section Padding:** py-16 md:py-24 for major sections, py-8 md:py-12 for subsections

## Component Library

### Navigation
**Header:** Sticky top navigation with logo, main menu (Listening, Reading, Writing, Speaking, Vocabulary, Resources), theme toggle, and CTA button ("Start Free Quiz"). Mobile: hamburger menu with slide-in drawer.

### Hero Section (Home Page)
Full-width hero with background gradient overlay, centered content:
- Large heading with IELTS MasterPrep branding
- Subheading explaining comprehensive preparation
- Dual CTAs: "Explore Lessons" (primary) + "Take Practice Test" (secondary)
- Trust indicators: "10,000+ Students Prepared" with small icons
- Hero image: Students studying together or test preparation scene (right side, 40% width on desktop)

### Content Cards System
**Exam Section Cards:** Grid layout (grid-cols-1 md:grid-cols-2 lg:grid-cols-3)
- Icon at top (large, accent color)
- Section title
- Brief description (2-3 lines)
- "Learn More →" link
- Subtle hover lift effect

**Resource Cards:** For downloadable PDFs, video lessons
- Thumbnail/icon
- Resource title
- File type badge
- Download/View CTA button

### Lesson Content Layout
**Two-Column Strategy for Desktop:**
- Left: Table of Contents sticky sidebar (w-1/4)
- Right: Main content area (w-3/4)
- Mobile: Stack vertically, TOC collapses to accordion

**Content Sections:**
- Tips lists with checkmark icons
- "Do's & Don'ts" in two-column comparison layout
- Sample answers in styled blockquotes with band score labels
- Expandable/collapsible sections for detailed strategies

### Video Integration
**Video Grid:** grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- YouTube embed with custom thumbnail
- Channel name and video title below
- Watch time indicator

**Featured Video:** Larger showcase format for key lessons

### Quiz Components
**Quiz Cards:** Engaging, gamified appearance
- Question number badge
- Clear question text
- Multiple choice options as clickable cards
- Immediate feedback with success/error states
- Progress indicator at top
- "Next Question" button

### Study Plan Calendar
**Calendar Grid:** 7-column layout for week view
- Color-coded by section (Listening=blue, Reading=green, etc.)
- Daily task cards with checkboxes
- Milestone markers for practice tests
- Progress percentage ring

### Downloads Section
**Download Cards:** 
- PDF icon with document preview
- Title and description
- File size indicator
- "Download PDF" button with download icon

### Footer
**Multi-Column Footer:**
- Quick Links (all main sections)
- Resources (Video channels, External links to IELTS Liz with proper attribution)
- Newsletter signup form
- Social media icons
- Copyright and contact info

## Interaction Patterns

**Buttons:**
- Primary: Solid fill, rounded-lg, px-6 py-3, font-semibold
- Secondary: Outline style with hover fill
- Icon buttons for utilities (theme toggle, close)

**Progress Indicators:**
- Circular progress for completion percentages
- Linear progress bars for quiz advancement
- Step indicators for multi-part lessons

**Expandable Sections:**
- Accordion pattern for FAQs and detailed content
- "Show more/Show less" for long content lists
- Smooth height transitions

## Images

**Hero Image:** Professional study/classroom scene showing students with laptops/materials, positioned right-side (40% width desktop), full-width on mobile below heading. Warm, encouraging atmosphere.

**Section Headers:** Relevant imagery for each exam section - headphones for Listening, books for Reading, pen/paper for Writing, conversation bubbles for Speaking. Use as background images with overlay text.

**Content Illustrations:** Simple, flat-style illustrations for study tips, strategies, and success stories. Icon-style graphics for vocabulary categories.

**Testimonial Photos:** Student headshots (circular crop) with success stories

## Responsive Behavior

**Breakpoints:**
- Mobile: < 768px (single column, stacked navigation, full-width cards)
- Tablet: 768px - 1024px (2-column grids, simplified layouts)
- Desktop: > 1024px (full multi-column, sidebar navigation)

**Mobile Optimizations:**
- Collapsible sections to reduce scroll
- Touch-friendly button sizes (min 44px height)
- Simplified navigation with bottom navigation bar for key sections
- Video embeds responsive with 16:9 aspect ratio maintained

## Light/Dark Mode Strategy

Implement system using CSS variables and Tailwind dark mode class:
- Light: Clean whites, soft grays, vibrant accents
- Dark: Deep backgrounds, reduced brightness for extended study sessions
- Consistent readability in both modes
- Icons and illustrations adapt to background contrast

## Accessibility

- Semantic HTML5 structure
- ARIA labels for all interactive elements
- Keyboard navigation support for all features
- Focus indicators on all interactive elements
- Sufficient contrast ratios (WCAG AA minimum)
- Alt text for all educational images

## SEO Considerations

- Structured heading hierarchy (h1 → h6)
- Schema markup for educational content
- Meta descriptions for each section page
- Open Graph tags for social sharing