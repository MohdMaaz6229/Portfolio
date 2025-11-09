# Design Guidelines for Mohd Maaz - Data Analyst Portfolio

## Design Approach
**Selected Approach:** Hybrid - Modern data-focused portfolio combining professional minimalism with data visualization aesthetics. Drawing inspiration from Linear's clean typography and Notion's card-based layouts, tailored for data analyst/recruiter audiences.

## Core Design Elements

### Typography
- **Primary Font:** "Inter" from Google Fonts
- **Headings:** Font weight 700 (bold), larger sizes for hierarchy
- **Body Text:** Font weight 500 (medium) for readability
- **Taglines/Accents:** Font weight 600 (semi-bold)

### Color System
**Light Mode:**
- Primary Accent: Sky Blue `#0ea5e9` (buttons, highlights, interactive elements)
- Secondary Accent: Indigo `#6366f1` (headings, hover states)
- Background: Light Gray `#f8fafc` or `#f1f5f9`
- Cards: White `#ffffff` with soft shadows
- Text: Dark Gray `#1e293b`

**Dark Mode:**
- Background: Deep Navy `#0f172a`
- Text: Off-white `#f8fafc`
- Primary Accent: Light Sky Blue `#38bdf8`
- Secondary Accent: Indigo `#6366f1`
- Cards: Dark slate with subtle borders

### Layout System
**Spacing Primitives:** Use Tailwind units of 2, 4, 8, 12, 16, 20, 24 for consistent rhythm
- Section padding: `py-20` desktop, `py-12` mobile
- Card padding: `p-6` to `p-8`
- Element gaps: `gap-4`, `gap-6`, `gap-8`
- Container max-width: `max-w-7xl`

### Component Library

**Navigation Bar:**
- Fixed/sticky header with backdrop blur
- Logo/name on left, navigation links center/right, theme toggle far right
- Smooth underline animation on link hover
- Mobile: hamburger menu with slide-in drawer

**Hero Section:**
- Full-width section (not full viewport height - use natural padding)
- Professional headshot or abstract data visualization background image (subtle, not overpowering)
- Name as large heading, tagline below
- Two CTA buttons side-by-side: "View Resume" (primary) + "GitHub" (secondary)
- Buttons with backdrop blur when over image

**About Section:**
- Two-column layout (desktop): Bio text left, Education/Certifications cards right
- Single column mobile stack
- Career objective in emphasized quote style
- Education and certifications in clean card grid

**Skills Section:**
- Two subsections: Technical Skills + Soft Skills
- Grid layout: 4-5 columns desktop, 2-3 tablet, 2 mobile
- Each skill as card with icon, name, and subtle hover lift effect
- Use relevant icons from Heroicons or Font Awesome

**Projects Section:**
- Masonry or grid layout: 2 columns desktop, 1 column mobile
- Project cards with:
  - Title (bold, accent color)
  - 2-3 line description
  - Tech stack badges (small pills with subtle background)
  - "View Code" button linking to GitHub
  - Subtle shadow and hover elevation

**Contact Section:**
- Two-column layout: Contact form left (name, email, message fields), contact info right
- Form inputs with border focus states using accent colors
- Submit button with primary accent color
- Contact info: email, phone, LinkedIn, GitHub with icons

**Footer:**
- Simple centered copyright text
- Subtle top border separator
- Minimal padding

### Visual Treatment
- **Rounded Corners:** Use `rounded-lg` for cards, `rounded-md` for buttons/inputs
- **Shadows:** Soft shadows `shadow-md` on cards, `shadow-lg` on hover
- **Transitions:** `transition-all duration-300` for smooth interactions
- **Hover Effects:** Subtle lift (translate-y-1), shadow increase, accent color shifts
- **Dark Mode Toggle:** Moon/Sun icon button in header, smooth theme transition

### Images
**Hero Section:**
- Use a professional headshot OR abstract data visualization background (charts, graphs, code snippets in subtle overlay)
- Image should be high-quality, with overlay gradient for text readability
- Buttons on hero image should have `backdrop-blur-sm bg-white/10` treatment

**Project Cards:**
- Optional: Small thumbnail/preview images for projects if available
- Placeholder: Use subtle gradient backgrounds with project-related iconography

### Responsive Behavior
- **Desktop (lg):** Multi-column layouts, expanded navigation
- **Tablet (md):** 2-column max, condensed spacing
- **Mobile (base):** Single column stack, hamburger menu, reduced padding

### Animations
Use sparingly - only for:
- Smooth scroll navigation
- Theme toggle transition
- Card hover effects (lift + shadow)
- Mobile menu slide-in

### Accessibility
- WCAG AA contrast ratios (minimum 4.5:1 for text)
- Focus states on all interactive elements using `focus:ring-2 focus:ring-[accent]`
- Semantic HTML throughout
- Alt text for all images
- Keyboard navigation support

### Performance
- Lazy load project images
- Optimize font loading with `font-display: swap`
- Minimal animation overhead
- Fast initial paint with above-the-fold priority

This portfolio positions Mohd Maaz as a modern, professional data analyst with strong technical skills and polished presentation - optimized for recruiter scanning and ATS compatibility while maintaining visual appeal.