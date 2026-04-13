# Design System: High-End Editorial AI Interface

## 1. Overview & Creative North Star

**Creative North Star: "The Luminescent Curator"**

This design system is engineered to feel like an elite, private digital club rather than a standard SaaS platform. It moves away from the "industrial" look of traditional HR tools toward a high-end editorial experience. By utilizing a "Near-Black" foundation punctuated by "Vibrant Teal" light-leaks, the interface feels less like a grid of data and more like a curated intelligence hub.

The system breaks the "template" aesthetic through:
*   **Intentional Asymmetry:** Strategic use of white space and off-center alignments that mimic modern editorial layouts.
*   **Tonal Depth:** Replacing harsh lines with atmospheric shifts in background values.
*   **Bespoke Glassmorphism:** Using depth and blur to create a sense of tactile, frosted layers that suggest a premium, multi-dimensional workspace.

---

## 2. Colors

The color palette is rooted in the depth of midnight, using the light of high-tech intelligence (Cyan) to guide the eye.

### Palette Roles
*   **Background (`#0c1516`):** The canvas. A deep, near-black teal that feels more sophisticated than pure hex black.
*   **Primary (`#00f5ff` / `primary_container`):** The signal. Reserved strictly for "Success" actions, interactive focal points, and glowing accents.
*   **Neutral/Surface:** A series of stepped teals (`surface_container_low` to `highest`) used to define hierarchy without borders.
*   **Accent Pink (`#EC4899`):** Used sparingly as a "Counter-Signal" for status badges or critical AI insights to break the monochromatic flow.

### The "No-Line" Rule
Traditional 1px solid borders are strictly prohibited for layout sectioning. Separation must be achieved through:
1.  **Tonal Shifts:** Placing a `surface_container_low` card atop a `background` base.
2.  **Negative Space:** Using large, intentional gaps from the spacing scale.
3.  **Light Blooms:** Using soft cyan radial gradients (`primary` at 5-10% opacity) behind content blocks to define their boundaries.

### The "Glass & Gradient" Rule
Main CTAs and hero sections should employ a linear gradient (e.g., `secondary_container` to `primary_container`) at a 135-degree angle. This adds "soul" and dimension, preventing the interface from feeling flat or sterile.

---

## 3. Typography

The typography uses **Inter** not as a utility font, but as an authoritative editorial voice.

*   **Display & Headlines:** Use `display-lg` and `headline-lg` with tight tracking (-2%) and high contrast against the dark background. Use `primary` or `white` for these to command attention.
*   **Body Text:** `body-md` and `body-lg` utilize `on_surface_variant` (#b9caca) to reduce eye strain. The lowered contrast ensures that headlines remain the primary focal point.
*   **Labels:** All-caps `label-sm` with increased letter spacing (+5%) should be used for metadata and category tags to evoke a "technical luxury" feel.

---

## 4. Elevation & Depth

Hierarchy is communicated through **Atmospheric Layering** rather than structural geometry.

*   **The Layering Principle:** Treat the UI as physical layers of frosted glass.
    *   *Base:* `surface` (`#0c1516`)
    *   *Section:* `surface_container_low`
    *   *Interactive Card:* `surface_container_high`
*   **Ambient Shadows:** Floating elements (Modals, Hovered Cards) use a 48px blur shadow colored with a 10% opacity version of `primary_container`. This mimics a soft glow emanating from the AI "engine" beneath the surface.
*   **The "Ghost Border" Fallback:** If a boundary is functionally required for accessibility, use a 1px border with `outline_variant` at **15% opacity**.
*   **Interactive Glows:** On hover, cards should transition their border from "Ghost" to a `primary` glow (0.5px solid with a 4px outer bloom).

---

## 5. Components

### Buttons
*   **Primary:** High-contrast `primary_container` background with `on_primary` text. 24px rounded corners.
*   **Secondary (Glass):** Semi-transparent `surface_bright` (20% opacity) with a `backdrop-blur` of 12px.
*   **Tertiary:** Ghost style; text-only with a `primary` underline that expands on hover.

### Premium Form Inputs
*   **Default:** `surface_container_lowest` background, 16px rounded corners. No border, only a subtle inner shadow.
*   **Focus:** The background shifts to `surface_container_low` and a 1px "Ghost Border" of `primary` appears with a 5% inner glow.

### Information Cards
*   Forbid divider lines.
*   **Anatomy:** Use `title-md` for the header, `body-sm` for descriptions, and a `label-md` for metadata.
*   **Separation:** Content within the card is separated by vertical rhythm (16px or 24px increments) rather than strokes.

### AI-Specific Components
*   **The Glow Badge:** A selection chip with a `primary` text color and a 1px `primary` border at 30% opacity, featuring a soft `primary` radial gradient behind it.
*   **The Intelligence Bloom:** A subtle, animated cyan glow that appears behind AI-generated insights to signify "live" data processing.

---

## 6. Do's and Don'ts

### Do
*   **DO** use the grid texture sparingly. It should only appear on the `surface` layer, never inside elevated glass containers.
*   **DO** embrace "Breathing Room." If a section feels crowded, increase the padding by 1.5x.
*   **DO** use asymmetry. Place hero text on the left with a large, glowing interactive element offset to the right.

### Don't
*   **DON'T** use pure white (#FFFFFF) for body text; it is too harsh against the near-black background. Use `on_surface_variant`.
*   **DON'T** use 90-degree corners. Everything must feel approachable and high-end with a minimum of 16px radius.
*   **DON'T** use standard drop shadows. If it doesn't look like light is passing through glass, the shadow is too heavy.
*   **DON'T** use solid dividers. If you need to separate content, use a 1px tall gradient that fades to 0% at both ends.