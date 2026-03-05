# Material Design 3 / Android UI Patterns Uncommon or Missing from Web UI Libraries

## 1. Tonal Elevation Surface System (Surface Container Hierarchy)

**What it looks like and how it behaves:**
Instead of using box-shadows to communicate depth (the classic web approach), M3 uses *tonal color shifts*. A component at a higher elevation gets a surface color that is slightly more tinted toward the primary color. There are five surface container levels: `surfaceContainerLowest`, `surfaceContainerLow`, `surfaceContainer`, `surfaceContainerHigh`, `surfaceContainerHighest`. Each level shifts the surface color by blending in more of the primary tone. In dark mode, higher elevation surfaces become *lighter* (tinted), not darker.

**Where it appears in Android:**
Everywhere. A card sitting on a page has a different tonal surface than the background. A bottom sheet has a higher tonal surface than the content behind it. The navigation drawer, dialogs, menus -- all use tonal elevation rather than drop shadows. Google apps like Gmail, Google Keep, and Google Photos all use this system.

**Why it works well:**
Shadows are problematic in dark mode (dark on dark looks muddy). Tonal elevation communicates hierarchy through color temperature rather than light simulation, which works equally well in light and dark themes. It also ties the entire UI together chromatically because the tint comes from the primary color.

**How it could be implemented on web:**
Use the `@material/material-color-utilities` TypeScript library (available on npm) to generate all surface container tokens from a single seed color. Map them to CSS custom properties (`--surface-container-low`, etc.) and apply them instead of box-shadows for hierarchy. The library operates in the HCT (Hue, Chroma, Tone) perceptual color space for accurate tonal steps.

**Web equivalent and why it falls short:**
Web libraries like shadcn use a single `--card` / `--background` / `--popover` distinction with optional box-shadows. There is no graduated tonal system. The result is a flat hierarchy where the only depth cue is a shadow, which breaks down in dark mode and doesn't provide the chromatic cohesion that tonal surfaces offer.

---

## 2. Dynamic Color Extraction (Material You)

**What it looks like and how it behaves:**
The system extracts a "seed" color from the user's wallpaper (or a content image, like an album cover), then algorithmically generates an entire color scheme: 5 tonal palettes (Primary, Secondary, Tertiary, Neutral, Neutral Variant), each with 13 tonal levels, yielding 65 tokens. Every component on screen is themed from these tokens. The scheme updates live when the wallpaper changes.

**Where it appears in Android:**
System-wide on Android 12+. Google Clock, Calculator, Settings, and all first-party apps derive their accent colors from the wallpaper. Spotify and other third-party apps can opt in. Google Photos uses content-based dynamic color for individual photo details screens.

**Why it works well:**
It creates deep personalization without requiring the user to pick colors. It guarantees accessible contrast ratios because the algorithm enforces minimum tonal distance between foreground and background. It also ensures visual harmony because all colors derive from one seed.

**How it could be implemented on web:**
Use `@material/material-color-utilities` in TypeScript. Call `themeFromImage(imageElement)` to extract a seed color from any `<img>` element, or `themeFromSourceColor(argb)` from a hex value. The library returns a complete `Theme` object with light and dark schemes. Map the resulting color roles to CSS custom properties and apply them to the document root. For image-based extraction, use a `<canvas>` to sample dominant colors.

**Web equivalent and why it falls short:**
Web theming is almost always static. shadcn/ui has a fixed set of HSL tokens you configure at build time. There is no runtime color derivation, no perceptual color space, and no guarantee of contrast ratios across the generated palette. CSS `color-mix()` and relative color syntax get closer but don't provide the full algorithmic scheme generation.

---

## 3. Bottom Sheets (Standard vs. Modal)

**What it looks like and how it behaves:**
Two distinct patterns exist. **Standard bottom sheets** are persistent surfaces anchored to the bottom that coexist with the main content -- the user can interact with both simultaneously. They have three snap points: collapsed (peek height showing a drag handle and summary), half-expanded, and fully expanded. **Modal bottom sheets** dim the background with a scrim and block interaction with the content underneath; they are the dialog equivalent that slides up from the bottom.

Both types support drag-to-dismiss (pull down to close), velocity-based flinging (a fast swipe down dismisses regardless of position), and the drag handle is a small pill-shaped indicator at the top.

