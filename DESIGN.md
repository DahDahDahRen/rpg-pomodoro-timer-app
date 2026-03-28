# Design System Documentation: Focus Quest

## 1. Overview & Creative North Star: "Tactile Epicism"

This design system moves away from the sterile, "SaaS-standard" aesthetic to embrace **Tactile Epicism**. The goal is to blend the high-contrast clarity of a luxury editorial magazine with the rewarding, kinetic energy of a modern RPG.

Instead of a rigid, boxed-in grid, we utilize **intentional asymmetry** and **overlapping tonal layers**. By treating the UI as a series of physical, weighted surfaces—rather than flat pixels—we create a sense of quest-like importance for every task. The "Heroic Canvas" approach ensures that even a simple timer feels like a high-stakes adventure, achieved through dramatic typography scales and a warm, sophisticated palette.

---

## 2. Colors: The Warmth of Achievement

The color strategy is rooted in the "Tomato Red" primary, but elevated through a sophisticated light-mode foundation that uses warmth to prevent eye fatigue during focus sessions.

### The "No-Line" Rule

**Explicit Instruction:** Designers are prohibited from using 1px solid borders to define sections or containers. Boundary definition must be achieved through:

1. **Background Color Shifts:** Placing a `surface_container_low` element against a `surface` background.

2. **Tonal Transitions:** Using subtle shifts in the surface hierarchy to imply edges.

### Surface Hierarchy & Nesting

Treat the UI as a series of stacked materials. Use the following tiers to define depth:

- **Base:** `surface` (#fff4f3) for the main application background.

- **Sections:** `surface_container_low` (#ffedec) for large content areas.

- **Cards/Elements:** `surface_container_lowest` (#ffffff) to provide a "pop" of clean white for primary interactive content.

- **In-set UI:** `surface_container_high` (#ffdada) for nested elements like progress bar tracks.

### The "Glass & Gradient" Rule

To escape the "flat-UI" trap, floating elements (e.g., active quest cards or modal timers) should utilize **Glassmorphism**. Use a semi-transparent `surface` color with a `backdrop-blur` of 20px-40px.

- **Signature Textures:** For high-impact moments (CTAs, Level-Up screens), use a linear gradient transitioning from `primary` (#ad2913) to `primary_container` (#ff775e) at a 135-degree angle. This adds "soul" and professional depth.

---

## 3. Typography: Editorial Authority

The system pairs the geometric quirkiness of **Space Grotesk** with the utilitarian precision of **Inter**.

- **Display & Headlines (Space Grotesk):** Used for "Quest Titles" and "Timer Digits." The high x-height and aggressive geometry evoke a sense of modern heroism.

- _Usage:_ `display-lg` (3.5rem) should be used for the Pomodoro countdown to make time feel monumental.

- **Title & Body (Inter):** Used for task descriptions and UI metadata. Inter provides a neutral, professional balance to the expressive headlines.

- _Usage:_ `title-md` (1.125rem) for task lists to ensure maximum readability during high-intensity focus.

---

## 4. Elevation & Depth: Tonal Layering

We reject the traditional "drop shadow" in favor of **Tonal Layering**.

- **The Layering Principle:** Depth is achieved by "stacking." A `surface_container_lowest` card placed on a `surface_container_low` section creates a soft, natural lift without the "dirty" look of standard shadows.

- **Ambient Shadows:** If an element must float (e.g., a floating action button), use a diffused shadow:

- _Specs:_ `Y: 12px, Blur: 24px, Spread: -4px`.

- _Color:_ Use a tinted version of `on_surface` (#4d2124) at 6% opacity. This mimics natural light reflecting off the warm surface.

- **The "Ghost Border" Fallback:** For accessibility in complex lists, use a "Ghost Border": the `outline_variant` (#df9c9e) token at **15% opacity**. Never use 100% opaque strokes.

---

## 5. Components

### Quest Buttons

- **Primary:** A gradient fill (`primary` to `primary_container`) with `xl` (1.5rem) roundedness. This creates an organic, "tomato-like" tactile feel.

- **Tertiary:** No background, no border. Use `primary` text weight `600` with an icon.

### The RPG Progress Bar (XP Bar)

- **Track:** `surface_container_highest` (#ffd2d3).

- **Indicator:** `secondary` (#176a21) to signify growth and vitality.

- **Style:** No borders. Use the `full` roundedness scale. For "Quest Completion," add a subtle `primary_fixed` glow effect using the Ambient Shadow rule.

### Tomato Indicators (Status Chips)

- Instead of standard circular pips, use a slightly asymmetrical "organic" shape (Border-radius: `60% 40% 50% 50% / 40% 50% 50% 60%`).

- **Active:** `primary` fill.

- **Pending:** `primary_container` fill.

### Cards & Lists

- **Constraint:** Forbid the use of divider lines.

- **Execution:** Use `2.5rem` (Spacing 10) of vertical white space or a subtle background shift to `surface_container_low` to distinguish between quest items.

---

## 6. Do’s and Don’ts

### Do

- **Do** use `display-lg` for focus timers—time should feel big and important.

- **Do** embrace white space. If an interface feels "crowded," increase the spacing token rather than adding a border.

- **Do** use `secondary_container` (green) for rewards and XP—it provides a refreshing visual break from the high-energy `primary` red.

### Don’t

- **Don’t** use pure black (#000000) for shadows or text. Always use the `on_surface` (#4d2124) or `on_background` palette to maintain the "warm editorial" vibe.

- **Don’t** use standard `0.5rem` corners for everything. Mix `xl` (1.5rem) for large containers and `md` (0.75rem) for smaller chips to create a sophisticated visual rhythm.

- **Don’t** use 1px dividers. If you can't separate content with color or space, re-evaluate the information architecture.
