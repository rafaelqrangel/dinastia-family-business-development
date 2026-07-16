# Design System Inspired by Designing Your Life

## 1. Visual Theme & Atmosphere

The Designing Your Life design system embodies a warm, humanistic aesthetic rooted in intentional living and personal growth. The visual language balances bold, modern typography with soft, inviting color accents that encourage exploration and engagement. Its atmosphere is aspirational yet approachable—combining sophisticated geometric forms with organic curves and generous whitespace that creates breathing room for contemplation. The design prioritizes clarity and meaning, using restraint and purposeful contrast to guide users through transformative content. This system reflects a philosophy where every visual element serves a purpose in helping users design their most meaningful lives.

**Key Characteristics**
- **Warm, approachable palette** combining soft pinks and cool blues for psychological balance
- **Generous whitespace** that emphasizes content over decoration
- **Bold, confident typography** anchoring hierarchy and emotional resonance
- **Rounded, organic corners** softening modern geometric structure
- **Minimal visual hierarchy** using color and scale rather than borders or shadows
- **Humanistic focus** with imagery and content taking visual precedence over ornamentation

## 2. Color Palette & Roles

### Primary
- **Primary Brand Pink** (`#FFACB7`): Warm, approachable accent used across CTAs, highlights, and emotional touchpoints; most frequently used across the system
- **Deep Charcoal** (`#212121`): Primary text color and foundational dark tone; used 926 times across the interface; ensures readability and visual dominance

### Accent Colors
- **Vibrant Blue** (`#378DFF`): Secondary accent used for interactive states, links, and visual emphasis; creates cool contrast to warm pink
- **Purple Accent** (`#7A00DF`): Tertiary accent for special highlights and premium states
- **Deep Rose** (`#F78DA7`): Warm secondary accent for hover states and subtle emphasis
- **Teal Blue** (`#007CBA`): Deep blue for secondary actions and states