**Where it appears in Android:**
Google Maps uses a standard bottom sheet extensively -- the place details panel is always visible at the bottom, peekable, and expandable while the map remains interactive. Google Sheets uses modal bottom sheets for formatting options. The Android share sheet is a modal bottom sheet.

**Why it works well:**
Standard bottom sheets solve a fundamental problem: showing supplementary content without navigation. The user never leaves the main view. The three snap points let the sheet reveal progressive detail. Modal bottom sheets are better than centered dialogs on mobile because they are closer to the thumb zone and feel more natural to dismiss via gesture.

**How it could be implemented on web:**
Requires a combination of CSS (fixed/sticky positioning, transitions) and JS (touch/pointer event handling for drag, velocity calculation for fling-to-dismiss, snap point logic). The `<dialog>` element can be repurposed for modal sheets. Spring physics for the snap animation would require a JS animation library or manual spring math. The drag handle needs touch event listeners with `touch-action: none`.

**Web equivalent and why it falls short:**
Web has modal dialogs (centered) and sometimes drawer components (side panels). shadcn's Sheet component slides from the side or bottom but is always modal and has no snap points, no peek state, no velocity-based dismissal, and no standard (non-modal) variant. The concept of a persistent, draggable, multi-snap bottom panel that coexists with the main content is almost entirely absent from web UI libraries.

---

## 4. Shape Morphing (FAB to Sheet, FAB Menu)

**What it looks like and how it behaves:**
A Floating Action Button smoothly transforms into a larger surface (a sheet, a card, a menu) via continuous shape and size interpolation. The FAB's rounded-rectangle outline animates its corner radius, width, and height to become the target surface. The transition is reversible -- dismissing the surface morphs it back into the FAB. M3 Expressive (2025) formalized the **FAB Menu** pattern: tapping the FAB expands it into a small menu panel with 2-5 action items, replacing the old "speed dial" pattern of stacking mini-FABs.

**Where it appears in Android:**
Google Keep: the FAB morphs into the new note creation surface. Gmail (M3 Expressive): the compose FAB expands into a menu. Google Tasks: FAB morphs into an input field.

**Why it works well:**
It maintains spatial continuity -- the user sees where the new surface came from and can mentally reverse the action. It eliminates the jarring "pop in" of a dialog appearing from nowhere. The morphing animation communicates that the FAB and the resulting surface are the same object in different states.

**How it could be implemented on web:**
Use CSS `clip-path` animations or animate `border-radius`, `width`, `height`, and `transform` simultaneously. The View Transitions API (now Baseline in all major browsers as of late 2025 for same-document transitions) can handle this with `view-transition-name` to link the FAB element and the resulting surface. For the icon morphing (plus to X), use SVG path animation or two overlapping elements with crossfade.

**Web equivalent and why it falls short:**
Web has no equivalent. Buttons open modals/popovers with no spatial relationship. The button and the resulting dialog are completely separate DOM elements with no visual continuity. shadcn's Dialog simply fades/scales in from the center with no connection to the trigger element.

---

## 5. Predictive Back Gesture

**What it looks like and how it behaves:**
When the user begins a back swipe from the screen edge, the current screen immediately starts shrinking and shifting to the side, revealing a preview of the destination screen behind it. The animation is *gesture-driven* (not time-driven) -- the shrink amount is proportional to how far the finger has dragged. If the user releases before the commit threshold (~50% of screen width), the current screen snaps back. If they cross the threshold or swipe with sufficient velocity, the transition completes. The current screen also gains rounded corners as it shrinks, making it look like a card being peeled away.

**Where it appears in Android:**
System-wide on Android 14+. Every app that opts in shows this when swiping back. Chrome is experimenting with it for web page back navigation. Material components like `SearchBar` and `ModalBottomSheet` have built-in predictive back animations.

**Why it works well:**
It eliminates the "back button roulette" problem where users are unsure where back will take them. The preview provides certainty before committing. The interruptible, gesture-proportional animation feels physical and controllable. It reduces accidental navigation because users can cancel mid-gesture.

**How it could be implemented on web:**
Use pointer/touch event listeners on the left/right edge zones. On `pointerdown` near the edge, begin tracking horizontal drag. Apply `transform: scale()` and `border-radius` to the current view proportional to drag distance, while fading in the previous view underneath. Use `requestAnimationFrame` for smooth updates. On release, calculate velocity and position to decide commit vs. cancel, then animate to completion with a spring curve. The Navigation API or History API would handle the actual navigation on commit.

