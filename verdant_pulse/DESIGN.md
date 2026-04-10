# Design System Strategy: The Organic Editorial

## 1. Overview & Creative North Star
**Creative North Star: "The Clinical Greenhouse"**

This design system rejects the sterile, boxy aesthetic of traditional medical software in favor of an **Organic Editorial** experience. We are moving beyond "clean" into "sophisticated vitality." The goal is to make the user feel like they are reading a high-end wellness publication rather than filling out a digital form.

To break the "template" look, we utilize **Intentional Asymmetry** and **Tonal Depth**. Instead of centering everything, we lean into generous white space (using the `surface` and `surface-container-low` tokens) and overlapping elements. A card might bleed off-center, or a headline might overlap a soft-edged image, creating a sense of movement and life that mirrors biological systems.

---

### 2. Colors & Surface Philosophy
Our palette is rooted in botanical greens and atmospheric neutrals. The focus is on *vibrancy through restraint*.

*   **Primary (`#0d631b`)**: Used for "Growth" actions. It is our authoritative signature green.
*   **Secondary (`#4c616c`)**: A professional slate that grounds the design, used for technical data and secondary navigational elements.
*   **Tertiary (`#923357`)**: A muted plum used sparingly to highlight "Critical Health Markers" or "Attention Required" moments without the harshness of a pure error red.

**The "No-Line" Rule:**
In this system, **1px solid borders are strictly prohibited** for sectioning. We define boundaries through tonal shifts. A `surface-container-low` section sitting on a `surface` background provides all the separation the eye needs.

**The "Glass & Gradient" Rule:**
To provide visual "soul," use subtle linear gradients on primary CTAs—transitioning from `primary` to `primary-container`. For floating nutrition summaries or modal overlays, use **Glassmorphism**: apply `surface_container_lowest` with a 70% opacity and a `24px` backdrop-blur. This makes the UI feel light and breathable.

---

### 3. Typography: The Modern Monologue
We pair two sans-serifs to balance clinical precision with approachable warmth.

*   **Display & Headlines (Manrope):** Chosen for its geometric but friendly structure. Use `display-lg` (3.5rem) for hero stats and `headline-md` (1.75rem) for question headers. High-contrast scaling is encouraged—don't be afraid of large headlines next to small, precise body text.
*   **Body & Labels (Lexend):** Designed specifically to reduce cognitive load and improve reading speed. Use `body-lg` (1rem) for all expert advice text to ensure maximum legibility.

**Hierarchy Tip:** Always use `on-surface-variant` for helper text and `on-surface` for primary content to create an editorial "depth of field."

---

### 4. Elevation & Depth: Tonal Layering
We do not use shadows to create "pop"; we use layers to create "presence."

*   **The Layering Principle:** 
    *   **Level 0 (Base):** `surface` (#f5fced).
    *   **Level 1 (Sectioning):** `surface-container-low`.
    *   **Level 2 (Active Cards):** `surface-container-lowest` (pure white).
    By stacking these, you create a soft, natural lift that feels like physical paper sheets.
*   **Ambient Shadows:** If a floating element (like a FAB or a Tooltip) requires a shadow, use a `12%` opacity version of `on-secondary-container` with a `32px` blur. Never use black or pure grey for shadows; always tint them with the surface color.
*   **The "Ghost Border":** If accessibility requires a stroke (e.g., in high-contrast modes), use `outline-variant` at `15%` opacity. It should be felt, not seen.

---

### 5. Components

#### Cards (The Nutrition Expert Layout)
*   **Style:** No borders. Use `xl` (1.5rem) corner radius.
*   **Layout:** Question cards should use `surface-container-highest` for the active state. Forbid divider lines; separate "Question" from "Explanation" using `32px` of vertical white space.

#### Buttons (Action Signature)
*   **Primary:** Fill with a gradient from `primary` to `primary_container`. Text is `on_primary`. Shape: `full` (pill-shaped).
*   **Secondary:** No fill. Use `on_surface` text with a `Ghost Border`.
*   **States:** On hover, increase the surface tint—do not just darken the color.

#### Progress Bars (The Vitality Tracker)
*   **Track:** `surface-container-highest`.
*   **Indicator:** `primary` with a subtle glow (a low-opacity shadow of the same color).
*   **Shape:** `full` roundedness for both track and indicator to mimic organic forms.

#### Input Fields
*   **Style:** Minimalist. No bottom line. Use a `surface-container-low` background with `md` (0.75rem) corners.
*   **Focus State:** Transition the background to `surface-container-highest` and the label to `primary`.

#### Chips (Dietary Tags)
*   **Filter Chips:** Use `secondary-container` with `on-secondary-container` text. When selected, switch to `primary` with `on-primary` text.

---

### 6. Do’s and Don'ts

*   **DO** use "Intentional Breathing Room." If you think there is enough margin, double it.
*   **DO** use `tertiary` for sugar or caloric warnings—it feels expert-led rather than alarmist.
*   **DON'T** use 100% black (#000000) for text. Use `on-surface` (#171d14) to maintain the organic, soft-black feel.
*   **DON'T** use standard Material Design "Drop Shadows." Stick to Tonal Layering.
*   **DO** use asymmetry. Place an image of a fresh ingredient so it slightly overlaps the edge of a `surface-container-lowest` card.
*   **DON'T** use dividers. If two pieces of content need separation, use a background color shift or a `2rem` vertical gap.