### Interactive
- **Primary CTA Blue** (`#378DFF`): Used for primary buttons and high-priority interactive elements
- **Muted Gray Text** (`#53585F` inferred from 0.8 opacity on #212121): Secondary interactive states and disabled text
- **Teal Hover** (`#006BA1`): Hover state for blue elements; creates depth through darkening

### Neutral Scale
- **White Background** (`#FFFFFF`): Primary background for modals, cards, and high-contrast areas
- **Warm Cream** (`#FFF8F1`): Secondary background used 95 times; warm off-white for sections and gentle contrast
- **Light Gray Border** (`#DDDDDD`): Subtle dividers and border color
- **Charcoal Gray** (`#ABB8C3`): Muted label text and tertiary information
- **Pure Black** (`#000000`): Reserved for maximum contrast and high-emphasis text

### Surface & Borders
- **Warm Cream** (`#FFF8F1`): Default surface color for inputs, containers, and content backgrounds
- **Deep Charcoal** (`#212121`): Card backgrounds and dark surfaces; provides contrast to light text
- **Light Gray** (`#DDDDDD`): Subtle borders and divider lines

### Semantic / Status
- **Warning Gold** (`#FFB600`): Primary warning indicator; used 5 times for cautions and alerts
- **Secondary Warning** (`#FCB900`): Secondary warning state for additional emphasis
- **Warning Orange** (`#FE9A45`): Tertiary warning state for softer cautions
- **Error Red** (`#CF2E2E`): Danger states and error messages; signals critical actions or failures

## 3. Typography Rules

### Font Family
**Primary:** `neue-haas-grotesk-display` with fallback stack: `neue-haas-grotesk-display, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`

**Secondary:** `neue-haas-grotesk-text` with fallback stack: `neue-haas-grotesk-text, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Display / H3 | neue-haas-grotesk-display | 128px | 500 | 115.2px | 0px | Hero headlines; maximum visual impact |
| Heading 1 | neue-haas-grotesk-display | 72px | 500 | 72px | 0px | Page titles; primary section headers |
| Heading 4 | neue-haas-grotesk-display | 20px | 500 | 25px | 0px | Section subheadings; medium emphasis |
| Body Text | neue-haas-grotesk-text | 16px | 500 | 24px | 0px | Primary content; default reading text |
| Body Link | neue-haas-grotesk-text | 16px | 400 | 24px | 0px | Inline links; lighter weight for visual distinction |
| Label / Span | neue-haas-grotesk-text | 16px | 500 | 24px | 0px | Form labels; button text; emphasis spans |
| Caption | neue-haas-grotesk-text | 14px | 500 | 21px | 0px | Small text; secondary information |
| Code | neue-haas-grotesk-text | 14px | 400 | 21px | 0px | Monospace visual; reduced weight for utility |

### Principles
- **Contrast through weight:** System uses primarily 400 and 500 weights; vary weight rather than size for secondary hierarchy
- **Generous line height:** Line heights exceed font size by 50% for readability and breathing room
- **Geometric clarity:** Neue Haas Grotesk's humanist sans-serif provides modern clarity without coldness
- **Limited palette:** Stick to the two font families; avoid introducing new typefaces
- **Consistent leading:** Maintain 24px base line height for body text; scale proportionally for larger sizes

## 4. Component Stylings

### Buttons

#### Primary Button

```
background-color: #212121
color: #FFFFFF
font-family: neue-haas-grotesk-text
font-size: 16px
font-weight: 500
padding: 16px 40px 16px 40px
border-radius: 16px
border: 0px solid transparent
box-shadow: none
line-height: 24px
height: 56px
min-width: 240px
```

**Hover State:** `background-color: #378DFF`; `color: #FFFFFF`
**Active State:** `background-color: #006BA1`
**Disabled:** `opacity: 0.5`; `cursor: not-allowed`

#### Secondary Button

```
background-color: rgba(255, 172, 183, 0.15)
color: #FFACB7
font-family: neue-haas-grotesk-text
font-size: 16px
font-weight: 500
padding: 16px 40px 16px 40px
border-radius: 16px
border: 2px solid #FFACB7
box-shadow: none
line-height: 24px
height: 56px
min-width: 240px
```

**Hover State:** `background-color: #FFACB7`; `color: #FFFFFF`
**Active State:** `background-color: #F78DA7`; `border-color: #F78DA7`

#### Ghost Button

```
background-color: transparent
color: #212121
font-family: neue-haas-grotesk-text
font-size: 16px
font-weight: 400
padding: 16px 32px 16px 32px
border-radius: 16px
border: 1px solid #212121
box-shadow: none
line-height: 24px
height: 56px
min-width: 180px
```

**Hover State:** `background-color: #FFF8F1`; `border-color: #212121`
**Active State:** `background-color: #212121`; `color: #FFFFFF`

#### Pill Button (Rounded)

```
background-color: #212121
color: #FFFFFF
font-family: neue-haas-grotesk-text
font-size: 16px
font-weight: 500
padding: 12px 32px 12px 32px
border-radius: 80px
border: 0px solid transparent
box-shadow: none
line-height: 24px
height: 48px
```

**Hover State:** `background-color: #378DFF`

### Cards & Containers

#### Standard Card

```
background-color: #FFFFFF
color: #212121
border-radius: 24px
border: 0px solid transparent
box-shadow: none
padding: 32px 32px 32px 32px
```

**With Background Variant:** `background-color: #FFF8F1`

#### Rounded Card (Extra Generous Radius)

```
background-color: #212121
color: #FFFFFF
border-radius: 80px
border: 0px solid transparent
box-shadow: none
padding: 48px 48px 48px 48px
```

#### Modal Container

```
background-color: #FFFFFF
border-radius: 16px
box-shadow: 0px 8px 32px rgba(0, 0, 0, 0.12)
padding: 48px 48px 48px 48px
max-width: 640px
```

**Close Button:** Positioned top-right at `32px` from edges; `background: transparent`; `font-size: 24px`; `color: #212121`

### Inputs & Forms

#### Email Input (Large Modal Style)

```
background-color: #FFF8F1
color: #212121
font-family: neue-haas-grotesk-display
font-size: 20px
font-weight: 500
padding: 16px 40px 16px 40px
border-radius: 32px
border: 0px solid transparent
box-shadow: inset 2.84px 2.84px 1.42px rgba(0, 0, 0, 0.08)
line-height: 25px
height: 104px
width: 100%
placeholder: #ABB8C3
```

**Focus State:** `box-shadow: inset 2.84px 2.84px 1.42px rgba(0, 0, 0, 0.12), 0px 0px 0px 2px #378DFF`

#### Search Input (Default)

```
background-color: #FFF8F1
color: #212121
font-family: neue-haas-grotesk-text
font-size: 16px
font-weight: 400
padding: 12px 16px 12px 16px
border-radius: 24px
border: 1px solid #DDDDDD
box-shadow: none
line-height: 24px
height: 48px
width: 100%
```

**Placeholder Color:** `#ABB8C3`
**Focus State:** `border-color: #378DFF`; `box-shadow: 0px 0px 0px 2px rgba(55, 141, 255, 0.1)`

#### Checkbox / Radio

```
width: 20px
height: 20px
border-radius: 4px
border: 2px solid #212121
background-color: #FFFFFF
```

**Checked State:** `background-color: #378DFF`; `border-color: #378DFF`

### Navigation

#### Primary Navigation

```
background-color: transparent
color: rgba(33, 33, 33, 0.8)
font-family: neue-haas-grotesk-text
font-size: 16px
font-weight: 400
padding: 0px 0px 0px 0px
border-radius: 0px
border: 0px solid transparent
box-shadow: none
line-height: 24px
height: auto
```

**Nav Item Hover:** `color: #378DFF`; `border-bottom: 2px solid #378DFF`
**Active State:** `color: #212121`; `font-weight: 500`; `border-bottom: 2px solid #212121`

#### Breadcrumb Navigation

```
font-family: neue-haas-grotesk-text
font-size: 14px
font-weight: 400
color: #ABB8C3
padding: 8px 0px 8px 0px
line-height: 21px
```

**Separator:** ` / ` in color `#DDDDDD`
**Current Item:** `color: #212121`; `font-weight: 500`

### Links

#### Inline Link

```
color: #378DFF
text-decoration: none
font-family: neue-haas-grotesk-text
font-size: 16px
font-weight: 400
line-height: 24px
border-bottom: 1px solid transparent
```

**Hover State:** `border-bottom: 1px solid #378DFF`; `color: #006BA1`
**Active State:** `color: #005A87`

#### Link Button (Text Link with Background)

```
background-color: transparent
color: #212121
font-family: neue-haas-grotesk-text
font-size: 14px
font-weight: 500
padding: 8px 12px 8px 12px
border-radius: 12px
border: 0px solid transparent
line-height: 21px
```

**Hover State:** `background-color: #FFF8F1`; `color: #378DFF`

### Badges

#### Status Badge

```
background-color: rgba(255, 172, 183, 0.15)
color: #F78DA7
font-family: neue-haas-grotesk-text
font-size: 12px
font-weight: 500
padding: 4px 12px 4px 12px
border-radius: 8px
border: 0px solid transparent
line-height: 18px
height: 28px
```

#### Warning Badge

```
background-color: rgba(255, 182, 0, 0.15)
color: #FFB600
font-family: neue-haas-grotesk-text
font-size: 12px
font-weight: 500
padding: 4px 12px 4px 12px
border-radius: 8px
border: 0px solid transparent
line-height: 18px
```

#### Error Badge

```
background-color: rgba(207, 46, 46, 0.15)
color: #CF2E2E
font-family: neue-haas-grotesk-text
font-size: 12px
font-weight: 500
padding: 4px 12px 4px 12px
border-radius: 8px
border: 0px solid transparent
line-height: 18px
```

## 5. Layout Principles

### Spacing System

**Base Unit:** `8px`

**Scale with Usage Context:**
- **Micro spacing:** `4px` (gap between inline elements, icon-to-text spacing)
- **Extra small:** `8px` (padding in dense components, tight gaps)
- **Small:** `12px` (gaps between form fields, label spacing)
- **Base:** `16px` (standard padding, comfortable margins)
- **Medium:** `20px` (section internal padding, moderate margins)
- **Large:** `24px` (container padding, section spacing)
- **X-large:** `32px` (major section spacing, container internal padding)
- **2X-large:** `40px` (between major layout blocks)
- **3X-large:** `48px` (significant vertical separation)
- **4X-large:** `64px` (hero section spacing, page-level separation)

**Usage Context:**
- **Horizontal padding:** Containers use `16px–40px` depending on viewport and content
- **Vertical margins:** Sections separated by `32px–64px` based on visual weight
- **Gap spacing:** Grid and flex gaps use `16px–40px` for breathing room

### Grid & Container

- **Max container width:** `1200px` (desktop)
- **Gutter width:** `24px` (space between columns on desktop)
- **Column strategy:** Flexible 12-column grid; components span 1–12 columns based on context
- **Tablet max width:** `768px`; gutter reduced to `16px`
- **Mobile max width:** `375px`; single-column layout with `16px` side margins

**Section Patterns:**
- **Hero section:** Full bleed background with `64px` vertical padding; centered content max `960px`
- **Content section:** Max width container with `48px` horizontal padding on desktop; alternating left-right alignment for visual interest
- **Card grid:** 3-column on desktop, 2-column on tablet, 1-column on mobile; `24px` gap between cards
- **Sidebar layout:** 70/30 or 60/40 split; gutter of `32px` between columns

### Whitespace Philosophy

Whitespace is treated as a design element in this system—it provides visual rest, establishes hierarchy, and improves cognitive processing. The design embraces generous margins around content blocks, creating what feels like "breathing room" for users. Vertical whitespace typically exceeds horizontal whitespace, encouraging downward scanning and progressive disclosure. Container padding is never tight; minimum internal padding is `16px`, with preferred padding at `24px–32px` for most surfaces. Background colors (cream `#FFF8F1` vs. white `#FFFFFF`) are used strategically to define content zones without heavy borders.

### Border Radius Scale

- **Sharp/Minimal:** `0px` (used rarely; reserved for technical components or data tables)
- **Subtle:** `8px` (badges, small tags, tight form elements)
- **Standard:** `12px` (medium buttons, secondary inputs, utility badges)
- **Comfortable:** `16px` (primary buttons, standard cards, modals)
- **Generous:** `24px` (large input fields, card variants)
- **Extra Generous:** `32px` (search inputs, prominent form fields)
- **Pill/Maximum:** `80px` (pill-shaped buttons, ultra-rounded cards, emphasis containers)
- **Organic/Images:** `10.5%` (used on images for soft, natural appearance without harsh corners)

**Component Application:**
- Buttons: `16px` standard, `80px` for pill variants
- Cards: `24px` standard, `80px` for emphasis variants
- Input fields: `24px` standard, `32px` for large search inputs
- Images: `10.5%` for consistent organic feel
- Badges: `8px` for compact appearance

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| 0 (Flat) | `box-shadow: none` | Standard buttons, links, text elements; default state |
| 1 (Subtle) | `box-shadow: 0px 1px 2px rgba(0, 0, 0, 0.04)` | Hover states on flat elements; delicate lift |
| 2 (Inset Depth) | `box-shadow: inset 2.84px 2.84px 1.42px rgba(0, 0, 0, 0.08)` | Input fields; searchable form elements; pressed appearance |
| 3 (Card Elevation) | `box-shadow: 0px 4px 12px rgba(0, 0, 0, 0.08)` | Standard cards; floating containers |
| 4 (Modal Elevation) | `box-shadow: 0px 8px 32px rgba(0, 0, 0, 0.12)` | Modals; overlays; maximum focus elements |
| 5 (Hover Lift) | `box-shadow: 0px 12px 24px rgba(0, 0, 0, 0.15)` | Card hover states; interactive elevation |

**Shadow Philosophy:**

Shadows in this system are minimal and purposeful—they create depth only where necessary to distinguish interactive or floating elements from the background. The system favors inset shadows for input fields, creating a subtle "pressed" or "recessed" appearance that improves usability by visually containing content. Elevation is achieved primarily through layering and color contrast rather than aggressive shadows; when shadows are used, they employ muted opacity (`0.08–0.15` on black) to maintain the clean, modern aesthetic. Shadows are never sharp or dark; soft blur values (`8px–32px`) ensure they feel natural and non-distracting.

## 7. Do's and Don'ts

### Do

- **Use the two-font system consistently:** Neue Haas Grotesk Display for headlines and emphasis; Neue Haas Grotesk Text for body and UI
- **Leverage color sparingly for meaning:** Pink (`#FFACB7`) for warmth and personality; Blue (`#378DFF`) for primary actions; Reserve status colors (gold, red) for semantic states only
- **Prioritize whitespace:** Generous padding and margins create visual hierarchy and improve readability; avoid cramped layouts
- **Maintain generous border radius:** Use `16px` as the default; only reduce to `8px` for small utility components; use `80px` for emphasis
- **Apply shadows with restraint:** Use inset shadows on inputs; subtle shadows on cards; reserve modal-level shadows for overlays
- **Scale typography through weight and size together:** Pair size increases with weight changes for clarity (e.g., 72px/500 for H1)
- **Establish clear focus states:** Buttons and inputs must have obvious `:focus` states (typically a colored border and subtle shadow)
- **Use background colors to define zones:** Cream (`#FFF8F1`) for secondary areas; white (`#FFFFFF`) for primary content; deep charcoal (`#212121`) for dark cards
- **Respect the modal interaction pattern:** Modals use white backgrounds, generous padding, and top-right close buttons; overlay is semi-transparent black

### Don't

- **Don't introduce new typefaces:** Restrict to Neue Haas Grotesk family; resist the temptation to add script fonts or serif families
- **Don't overuse color:** Stick to the defined palette; avoid adding arbitrary accent colors for individual components
- **Don't use harsh shadows:** Avoid dark, sharp shadows; maintain soft blur and low opacity (max `0.15`)
- **Don't create cramped containers:** Minimum internal padding is `16px`; preferred is `24px–32px`
- **Don't forget focus states:** Every interactive element must have clear `:focus` and `:active` states for accessibility
- **Don't mix radius scales arbitrarily:** Use the defined scale consistently; avoid one-off radius values
- **Don't disable buttons with reduced opacity alone:** Pair opacity reduction with `cursor: not-allowed` and clear visual distinction
- **Don't use pure black for body text:** Use `#212121` (deep charcoal) for better readability and warmth
- **Don't forget loading and error states:** All forms and interactive elements need clear feedback (spinners, error messages, success confirmations)
- **Don't ignore responsive behavior:** Containers, padding, and typography must scale across breakpoints; test on all device sizes

## 8. Responsive Behavior

### Breakpoints

| Breakpoint Name | Width | Key Changes |
|-----------------|-------|-------------|
| Mobile | 320px–480px | Single-column layout; `16px` side margins; `14px–16px` typography; full-width inputs; stacked navigation |
| Small Mobile | 481px–600px | Single-column with adjusted margins; `16px` base typography |
| Tablet | 601px–1024px | 2-column layout on occasion; `24px` side margins; navigation collapses to hamburger above 768px; `16px–18px` typography |
| Desktop | 1025px–1440px | Multi-column grids (2–3 columns); `32px` side margins; full navigation visible; `16px–20px` typography |
| Large Desktop | 1441px+ | Max container width `1200px` centered; generous side margins; full feature set visible |

### Touch Targets

- **Minimum touch target:** `48px × 48px` (mobile buttons, icon buttons, checkboxes)
- **Comfortable touch target:** `56px × 56px` (primary CTAs, navigation items)
- **Spacing between targets:** Minimum `8px` horizontal, `12px` vertical to prevent accidental taps
- **Link padding:** Minimum `8px` around link text for comfortable tapping
- **Form field height:** `48px` minimum on mobile; `56px–64px` on desktop for comfortable interaction

### Collapsing Strategy

**On Mobile (< 601px):**
- Hide desktop navigation; replace with hamburger menu or tab bar
- Convert 2–3 column layouts to single-column stacking
- Reduce typography size by 2–4px; maintain line-height ratio
- Increase padding-bottom on buttons and inputs to `16px` for tap-friendly sizing
- Full-width modals with `16px` padding instead of fixed max-width
- Reduce hero section vertical padding to `32px` from `64px`

**On Tablet (601px–1024px):**
- Display simplified navigation (subset of items visible, overflow in menu)
- Use 2-column grids where appropriate; maintain `16px–24px` gap
- Slightly reduce horizontal padding to `24px` for content containers
- Headings scale slightly; body typography remains consistent
- Card grids switch to 2 columns from 3

**On Desktop (1025px+):**
- Full navigation visible; side-by-side layout with gutters
- Multi-column grids (3+ columns) with `24px–32px` gaps
- Full typography scale applied
- Max container width enforced at `1200px` with centered alignment
- Hover states fully visible and interactive

**Typography Scaling:**
- H1: `72px` on desktop → `48px` on tablet → `32px` on mobile
- H4: `20px` on desktop → `18px` on tablet → `16px` on mobile
- Body: `16px` consistent across all breakpoints (minimum readable size)
- Always maintain line-height ratio: scale with font size proportionally

## 9. Agent Prompt Guide

### Quick Color Reference

- **Primary CTA:** Vibrant Blue (`#378DFF`)
- **Secondary CTA / Accent:** Warm Pink (`#FFACB7`)
- **Primary Text / Heading:** Deep Charcoal (`#212121`)
- **Background (Primary):** White (`#FFFFFF`)
- **Background (Secondary):** Warm Cream (`#FFF8F1`)
- **Success / Positive:** Teal Blue (`#007CBA`)
- **Warning / Caution:** Warning Gold (`#FFB600`)
- **Error / Danger:** Error Red (`#CF2E2E`)
- **Disabled / Muted Text:** Muted Gray (`rgba(33, 33, 33, 0.8)`)
- **Border / Divider:** Light Gray (`#DDDDDD`)
- **Dark Card Background:** Deep Charcoal (`#212121`)

### Iteration Guide

1. **Typography Foundation:** All text uses Neue Haas Grotesk (Display for headlines, Text for body). Default to weight 400 for body, 500 for headings and labels. Match font-size to line-height in the Hierarchy table; never deviate without strong rationale.

2. **Color Consistency:** Apply `#378DFF` (Blue) to primary interactive elements; `#FFACB7` (Pink) to secondary or warm accents; `#212121` (Charcoal) to all body text and dark containers. Reserve status colors (gold, red) only for semantic states.

3. **Spacing Discipline:** Base unit is `8px`. All margins, padding, and gaps must be multiples of `4px` or `8px`. Minimum container padding is `16px`; standard is `24px–32px`. Vertical separation between major sections is `32px–64px`.

4. **Button Standards:** Primary buttons are `#212121` background with white text, `16px` padding, `16px` border-radius. Secondary buttons are transparent background with `#FFACB7` border and text. Pill buttons use `80px` border-radius. All buttons have clear `:hover` and `:focus` states.

5. **Input / Form Styling:** Inputs use `#FFF8F1` background, `#212121` text, `24px–32px` border-radius, `16px` padding. Large inputs (modals, search) use `20px` font-size and `104px` height. Apply inset shadow `rgba(0, 0, 0, 0.08)` to create recessed appearance. Focus state adds colored border (`#378DFF`) and subtle outer shadow.

6. **Card & Container Design:** Standard cards use `24px` border-radius, `24px–32px` padding, white background or cream background. Dark cards use `#212121` background with white text and `80px` border-radius for emphasis. Modals add `0px 8px 32px rgba(0, 0, 0, 0.12)` shadow and `48px` padding.

7. **Whitespace as Visual Tool:** Generous margins and padding define content zones and visual hierarchy. Never create tight layouts; favor breathing room. Use background colors (cream vs. white) to delineate sections instead of heavy borders.

8. **Responsive Adaptation:** Scale containers, padding, and typography across breakpoints using the defined breakpoint table. Mobile layouts collapse to single column; tablet uses 2 columns; desktop uses 3+ columns with consistent `24px` gaps. Typography size scales with breakpoint; line-height ratio stays constant.

9. **Depth Through Shadow:** Limit shadows to inset (inputs), subtle (`0px 1–2px`), card (`0px 4–12px`), and modal (`0px 8–32px`) levels. Shadows are always soft-blurred and low-opacity (`0.04–0.15`). Flat elements (buttons, text) use no shadow; elevation is created through layering and color contrast.

10. **Accessibility Integration:** Every interactive element must have focus, hover, and active states. Links use underline or color change; buttons use background or border change. Form fields have visible labels and error messaging. Minimum touch target is `48px`. All text meets WCAG contrast ratios (min 4.5:1 for body, 3:1 for large text).