**Web equivalent and why it falls short:**
Web has no equivalent whatsoever. Browser back navigation is a binary action with no preview. SPA routers transition between routes with at best a fade or slide, but there is no gesture-driven, proportional, cancellable back animation. iOS Safari has a similar edge-swipe preview, but it is a browser chrome feature, not controllable by web developers.

---

## 6. Collapsing/Expanding Top App Bar

**What it looks like and how it behaves:**
M3 defines four top app bar types: Small (fixed), Medium (collapsible, title moves from second row to inline), Large (collapsible, large title collapses to small), and Center-Aligned. The Medium and Large bars respond to scroll with three behaviors:
- **enterAlwaysScrollBehavior**: collapses on scroll down, re-expands immediately on any scroll up
- **exitUntilCollapsedScrollBehavior**: collapses on scroll down, only re-expands when user reaches the top of the content
- **pinnedScrollBehavior**: stays fixed, changes only the elevation/tonal surface on scroll

The title text itself animates its font size and position during collapse/expand. The app bar's background color shifts to a higher tonal surface when content scrolls behind it.

**Where it appears in Android:**
Google Contacts uses a Large collapsing top bar. Google Messages uses Medium. Most Google apps use the tonal color shift on scroll to indicate that content is scrolled behind the bar.

**Why it works well:**
It maximizes content space when scrolling down (the bar gets out of the way) while keeping navigation accessible on scroll up. The title size change communicates context -- large title means "you're at the top," small title means "you're scrolling through content." The tonal color shift on scroll is a subtle but important cue that content exists above the viewport.

**How it could be implemented on web:**
Use `IntersectionObserver` or `scroll` event listener to track scroll position. CSS `position: sticky` for the bar itself. Animate `height`, `font-size`, and `background-color` (tonal surface change) based on scroll offset, clamped between collapsed and expanded sizes. For the `enterAlways` behavior, track scroll direction (delta between current and previous scroll position) and toggle a class that triggers the expand/collapse transition.

**Web equivalent and why it falls short:**
Web has sticky headers, but they are static -- they do not collapse, expand, or respond to scroll direction. shadcn has no app bar component at all. Most web headers are either fixed (always taking up space) or not (scroll away and never return). The scroll-direction-aware expand-on-up, collapse-on-down behavior is almost never implemented, and animated title size transitions are effectively nonexistent.

---

## 7. Navigation Rail

**What it looks like and how it behaves:**
A vertical navigation bar pinned to the left side of the screen, used on medium-width screens (tablets, small desktops). Contains 3-7 icon+label destinations arranged vertically, with an optional FAB at the top. The active destination has a pill-shaped indicator behind the icon. It is the bridge between bottom navigation (phone) and a full navigation drawer (large desktop): on phone you see a bottom bar, on tablet the rail appears, on desktop it can expand into a full drawer with text labels.

**Where it appears in Android:**
Gmail on tablets, Google Drive on tablets, YouTube on tablets. Android's adaptive navigation system automatically switches between bottom bar, rail, and drawer based on window size class.

**Why it works well:**
It uses the otherwise wasted vertical space on wider screens. Thumb reachability is better than top-positioned navigation on tablets. The consistent icon set across bottom bar / rail / drawer means users always recognize the navigation regardless of device.

**How it could be implemented on web:**
A narrow `<nav>` column (72-80px wide) with `flex-direction: column`, icons from an icon library, and a pill-shaped active indicator using CSS (`background` with `border-radius` on the active item). Media queries switch between bottom bar (`@media (max-width: 599px)`), rail (`@media (min-width: 600px) and (max-width: 1239px)`), and full sidebar (`@media (min-width: 1240px)`). The indicator can animate position between items using CSS transitions on `transform: translateY()`.

**Web equivalent and why it falls short:**
Web has full-width sidebars and bottom tab bars, but the narrow rail pattern (icons only, vertical, with the specific M3 indicator shape) is rare. shadcn has a Sidebar component but it is always a full drawer, not a compact rail. The adaptive switching between bottom-bar/rail/drawer based on viewport width is virtually nonexistent in web component libraries -- developers typically just hide the sidebar on mobile and show a hamburger menu.

---

## 8. Chip Groups (Filter, Input, Suggestion, Assist)

