# Codeforces Analyzer - Design Guidelines

## Design Approach

**Selected Approach:** Design System-Based (Utility-Focused Application)

This is a data-intensive competitive programming analytics tool requiring clarity, efficiency, and strong data visualization. Drawing inspiration from Linear's clean data presentation, Vercel's developer-focused aesthetics, and Material Design's robust visualization patterns.

**Core Principles:**
- Clarity over decoration
- Data-first hierarchy
- Performance-focused interactions
- Scannable information architecture

---

## Color Palette

### Light Mode
- **Background Base:** 0 0% 98% (near-white)
- **Background Elevated:** 0 0% 100% (pure white for cards)
- **Primary Brand:** 239 84% 67% (vibrant indigo)
- **Primary Hover:** 239 84% 60%
- **Text Primary:** 222 47% 11% (near-black)
- **Text Secondary:** 215 16% 47% (muted gray)
- **Border:** 214 32% 91% (subtle gray)
- **Success:** 142 71% 45% (green for actions)
- **Warning:** 38 92% 50% (orange for attention)
- **Error:** 0 84% 60% (red for weak topics)

### Dark Mode
- **Background Base:** 222 47% 11%
- **Background Elevated:** 217 33% 17%
- **Primary Brand:** 239 84% 67%
- **Text Primary:** 210 40% 98%
- **Text Secondary:** 217 10% 64%
- **Border:** 217 33% 25%

### Chart Colors
Use a consistent 6-color palette for data visualization:
- 221 83% 53% (blue)
- 160 84% 39% (teal)
- 25 95% 53% (orange)
- 271 91% 65% (purple)
- 340 82% 52% (pink)
- 45 93% 47% (gold)

---

## Typography

**Font Stack:**
- Primary: 'Inter', system-ui, sans-serif (via Google Fonts)
- Monospace: 'JetBrains Mono', monospace (for ratings, stats)

**Scale:**
- Hero Title: text-5xl (3rem) font-bold
- Section Headers: text-2xl (1.5rem) font-semibold
- Card Headers: text-xl (1.25rem) font-semibold
- Body Text: text-base (1rem) font-normal
- Captions/Labels: text-sm (0.875rem) font-medium
- Data Points: text-lg (1.125rem) font-mono font-semibold

---

## Layout System

**Spacing Units:** Use Tailwind units of 2, 4, 6, and 8 as core spacing primitives (p-2, p-4, gap-6, mt-8, etc.)

**Container Strategy:**
- Max-width: max-w-6xl (1152px) centered
- Page padding: p-6 (mobile), p-8 (desktop)
- Card padding: p-6 consistent
- Section gaps: space-y-8

**Grid Patterns:**
- 2-column grid for feature cards: grid-cols-1 md:grid-cols-2 gap-6
- Single column for data visualization sections
- Resources list: single column with clear hierarchy

---

## Component Library

### Header Section
- Large hero title with icon (⚡ lightning bolt)
- Single input field with submit/search affordance
- Clean search bar: border-2, rounded-lg, focus states with ring
- Subtle gradient background (gray-50 to indigo-50)

### User Profile Card
- Elevated white card with subtle shadow
- Bold left border accent (4px indigo)
- Profile info: handle (large), rating stats (tabular)
- Rating displayed in monospace font for emphasis

### Data Visualization Cards
- White elevated cards with rounded-xl corners
- Section headers with emoji icons for personality
- Recharts integration with consistent color palette
- Tooltips for interactive data exploration
- Clear axis labels and legends

### Statistics Display
- Pie chart: centered, 300px height, outer labels
- Bar chart: full-width responsive container, 300px height
- Weak topics highlighted in red text with font-semibold

### Interactive Components
**Buttons:**
- Primary: bg-indigo-500 hover:bg-indigo-600, rounded-lg, shadow
- Success variant: bg-green-500 hover:bg-green-600
- Padding: px-4 py-2
- White text, font-medium

**Input Fields:**
- Border: border-2 with color-300
- Focus state: focus:ring-2 focus:ring-{color}-500
- Rounded: rounded-lg
- Padding: p-3

### Problem Links
- Color: indigo-600 (primary), green-600 (rating-filtered)
- Underline on hover
- Font: font-semibold
- Opens in new tab

### Resources Section
- White card background
- List with disc bullets (list-disc pl-6)
- Clear topic names in bold
- Blue hyperlinks (blue-600) with underline
- Generous spacing: space-y-2

---

## Visual Hierarchy

**Information Priority:**
1. User profile (if loaded) - top prominence
2. Tag distribution visualization - primary insight
3. Interactive problem generators - user actions
4. Rating progress chart - historical data
5. Learning resources - supplementary content

**Card Elevation:**
- Use shadow-lg for all white cards
- Maintain consistent border-radius (rounded-xl)
- Left border accent for profile card only

---

## Responsive Behavior

**Breakpoints:**
- Mobile: Single column stacking
- Tablet (md): 2-column grid for generators
- Desktop: Maintain max-w-6xl container

**Mobile Optimizations:**
- Full-width buttons on mobile
- Reduce chart heights slightly (250px vs 300px)
- Stack all grid layouts to single column

---

## States & Feedback

**Loading States:**
- Show skeleton loaders for cards before data loads
- Smooth transitions when data appears

**Empty States:**
- Clear messaging when no data (e.g., "No solved problems found")
- Use text-red-500 for error/empty states

**Interactive Feedback:**
- Button hover states (darker variants)
- Input focus rings (ring-2)
- Link hover underlines

---

## Animations

**Minimal Approach:**
- Fade-in for data visualization components
- Smooth color transitions on hover (transition-colors)
- No distracting scroll animations or parallax

---

## Accessibility

**Color Contrast:**
- All text meets WCAG AA standards
- Chart colors tested for distinguishability

**Interactive Elements:**
- Focus states visible for keyboard navigation
- Semantic HTML for screen readers
- External links clearly indicated (target="_blank")

---

## Images

**No hero image needed** - this is a data-focused utility tool. The application prioritizes immediate access to the search input and data visualization over visual storytelling.