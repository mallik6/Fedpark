# FedPark Design Guidelines

## Design Approach

**Selected Framework:** Material Design with inspiration from Google Maps and modern SaaS dashboards (Linear, Notion)

**Rationale:** FedPark is a utility-focused, data-intensive application requiring clear information hierarchy, real-time state feedback, and mobile-first responsive design. Material Design provides excellent patterns for maps, data visualization, and status indicators while maintaining accessibility.

**Core Principles:**
- Information clarity over visual decoration
- Instant state feedback for real-time updates
- Scannable data hierarchies
- Mobile-first responsive design
- Purposeful use of space for dense information

## Typography System

**Font Families:**
- Primary: Inter (headings, UI elements, buttons)
- Secondary: JetBrains Mono (data values, metrics, coordinates)

**Hierarchy:**
- H1: text-4xl font-bold (Dashboard titles, page headers)
- H2: text-2xl font-semibold (Section headers, map overlays)
- H3: text-xl font-medium (Card titles, feature labels)
- Body Large: text-base font-normal (Primary content, descriptions)
- Body Small: text-sm font-normal (Metadata, timestamps, helper text)
- Caption: text-xs font-medium uppercase tracking-wide (Labels, categories)
- Monospace Data: text-sm font-mono (GPS coordinates, metrics, IDs)

## Layout & Spacing System

**Spacing Scale:** Tailwind units of 1, 2, 4, 6, 8, 12, 16, 20, 24

**Common Patterns:**
- Component padding: p-4 to p-6
- Section spacing: py-12 to py-16
- Card spacing: p-6 internally, gap-6 between cards
- Form elements: space-y-4
- Dashboard grids: gap-6

**Grid System:**
- Desktop: grid-cols-12 for flexible layouts
- Tablet: grid-cols-6 or grid-cols-2
- Mobile: grid-cols-1 (stacked)

## Core Component Library

### Navigation
**Top Navigation Bar:**
- Fixed position with elevation shadow
- Height: h-16
- Logo + primary navigation + user avatar (right-aligned)
- Search bar integrated (w-96 max-width on desktop)
- Mobile: Hamburger menu with slide-out drawer

### Map Interface (Primary Feature)
**Full-Screen Map View:**
- Leaflet map container: min-h-screen or h-[calc(100vh-4rem)]
- Floating search panel: Positioned top-left, w-96, max-h-[80vh], overflow-y-auto
- Map controls: Bottom-right (zoom, layers, current location)
- Parking markers: Custom pin icons with status indicators (available/occupied/reserved)
- Info cards: Popup on marker click with parking details (max-w-xs)

**Search Panel Structure:**
- Sticky header with location input (h-14)
- Filter chips row (flex-wrap gap-2)
- Results list with infinite scroll
- Each result card: h-24, displays distance, availability, ETA

### Dashboard Cards
**Analytics Cards:**
- Card container: rounded-lg shadow-md p-6
- Header section: flex justify-between items-center mb-4
- Metric display: text-3xl font-bold with text-sm label below
- Chart area: h-48 to h-64 for graphs
- Footer with timestamp/metadata: text-xs

**Grid Layouts:**
- 3-column on desktop (grid-cols-3)
- 2-column on tablet (md:grid-cols-2)
- 1-column on mobile
- Gap: gap-6 consistently

### Data Tables
**Parking Space Table:**
- Sticky header: bg-surface with shadow-sm
- Row height: h-14 for comfortable scanning
- Alternating row treatment for readability
- Status badges: Inline with rounded-full px-3 py-1 text-xs
- Action buttons: Right-aligned, icon-only with tooltips

### Forms & Inputs
**Login/Signup Forms:**
- Container: max-w-md mx-auto
- Input fields: h-12, rounded-md, border-2
- Labels: text-sm font-medium mb-1
- Helper text: text-xs below inputs
- Button: w-full h-12 rounded-md font-semibold
- Form spacing: space-y-6

**Search & Filters:**
- Search input: h-12 with leading icon (search glass)
- Filter dropdowns: h-10, rounded-md
- Active filter chips: Dismissible with × icon, px-3 py-1.5 rounded-full

### Parking Slot Cards
**List View Cards:**
- Height: h-32
- Layout: Grid with image thumbnail (w-24), content area, action button
- Distance badge: Absolute positioned top-2 right-2
- Availability indicator: Leading colored dot (w-3 h-3 rounded-full)
- CTA button: h-10 px-4

**Map Popup Cards:**
- Max width: max-w-xs
- Compact padding: p-4
- Image header: h-32 w-full object-cover rounded-t-lg
- Quick action buttons: Flex row gap-2, h-9 text-sm

### Status Indicators
**Real-time Updates:**
- Pulse animation on live data points (animate-pulse)
- Badge indicators: rounded-full with icon + text
- Toast notifications: Fixed bottom-4 right-4, slide-in animation
- Loading states: Skeleton screens matching content structure

### Admin Dashboard
**Multi-Panel Layout:**
- Sidebar: w-64 fixed with navigation tree
- Main content: ml-64 with container max-w-7xl
- Stats row: 4 metric cards (grid-cols-4) at top
- Charts section: 2-column grid (grid-cols-2) for comparison
- Tables: Full-width with scrollable container

**Chart Containers:**
- Height: h-80 for primary charts
- Height: h-64 for secondary metrics
- Padding: p-6 for breathing room
- Titles: text-lg font-semibold mb-4

### Trip History View
**Timeline Layout:**
- Left timeline bar: w-1 with connecting dots
- Event cards: Alternating left/right on desktop, stacked on mobile
- Card width: max-w-md
- Timestamp: Absolute positioned on timeline
- Spacing between events: mb-8

## Responsive Breakpoints

**Mobile (< 768px):**
- Single column layouts
- Full-width map with bottom sheet for search
- Stacked form fields
- Hamburger navigation
- Touch-friendly tap targets (min h-12)

**Tablet (768px - 1024px):**
- 2-column grids for cards
- Side-by-side form layouts
- Visible navigation with icons + labels

**Desktop (> 1024px):**
- 3-4 column grids
- Split-screen map + list views
- Expanded navigation with full labels
- Hover states active

## Interaction Patterns

**Micro-interactions:**
- Button states: Subtle scale on active (scale-95)
- Card hovers: Slight elevation increase (shadow-lg)
- Ripple effect on interactive elements
- Smooth transitions: transition-all duration-200

**Real-time Feedback:**
- Optimistic UI updates (immediate visual response)
- Subtle pulse on data refresh
- Progress indicators for async operations
- Success/error toast notifications (duration: 3-5s)

## Images

**Hero Image:**
- No traditional hero image
- Primary interface is the interactive map (full-screen)

**Supporting Images:**
- Parking space thumbnails in list cards (16:9 aspect ratio, h-32)
- Admin dashboard: Optional icon graphics for empty states
- About page: Diagram showing federated learning workflow (max-w-4xl)
- Login/signup: Optional abstract geometric pattern background (opacity-10)

**Image Treatment:**
- All images: rounded-lg, object-cover
- Map markers: SVG icons from Heroicons
- Empty states: Illustration style graphics (max-w-md centered)

## Accessibility Standards

- All interactive elements: min-h-12 for touch targets
- Focus states: ring-2 ring-offset-2 on all focusable elements
- ARIA labels for icon-only buttons
- Keyboard navigation support throughout
- Screen reader announcements for real-time updates
- Color-independent status indicators (icons + text)