**What it looks like and how it behaves:**
M3 defines four chip types with distinct semantics:
- **Filter chips**: toggle on/off to filter content, can have a checkmark when selected, often used in horizontally scrollable chip rows
- **Input chips**: represent user-entered information (like email recipients in a To: field), can be removed with an X, support avatars
- **Suggestion chips**: dynamically generated, contextual suggestions (smart reply in messaging), disappear after selection
- **Assist chips**: trigger a smart action (like adding to calendar from a detected date)

Chip groups handle wrapping, horizontal scroll overflow, and animated addition/removal. Filter chip groups maintain multi-select state with animated checkmark transitions.

**Where it appears in Android:**
Google Photos uses filter chips for photo categories ("People," "Places," "Things"). Gmail uses input chips for recipients. Google Messages uses suggestion chips for smart replies. Google Maps uses filter chips for "Restaurants," "Gas stations," etc. YouTube uses horizontally scrolling filter chips at the top of the feed.

**Why it works well:**
Chips are compact, touch-friendly, and communicate state clearly (selected/unselected). They're far more space-efficient than checkboxes or dropdown multi-selects. The horizontal scroll pattern for filter chips lets you show many options without taking vertical space. Input chips provide a richer representation than raw text in input fields.

**How it could be implemented on web:**
Individual chips are straightforward (pill-shaped buttons with icon/text). The harder parts: (1) horizontally scrollable chip rows with fade-out edges and no visible scrollbar (`overflow-x: auto` + `scrollbar-width: none` + gradient mask on edges), (2) input chips inside a text input (requires a custom component wrapping chips + an input in a flex container), (3) animated checkmark toggle on filter chips (SVG path animation or scale transition on a check icon).

**Web equivalent and why it falls short:**
Web UI libraries have "Badge" or "Tag" components that look superficially similar but lack the behavioral distinctions. shadcn has a Badge component that is purely visual (no interactive toggle state). There are no input chips (inline tokens in a text field), no suggestion chips that appear contextually and disappear after use, and no horizontally scrolling filter groups. Web developers typically resort to dropdown multi-selects or checkbox groups, which are bulkier and less direct.

---

## 9. Ripple Effect on All Interactive Surfaces

**What it looks like and how it behaves:**
Every tappable surface in M3 shows a radial ink ripple emanating from the touch point. The ripple is a semi-transparent circle that expands outward and fades. It provides immediate visual feedback that the touch was registered. The ripple color is derived from the content color (e.g., a primary-colored button gets a lighter primary ripple). The ripple also has a "state layer" -- a semi-transparent overlay that shows hover, focus, and press states at different opacities (hover=8%, focus=12%, press=12% of the content color).

**Where it appears in Android:**
Every interactive element in every M3 app. Buttons, list items, cards, chips, navigation items, menu items -- everything gets a ripple.

**Why it works well:**
It confirms interaction instantly (before the action completes), it shows exactly where the touch occurred (spatial feedback), and the state layer system provides consistent visual language for hover/focus/press across all components.

