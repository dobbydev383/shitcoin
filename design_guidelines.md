# Design Guidelines: ShitCoin WAX Wallet

## Design Approach

**Reference-Based Approach**: Inspired by My Cloud Wallet with modern crypto wallet UI patterns from MetaMask, Phantom, and Rainbow Wallet.

**Core Principle**: Create a trustworthy, professional crypto wallet interface that balances visual appeal with functional clarity. The design should feel secure, modern, and approachable while maintaining the credibility essential for financial applications.

---

## Color Palette

### Dark Mode (Primary)
- **Background Base**: 217 19% 12% (deep navy-blue)
- **Surface**: 217 19% 16% (elevated card background)
- **Surface Elevated**: 217 19% 20% (hover/active states)
- **Primary Brand**: 266 90% 65% (vibrant purple - matches My Cloud Wallet)
- **Primary Hover**: 266 90% 70%
- **Accent**: 210 100% 60% (bright blue for highlights)
- **Success**: 142 76% 45% (green for positive actions/balances)
- **Text Primary**: 0 0% 98%
- **Text Secondary**: 217 10% 70%
- **Border**: 217 19% 24%

### Light Mode
- **Background Base**: 0 0% 100%
- **Surface**: 217 10% 97%
- **Surface Elevated**: 0 0% 100%
- **Primary Brand**: 266 90% 60%
- **Text Primary**: 217 30% 12%
- **Text Secondary**: 217 10% 40%

---

## Typography

**Font Families** (via Google Fonts):
- Primary: 'Inter' - UI text, body content, data display
- Display: 'Space Grotesk' - Headers, wallet names, token amounts

**Scale**:
- Hero/Display: text-5xl to text-6xl, font-bold (Space Grotesk)
- Token Amounts: text-4xl, font-semibold (Space Grotesk)
- Section Headers: text-2xl to text-3xl, font-semibold
- Body: text-base, font-normal
- Captions/Labels: text-sm, text-secondary
- Micro/Helper: text-xs

---

## Layout System

**Spacing Units**: Consistent use of Tailwind units 4, 6, 8, 12, 16, 24 (as in p-4, h-8, gap-6, etc.)

**Container Strategy**:
- Max width: max-w-7xl for main app container
- Wallet cards: max-w-md to max-w-lg (centered on desktop)
- Transaction lists: max-w-2xl
- Padding: px-4 md:px-6 lg:px-8 (responsive)

**Grid System**:
- Single column mobile, 2-column desktop for action cards (send/receive)
- Transaction history: full-width list with consistent spacing

---

## Component Library

### Navigation
- **Top Bar**: Sticky header with wallet connection status, account menu, and theme toggle
- Logo/branding left-aligned, user actions right-aligned
- Height: h-16, backdrop-blur effect, border-b

### Wallet Dashboard
- **Balance Card**: Large, prominent card showing SHIT token balance
  - Gradient background (purple to blue, subtle)
  - Token amount in large display font
  - USD equivalent in secondary text
  - Icon/logo for ShitCoin token (use placeholder circle with "SHIT" text)
  
### Action Buttons
- **Primary Actions**: Send/Receive cards in 2-column grid
  - Card-based design with icons
  - Hover states with subtle scale (scale-105)
  - Icons from Heroicons (arrow-up for send, arrow-down for receive)

### Transaction History
- **List Design**: Card-based list items
  - Avatar/icon on left (send/receive indicator)
  - Transaction details center (address, amount, timestamp)
  - Status badge right (confirmed/pending)
  - Alternating subtle background on hover
  - Border-b separator between items

### Forms (Send/Receive)
- **Input Fields**: 
  - Dark mode compatible with bg-surface
  - Focus ring in primary color
  - Clear labels above inputs
  - Helper text below for context
  - Amount input with max button
- **Confirmation Modals**: 
  - Centered overlay with backdrop blur
  - Transaction summary with from/to/amount
  - Clear confirm/cancel actions

### Status Indicators
- **Connection Status**: Pill-shaped badge showing wallet connection
  - Connected: green with dot indicator
  - Disconnected: red with reconnect CTA
- **Loading States**: Skeleton screens with shimmer effect
- **Transaction States**: Color-coded badges (pending: yellow, confirmed: green, failed: red)

---

## Visual Elements

### Gradients
- **Hero/Balance Card**: Linear gradient from purple (266 90% 65%) to blue (210 100% 60%), 45deg angle, subtle opacity
- **Buttons**: Solid primary color with hover state, no gradients on buttons for clarity

### Cards & Surfaces
- Border radius: rounded-xl (12px) for cards
- Border radius: rounded-lg (8px) for inputs/buttons
- Shadow: subtle on cards (shadow-lg with reduced opacity in dark mode)
- Backdrop blur on modals (backdrop-blur-md)

### Icons
- **Library**: Heroicons (outline style for navigation, solid for actions)
- **Sizes**: w-5 h-5 for inline, w-6 h-6 for buttons, w-8 h-8 for cards
- Consistent stroke width: 1.5 or 2

---

## Images

**Hero Section**: Yes - Background pattern/abstract crypto visualization
- **Description**: Subtle grid pattern or abstract geometric shapes suggesting blockchain/network
- **Placement**: Full-width hero section before main wallet dashboard
- **Treatment**: Low opacity overlay (10-20%), gradient fade to background
- **Purpose**: Establish modern crypto aesthetic without overwhelming functional UI

**Token Icon**: Circular placeholder with "SHIT" text or custom icon integration
- Displayed prominently on balance card and transaction items

---

## Interaction Patterns

### Wallet Connection Flow
1. Landing state: Prominent "Connect WAX Wallet" button with My Cloud Wallet branding
2. Connection modal: Simple, secure authentication prompt
3. Connected state: Smooth transition to dashboard with balance reveal

### Transaction Flow
1. Select action (Send/Receive) from dashboard cards
2. Modal/slide-over with form
3. Confirmation step with transaction details
4. Processing state with spinner
5. Success/Error feedback with clear next action

### Micro-interactions
- Button hover: subtle scale (scale-105) and brightness increase
- Card hover: elevated shadow and subtle translate-y
- Balance counter: Animated number counting (on load)
- Transaction updates: Smooth fade-in for new items

---

## Responsive Behavior

**Mobile (base)**:
- Single column layout
- Full-width cards with p-4
- Stacked send/receive actions
- Simplified transaction list (condensed info)

**Tablet (md:)**:
- 2-column action cards
- Increased padding (p-6)
- Expanded transaction details

**Desktop (lg:)**:
- Centered wallet container (max-w-4xl)
- Spacious layout with generous margins (p-8)
- Full transaction details with all metadata

---

## Accessibility & Theme

- Dark mode as default (matching crypto wallet conventions)
- Light mode toggle in header (sun/moon icon from Heroicons)
- Maintain WCAG AA contrast ratios minimum
- Focus visible states on all interactive elements
- Clear error messaging with icons and color
- Keyboard navigation support for all actions

---

## Key Differentiators

1. **Brand Identity**: "ShitCoin" branding with playful confidence - serious wallet functionality with cheeky token name
2. **Simplified Focus**: Only SHIT-meta33matrix token (no multi-token clutter)
3. **Visual Clarity**: My Cloud Wallet's clean aesthetic applied to single-purpose wallet
4. **Trust Signals**: Professional design, clear status indicators, secure connection badges