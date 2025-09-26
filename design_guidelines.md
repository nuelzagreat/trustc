# Design Guidelines for $TRUST Allocation Checker

## Design Approach
**Utility-Focused Design System Approach** - This is a specialized financial/crypto tool where accuracy, clarity, and functionality are paramount. Drawing inspiration from **Linear** and **Notion** for their clean, focused interfaces that handle complex data elegantly.

## Core Design Elements

### Color Palette
**Dark Mode Primary:**
- Background: 220 15% 8%
- Surface: 220 15% 12%
- Primary: 160 75% 55% (trust-themed green)
- Text Primary: 0 0% 95%
- Text Secondary: 0 0% 70%
- Success: 142 76% 36%
- Warning: 38 92% 50%
- Error: 0 84% 60%

**Light Mode Variant:**
- Background: 0 0% 98%
- Surface: 0 0% 100%
- Primary: 160 60% 45%

### Typography
- **Font Stack:** Inter via Google Fonts CDN
- **Hierarchy:**
  - H1: text-2xl font-semibold
  - H2: text-xl font-medium
  - Body: text-base font-normal
  - Labels: text-sm font-medium
  - Captions: text-xs font-normal

### Layout System
**Spacing Primitives:** Tailwind units of 2, 4, 6, and 8
- Micro spacing: p-2, gap-2
- Standard spacing: p-4, gap-4, m-4
- Section spacing: p-6, gap-6
- Major spacing: p-8, gap-8, mb-8

### Component Library

**Core Container:**
- Single-column layout, max-width container
- Clean card-based sections with subtle borders
- Generous padding (p-6) for comfortable interaction

**Input Components:**
- **Wallet Address:** Full-width input with monospace font for address display
- **IQ Points:** Numeric input with validation indicators
- **NFT Selection:** Checkbox grid with rarity labels, each triggering quantity inputs
- All inputs: rounded-lg, proper focus states, dark mode compatible

**NFT Interaction System:**
- Checkbox list for rarities (Common → Mystic)
- Dynamic quantity inputs appearing on selection
- Real-time multiplier calculation display
- Progressive disclosure pattern for complexity management

**Results Display:**
- Calculation breakdown in expandable sections
- Clear numerical hierarchy (largest to smallest values)
- Success state styling for final results

### Animations
**Minimal Motion:**
- Smooth transitions for input state changes (200ms ease)
- Subtle fade-in for dynamic elements
- No decorative animations

### Special Considerations
**Data Integrity Focus:**
- Clear visual separation between input sections
- Validation states clearly communicated
- Calculation transparency with step-by-step breakdown
- Error prevention through input constraints

**Responsive Behavior:**
- Mobile-first approach
- Stack inputs vertically on smaller screens
- Maintain calculation visibility across breakpoints

### Images
No hero images or decorative imagery needed. This is a utility-focused calculator that should prioritize function over visual appeal. Focus on clean typography and clear data presentation.