**How it could be implemented on web:**
Three approaches: (1) CSS-only using `::after` pseudo-element with `radial-gradient` and `background-size` transition (no JS needed, but can't position at click point), (2) JS-positioned using `pointerdown` event coordinates to create an absolutely positioned span that scales and fades (most accurate), (3) CSS `@starting-style` with `radial-gradient` positioned via `--x`/`--y` custom properties set from JS. The state layer is simpler: a `::before` pseudo-element with `background-color: currentColor` and `opacity` transitions on hover/focus/active.

**Web equivalent and why it falls short:**
Web has `:hover` and `:active` states, typically implemented as background-color changes or opacity shifts. There is no positional feedback -- the entire button changes uniformly regardless of where the click occurred. shadcn buttons darken slightly on hover/press but show no radial expansion from the interaction point. The state layer system (consistent opacity-based overlays using content color) is not implemented in any major web library.

---

## 10. Staggered List Entrance Animations

**What it looks like and how it behaves:**
When a list of items appears (page load, tab switch, filter result), items animate in one by one with a slight delay between each (typically 30-50ms stagger). Each item slides up and fades in. The effect cascades down the list, giving a "waterfall" appearance. In M3 Expressive, these use spring physics rather than duration-based easing, making each item settle with a slight overshoot.

**Where it appears in Android:**
Google Contacts list, Google Tasks list, many RecyclerView implementations. The stagger is particularly noticeable when switching tabs or loading search results.

**Why it works well:**
It directs the eye through the content in reading order. It feels more responsive than loading all items at once (even though the total animation is longer, the perceived performance is better because you see something immediately). It communicates that the items are individual entities, not a monolithic block.

**How it could be implemented on web:**
CSS: use `animation-delay` incremented per item via CSS custom property (`--i`), e.g., `animation-delay: calc(var(--i) * 50ms)`. Set `--i` via `style` attribute or `:nth-child()`. The animation itself uses `@keyframes` for opacity (0 to 1) and transform (translateY(20px) to 0). For spring physics, use the CSS `linear()` timing function to approximate a spring curve, or use the Web Animations API from JS with a spring-easing polyfill.

**Web equivalent and why it falls short:**
Most web UIs show lists instantly with no entrance animation, or at best fade in the entire list as one block. shadcn has no animation system for list entrances. Implementing staggered animations requires manual work with CSS variables or a library like Framer Motion / GSAP. The spring physics aspect (overshoot, natural settling) is especially rare -- web animations almost universally use cubic-bezier easing.

---

## 11. Canonical Layouts (List-Detail, Supporting Pane, Feed)

**What it looks like and how it behaves:**
M3 defines three canonical responsive layouts:
- **List-Detail**: A list pane (fixed width, ~30-40%) and a detail pane side by side on large screens. On small screens, they stack and navigate between them. On medium screens, the list may compress.
- **Supporting Pane**: A primary content area (~60-67%) with a secondary supporting panel (~33-40%) that can appear on the side or bottom. The supporting pane provides supplementary context for the primary content.
- **Feed**: A single scrolling column that expands to multi-column grid on wider screens. Cards reflow to fill available columns.

All three layouts adapt automatically based on window size classes (compact <600dp, medium 600-839dp, expanded 840dp+).

**Where it appears in Android:**
Gmail uses list-detail on tablets. Google Drive uses supporting pane (file list + file preview). Google News and Discover use feed layout. Google's adaptive scaffold in Jetpack Compose handles all three patterns with automatic breakpoint transitions.

**Why it works well:**
These are research-backed patterns covering the vast majority of app layouts. The automatic adaptation means one design works from phone to desktop. The list-detail pattern in particular solves the "master-detail" problem elegantly: on phone, selecting a list item navigates to the detail; on tablet, it updates the adjacent pane -- same content, different layout, no separate codepaths.

**How it could be implemented on web:**
CSS Grid or Flexbox with media queries at 600px and 840px breakpoints. The list-detail pattern needs JS to handle the phone behavior (show list or detail, not both) vs. the tablet behavior (show both). CSS Container Queries are ideal here -- the layout adapts based on available space rather than viewport width. For the feed layout, CSS `columns` or `grid-template-columns: repeat(auto-fill, minmax(300px, 1fr))` handles the multi-column reflow.

**Web equivalent and why it falls short:**
Web responsive design is ad-hoc. Every project invents its own breakpoints and layout patterns. There is no standardized "list-detail scaffold" in any web library. shadcn has Sidebar and ResizablePanel but these are building blocks, not opinionated canonical layouts. The critical missing piece is the *behavioral adaptation* -- web libraries don't automatically switch between "stacked navigation" on small screens and "side-by-side panels" on large screens. That logic is always custom.

---

## 12. Edge-to-Edge with Inset Handling

**What it looks like and how it behaves:**
On Android 15+, all apps draw edge-to-edge by default: content extends behind the status bar and navigation bar, with the system bars being transparent overlays. The app must then apply *insets* -- padding to ensure interactive content stays clear of the system bars, camera notches, and display cutouts. M3 components handle this automatically: TopAppBar applies top insets, BottomAppBar applies bottom insets, NavigationBar applies bottom insets, etc.

**Where it appears in Android:**
Mandatory on all Android 15+ apps. The status bar shows the app's background color/image through it, and the gesture navigation bar is a transparent overlay.

**Why it works well:**
It maximizes screen real estate and creates an immersive feel. The automatic inset handling by M3 components means developers get the benefit without manual calculations.

**How it could be implemented on web:**
CSS environment variables: `env(safe-area-inset-top)`, `env(safe-area-inset-bottom)`, etc., combined with `viewport-fit=cover` in the viewport meta tag. Apply these as padding to fixed/sticky elements. PWAs (especially on iOS with the notch) need this for proper display.

**Web equivalent and why it falls short:**
Web has `env(safe-area-inset-*)` but it is almost never used in component libraries. shadcn components have no safe-area awareness. Most web apps simply avoid the problem by not going edge-to-edge -- they accept the browser chrome and default safe areas. PWAs that do go edge-to-edge must manually add safe-area padding to every fixed element, with no component-level automation.

---

## 13. Spring-Based Motion System (M3 Expressive)

**What it looks like and how it behaves:**
M3 Expressive (May 2025) replaced duration-and-curve based animations with spring physics. Animations are defined by stiffness, damping ratio, and initial velocity rather than millisecond durations and bezier curves. Springs are inherently interruptible -- if a new interaction occurs mid-animation, the spring naturally redirects without jarring stops or restarts. Buttons can stretch and bounce on press, FABs squish on tap, and transitions have natural overshoot and settling.

**Where it appears in Android:**
Rolling out across Google apps on Android 16. The dialer, clock, calculator, and settings have been updated. The FAB press animation shows a visible squish/bounce. Page transitions have subtle overshoot.

**Why it works well:**
Springs feel physically real because they model actual physics. They handle interruption gracefully (a core problem with CSS transitions -- if you interrupt a 300ms transition, it jumps). The overshoot and settling make interactions feel responsive and alive without being distracting. Google's research (46 studies, 18,000+ participants) found that expressive motion increased user engagement.

**How it could be implemented on web:**
JS libraries: Framer Motion (React), Motion One, react-spring, or Svelte's built-in `spring()` store. For CSS-only approximation, the `linear()` timing function can simulate spring curves by plotting the spring equation into a multi-point easing. True spring physics require JS because springs have no fixed duration -- they run until the displacement drops below a threshold.

**Web equivalent and why it falls short:**
Web animations use `transition: all 200ms ease-in-out` or CSS `@keyframes` with `cubic-bezier()`. These are not interruptible (interrupting a CSS transition causes a jump to the new target), have no overshoot (without manual bezier tuning), and feel mechanical rather than physical. Svelte has `spring()` built in, which is an advantage, but it is used rarely in practice and no component library (including shadcn-svelte) uses it for component state transitions.

---

## 14. Swipe-to-Dismiss on Surfaces

**What it looks like and how it behaves:**
Swiping horizontally on list items, notifications, or cards dismisses them. The item follows the finger with physics-based tracking, reveals a background action layer (often a color + icon indicating delete/archive), and at ~50% swipe distance or sufficient velocity, the item animates off-screen and the list collapses to fill the gap. If the swipe doesn't reach the threshold and has low velocity, the item springs back to its original position.

**Where it appears in Android:**
Android notification shade (swipe to dismiss notifications), Gmail (swipe to archive/delete), Google Tasks (swipe to complete), Google Keep (swipe to archive notes).

**Why it works well:**
It is the most efficient way to perform a destructive/archival action on a list item -- one gesture vs. long-press-then-menu-then-confirm. The background layer gives a preview of the action before committing. The velocity-based threshold means both deliberate slow swipes and quick flick gestures work intuitively.

**How it could be implemented on web:**
Pointer event listeners for drag tracking. `transform: translateX()` following the pointer position. Background layer with `position: absolute` behind the item, revealed as the item slides. On release, calculate velocity (delta position / delta time over last ~3 frames) and compare against threshold. Animate completion (off-screen + height collapse) or cancellation (spring back) using the Web Animations API or JS spring. Touch-action: pan-y on the list to prevent vertical scrolling conflicts.

**Web equivalent and why it falls short:**
Web has no standard swipe-to-dismiss. shadcn has no such component. Most web apps use icon buttons, checkboxes, or context menus for item actions. Some web apps (Todoist, for example) implement swipe on mobile, but it is always a custom implementation, never provided by the UI library.

---

## 15. M3 Expressive: New Components with No Web Equivalent

Several components introduced in M3 Expressive (2025) have zero web equivalent:

**FAB Menu**: Replaces the "speed dial" pattern. A FAB expands into a compact menu of 2-5 related actions. No web library provides this.

**Split Button**: A button divided into a primary action area and a secondary dropdown trigger. The dropdown trigger visually morphs (rotates) when activated. Web has button groups, but not the unified split-button-with-morphing-indicator.

**Button Group**: A set of buttons that behave as a segmented control with spring-animated selection indicator that slides between options. Web has segmented controls / toggle groups, but without the physics-based sliding indicator.

**Floating Toolbar**: A toolbar that floats above content (not docked to top or bottom), used for contextual actions. Appears near selected content or as a secondary action bar. Web has no standardized floating toolbar component.

**Loading Indicator**: A new pull-to-refresh indicator and indeterminate progress pattern with spring physics. Web has spinner/skeleton patterns but not the specific M3 pull-to-refresh physics.

---

## Summary of Gaps

The largest gaps between Android/M3 and web UI libraries fall into three categories:

1. **Physics-based interaction** (springs, gesture-driven proportional animations, velocity thresholds, interruptible transitions) -- web is almost entirely duration-based
2. **Tonal color system** (dynamic color, surface container hierarchy, content-derived theming) -- web is almost entirely static token-based
3. **Gesture-driven surfaces** (draggable bottom sheets with snap points, swipe-to-dismiss, predictive back) -- web has virtually no gesture vocabulary beyond click/hover

---

## Sources

- [Material Design 3 - Get Started](https://m3.material.io/get-started)
- [Material Design 3 - Tonal Surface Colors](https://m3.material.io/blog/tone-based-surface-color-m3/)
- [Material Design 3 - Elevation](https://m3.material.io/styles/elevation/applying-elevation)
- [Material Design 3 - Dynamic Color](https://m3.material.io/styles/color/dynamic/choosing-a-source)
- [Material Color Utilities (GitHub)](https://github.com/material-foundation/material-color-utilities)
- [Material Color Utilities TypeScript](https://github.com/material-foundation/material-color-utilities/tree/main/typescript)
- [Material Design 3 - Bottom Sheets Guidelines](https://m3.material.io/components/bottom-sheets/guidelines)
- [Material Design 3 - Top App Bar Guidelines](https://m3.material.io/components/app-bars/guidelines)
- [Material Design 3 - Chips Guidelines](https://m3.material.io/components/chips/guidelines)
- [Material Design 3 - Navigation Rail Guidelines](https://m3.material.io/components/navigation-rail/guidelines)
- [Material Design 3 - FAB Guidelines](https://m3.material.io/components/floating-action-button/guidelines)
- [Material Design 3 - Extended FAB Guidelines](https://m3.material.io/components/extended-fab/guidelines)
- [Material Design 3 - Canonical Layouts](https://m3.material.io/foundations/layout/canonical-layouts/overview)
- [Material Design 3 - Gestures](https://m3.material.io/foundations/interaction/gestures)
- [Material Design 3 - Motion Transitions](https://m3.material.io/styles/motion/transitions/applying-transitions)
- [M3 Expressive Easing & Animations](https://expressivemotion.pages.dev/)
- [Material 3 Expressive: What's New (Supercharge Design)](https://supercharge.design/blog/material-3-expressive)
- [Material 3 Expressive Deep Dive (Android Authority)](https://www.androidauthority.com/google-material-3-expressive-features-changes-availability-supported-devices-3556392/)
- [M3 Expressive FAB Menu (Renaud Mathieu)](https://medium.com/@renaud.mathieu/discovering-material-3-expressive-fab-menu-ecfae766a946)
- [Floating Toolbars in M3 Expressive (9to5Google)](https://9to5google.com/2025/05/18/material-3-expressive-toolbars/)
- [M3 Expressive Redesigns Rolling Out (9to5Google)](https://9to5google.com/2025/11/17/google-material-3-expressive-redesign/)
- [Predictive Back Design (Android Developers)](https://developer.android.com/design/ui/mobile/guides/patterns/predictive-back)
- [Edge-to-Edge Design (Android Developers)](https://developer.android.com/design/ui/mobile/guides/layout-and-content/edge-to-edge)
- [Material 3 Insets (Android Developers)](https://developer.android.com/develop/ui/compose/system/material-insets)
- [View Transitions API 2025 Update (Chrome Developers)](https://developer.chrome.com/blog/view-transitions-in-2025)
- [View Transitions API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API)
- [Spring Physics Animations on Web (Josh W. Comeau)](https://www.joshwcomeau.com/animation/a-friendly-introduction-to-spring-physics/)
- [Designing Spring Animations for Web (Felix Runquist)](https://felixrunquist.com/posts/designing-spring-animations-for-the-web)
- [Staggered CSS Animations (CSS-Tricks)](https://css-tricks.com/different-approaches-for-creating-a-staggered-animation/)
- [Generating M3 Dynamic Color with JavaScript (dt.in.th)](https://dt.in.th/M3DynamicColorJS)
