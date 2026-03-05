# Desktop UI Patterns Uncommon or Missing from Web UI Libraries

## WINDOWS 11 / FLUENT DESIGN

---

### 1. Mica and Acrylic Material Effects

**What it looks like and how it behaves:**

**Mica** is an opaque, dynamic material that subtly tints a window's background with the user's desktop wallpaper color. It samples the wallpaper only once (not in real time), making it performant. It changes between active (tinted) and inactive (neutral fallback) states. **Mica Alt** is a variant with stronger tinting, used for tabbed title bars. The layering system uses Mica as a base, then overlays content layers with low-opacity solid fills (e.g., `LayerFillColorDefaultBrush`) to create depth.

**Acrylic** is a translucent brush composed of four layers stacked together: (1) background content with Gaussian blur, (2) an exclusion blend mode layer for contrast/legibility, (3) a color/tint overlay for personalization, (4) a noise texture for visual grain. There are two blend types: **background acrylic** (sees through to the desktop/other windows) for transient surfaces like context menus and flyouts, and **in-app acrylic** (blurs within the app) for side panels and overlapping surfaces.

Both materials gracefully degrade: they fall back to solid colors when Battery Saver is active, transparency is disabled in settings, the window is inactive (Acrylic), or the hardware is low-end.

**Where it appears:**
- Mica: Main window backgrounds in Settings, File Explorer, all first-party Windows 11 apps. Title bar areas.
- Acrylic: Context menus, flyout menus, AutoSuggestBox dropdowns, ComboBox popups, sidebar navigation panes in compact mode.

**Why it works well:**
- Creates a sense of physical depth and spatial hierarchy without hard borders
- Personalizes the UI to each user's desktop wallpaper, making the experience feel bespoke
- The active/inactive Mica transition immediately communicates window focus
- Acrylic on transient surfaces maintains visual connection to underlying content, reinforcing that the overlay is temporary

**How it could be implemented on web:**
CSS `backdrop-filter: blur(20px) saturate(160%) contrast(45%) brightness(140%)` gets partway there for Acrylic. A more complete implementation layers: (1) `backdrop-filter: blur()` on a semi-transparent `rgba()` background, (2) `background-blend-mode: exclusion` with a tint color, (3) a noise texture PNG or inline SVG overlaid with low opacity. The [acrylic-mica-css](https://github.com/yell0wsuit/acrylic-mica-css) library and [AkiraVoid's gist](https://gist.github.com/AkiraVoid/b46609d53640f7ac4a05cfd2f82538d8) provide CSS-only implementations. True Mica (sampling the user's wallpaper) is impossible on the web since you cannot access the desktop wallpaper; you can only simulate it with a static background image or gradient and CSS `backdrop-filter`.

**Web equivalent and why it falls short:**
Web apps typically use flat solid backgrounds, or occasionally `backdrop-filter: blur()` for modal overlays. This falls short because: (1) there is no wallpaper sampling, so no personalization, (2) the exclusion blend layer and noise texture are almost always omitted, reducing legibility and richness, (3) there is no standard active/inactive window state on the web, (4) graceful degradation to solid colors on low-end hardware is not handled, (5) web blur is expensive and lacks the OS-level compositor optimizations.

---

### 2. InfoBar (Persistent Inline Notifications)

**What it looks like and how it behaves:**
A full-width banner that sits inline with page content (not floating/overlaying). It has: a severity-colored left accent and background (Informational/blue, Success/green, Warning/yellow, Error/red), an icon, a title, a message body, an optional action button (can be a Button or HyperlinkButton, left- or right-aligned), and an optional close button. When content overflows a single line, it wraps vertically: title on one line, message on the next, action button below. It pushes surrounding content down (participates in layout flow). It can be made non-closable for critical status (e.g., "No Internet"). The `Closing` event can be cancelled programmatically (e.g., "apply updates before closing"). Custom content can be embedded, including a ProgressBar.

**Where it appears:**
- App-wide status in Settings (e.g., "Windows Update available")
- "No Internet" banners
- "Subscription expiring" notices
- "Backup complete" confirmations

**Why it works well:**
- Unlike toasts, it does not vanish. Users cannot miss critical status information.
- Unlike dialogs, it does not interrupt workflow. Users can continue their tasks.
- The severity colors create instant visual categorization without reading the text.
- Being inline means it does not obscure content and its position is predictable.
- The action button gives users an immediate resolution path without navigating elsewhere.

**How it could be implemented on web:**
A `<div>` with `role="status"` or `role="alert"`, flex layout for icon/text/action/close, severity-based CSS classes controlling background and icon color. Use CSS transitions for enter/exit. The non-closable variant simply omits the close button. The cancellable close behavior would require a custom event system with `preventDefault()`.

**Web equivalent and why it falls short:**
The closest web pattern is the "alert" or "banner" component (shadcn/ui has `Alert`). The shortcomings: (1) most web alerts lack a built-in action button slot -- they are text-only, (2) there is no standard non-closable behavior with programmatic close cancellation, (3) web alerts rarely have the wrapping/reflow behavior where title, message, and action button stack vertically on narrow widths, (4) there is no built-in severity system that also sets accessibility attributes (screen reader announcements) automatically, (5) web toast notifications (sonner, react-hot-toast) are ephemeral overlays, the exact opposite of InfoBar's purpose.

---

### 3. TeachingTip (Contextual Popover Education)

**What it looks like and how it behaves:**
A semi-persistent, content-rich flyout with two variants: **targeted** (has a tail/arrow pointing at a specific UI element) and **non-targeted** (appears at window edges, no arrow). It supports: a title + subtitle, an icon, arbitrary custom content (including checkboxes, hyperlinks), a hero content area (edge-to-edge image at top or bottom), an action button + close button at the bottom, and light-dismiss mode (dismisses on outside interaction, removes close button). It has 13 placement modes for targeted tips. It can escape the XAML root bounds (appear outside the window). The `Closing` event supports cancellation and deferral.

**Where it appears:**
- "Saving automatically" tip pointing at the Save button in new-user onboarding
- Feature discovery tips after updates
- Privacy policy acknowledgment prompts
- One-time educational overlays for complex features

**Why it works well:**
- The tail/arrow creates a clear visual connection to the relevant UI element, unlike floating tooltips that can feel disconnected
- Hero content area allows for illustration-based education (showing, not just telling)
- The action + close button pair lets users take action ("Disable") or acknowledge ("Got it!")
- Light-dismiss mode is specifically designed for scrollable areas where a persistent tip would be obstructive
- The "Don't show tips at startup" checkbox pattern teaches users AND gives them control in the same interaction

**How it could be implemented on web:**
Floating UI (Popper successor) handles positioning and arrow placement. The hero content area would be a full-bleed image container with `overflow: hidden` and border-radius on the popover. The light-dismiss behavior uses a click-outside listener. The 13 placement modes map to Floating UI's placement + alignment options. Escaping container bounds requires `position: fixed` or the Popover API.

**Web equivalent and why it falls short:**
Web tooltips and popovers (shadcn Popover, Radix Tooltip) fall short because: (1) they lack the hero content area -- there is no standard pattern for embedding full-bleed images in tooltips, (2) they are either hover-triggered (tooltip) or click-triggered (popover), not programmatically shown for onboarding, (3) they lack built-in action/close button pairs at the bottom, (4) light-dismiss with automatic close button removal is not standard behavior, (5) there is no concept of a "teaching" variant that remembers whether a user has seen it before (TeachingTip implies session state tracking), (6) web "tour" libraries (Shepherd.js, Intro.js) attempt this but are standalone tools, not integrated UI primitives.

---

### 4. NavigationView with Hamburger Collapse

**What it looks like and how it behaves:**
A sidebar navigation with three responsive display modes that auto-switch at configurable breakpoints: **Expanded** (full sidebar with icons + labels, default at 1008px+), **Compact** (icons only, 48px wide, 641-1007px), and **Minimal** (only a hamburger button, 640px or less). In Compact/Minimal modes, clicking the hamburger opens the pane as a flyout overlay with Acrylic material, preserving content behind it. The NavigationView supports both Left and Top orientations. Top mode puts items in a horizontal bar that can also collapse. Back-button integration is built in. The pane supports both primary items at top and footer items (settings, account) at the bottom.

**Where it appears:**
- Settings app (left nav)
- Mail app
- File Explorer's sidebar
- Nearly every first-party Windows 11 application

**Why it works well:**
- The three-tier collapse is smoother than the web's binary "sidebar or hamburger" approach
- The Compact (icons-only) mode retains spatial memory -- users know where items are even without labels
- The Acrylic overlay in Compact/Minimal mode maintains context of the page behind
- Built-in back button and keyboard navigation are automatic
- Footer items (settings/account) are always anchored at the bottom regardless of scrolling

**How it could be implemented on web:**
CSS container queries or `matchMedia` breakpoints at two thresholds. Compact mode uses `width: 48px` with `overflow: hidden` and icon-only rendering. Minimal mode hides the sidebar entirely and shows a hamburger. The overlay in Compact/Minimal uses `position: fixed` with `backdrop-filter: blur()`. The footer items use `margin-top: auto` in a flex column.

**Web equivalent and why it falls short:**
Web sidebars (shadcn Sidebar, Radix NavigationMenu) typically have only two states: visible or hidden (behind a hamburger). The Compact (icons-only) intermediate state is rare and when implemented is usually a manual toggle, not an automatic responsive behavior. Specific shortcomings: (1) no standard three-tier responsive collapse, (2) no built-in Acrylic overlay for the flyout state, (3) no standardized footer-item anchoring behavior, (4) web sidebars rarely auto-detect optimal mode based on window width.

---

### 5. CommandBar (Overflow Toolbar)

**What it looks like and how it behaves:**
A toolbar with two collections: **PrimaryCommands** (always-visible icon buttons in a horizontal row) and **SecondaryCommands** (accessible only through the "..." overflow/see-more button). When the window narrows, primary commands dynamically move into the overflow menu (controlled by `IsDynamicOverflowEnabled`). Icons in the primary area are 20x20px; in overflow they are 16x16px. Pressing the "..." button reveals text labels for all primary commands AND shows the secondary commands below a separator. The overflow opens upward by default but will flip downward if there is not enough vertical space.

**Where it appears:**
- Photos app toolbar (rotate, crop, edit, share, with more in overflow)
- Mail compose window (formatting toolbar)
- File Explorer ribbon/command area
- Any app with contextual actions on content

**Why it works well:**
- Eliminates the "which actions do we cut?" design decision -- ALL actions are always accessible
- The dynamic overflow is responsive without manual configuration
- The "..." button doubles as a reveal mechanism for labels, helping discoverability
- Priority-based overflow (most important stays visible longest) respects usage patterns
- Clean visual: no wrapping toolbars, no second rows

**How it could be implemented on web:**
Use a `ResizeObserver` on the toolbar container. Measure each button's width. When total width exceeds container, move buttons from right-to-left into a dropdown menu. The [react-overflow](https://github.com/microsoft/fluentui/tree/master/packages/react-components/react-overflow) package from Fluent UI React implements this exact pattern. CSS-only approaches are not possible because measuring which items fit requires JS.

**Web equivalent and why it falls short:**
There is no standard web toolbar overflow pattern. Web UIs typically: (1) use a fixed set of visible actions and put the rest in a generic "more" menu that does not change based on width, (2) wrap toolbars to multiple rows (ugly, unpredictable), (3) use horizontal scrolling (hides actions without any indication), or (4) just hide actions entirely on mobile. The dynamic, responsive overflow where items animate between the bar and the menu based on available space is essentially non-existent in web component libraries. shadcn/ui has no toolbar or commandbar component at all.

---

### 6. ContentDialog vs TaskDialog Distinction

**What it looks like and how it behaves:**

**ContentDialog** is a modal dialog with up to 3 buttons (Primary, Secondary, Close). It can contain arbitrary XAML content, making it suitable for forms, complex inputs, or custom layouts. It has a title, a content area, and a command area with buttons. It is the standard dialog for modern WinUI apps.

**TaskDialog** (Win32-era, still used) is a structured, standardized dialog for common decision-making. It supports: a main instruction (large text), supplemental text, expandable/collapsible detail area, progress bar, radio buttons, command links (large clickable options with descriptions), verification checkbox ("Don't ask me again"), and a footer with informational links. Command links are large, full-width buttons with a title and a description line, designed for choosing between distinct actions.

**Where it appears:**
- ContentDialog: Settings confirmations, sign-in forms, rich input gathering
- TaskDialog: UAC prompts, file conflict resolution ("Replace or Skip"), "Save changes?" with explanation text, application error details with expandable stack traces

**Why it works well:**
- TaskDialog's command links solve the "which button do I press?" problem by providing title + description for each option, rather than three ambiguous buttons
- The expandable detail area lets power users see more without overwhelming casual users
- The verification checkbox ("Don't ask me again") is built into the dialog chrome, not a manual implementation
- The distinction forces developers to think about whether they need a form (ContentDialog) or a decision (TaskDialog)

**How it could be implemented on web:**
ContentDialog maps to a standard `<dialog>` or shadcn Dialog with a form inside. TaskDialog would need a custom dialog variant with: (1) large "command link" buttons (full-width, with title + description), (2) a collapsible details section using `<details>`/`<summary>`, (3) a built-in checkbox in the footer area, (4) a footer info/link area separate from the buttons.

**Web equivalent and why it falls short:**
Web dialogs (shadcn AlertDialog, Radix Dialog) are generic containers. They have no concept of: (1) command links as an alternative to buttons for complex decisions, (2) expandable detail areas for progressive disclosure within a dialog, (3) built-in verification checkboxes, (4) structured footers separate from buttons. Every web dialog is essentially ContentDialog -- there is no TaskDialog equivalent pattern in any major web component library.

---

### 7. ProgressRing vs ProgressBar Usage Patterns

**What it looks like and how it behaves:**

**ProgressBar**: A horizontal strip (determinate or indeterminate). Determinate shows percentage filled left-to-right. Indeterminate shows a looping animation of dots/blocks moving across. Explicitly communicates **non-blocking** operation -- the user can keep working.

**ProgressRing**: A circular ring (determinate or indeterminate). Indeterminate shows a spinning arc. Determinate fills the ring clockwise. Explicitly communicates **blocking** operation -- the user should wait.

The semantic distinction is key: bar = continue working, ring = please wait.

**Where it appears:**
- ProgressBar: File copy progress, download progress, background sync indicators, loading content in a list
- ProgressRing: Sign-in screens, initial app loading, any "please wait" overlay, loading button states

**Why it works well:**
- The shape itself communicates whether an operation blocks interaction, without needing to read text
- ProgressBar takes minimal vertical space and can be integrated into any layout edge
- ProgressRing naturally centers in a container, drawing focus to the waiting state
- Having both as distinct components forces developers to consider the user's expected behavior during the wait

**How it could be implemented on web:**
Both use CSS animations. A ring is an SVG circle with `stroke-dasharray` and `stroke-dashoffset` animated, or a CSS `conic-gradient` with animation. A bar is a `<div>` with `width` transition or CSS animation for the indeterminate state. The semantic distinction would need documentation/convention -- there is no CSS that enforces "this means blocking."

**Web equivalent and why it falls short:**
Most web UI libraries have a single "spinner" (usually a ring) and a single "progress bar." The problem: (1) there is no semantic convention distinguishing blocking from non-blocking progress, (2) spinners are used everywhere regardless of blocking state, leading to user confusion about whether they can interact, (3) many web apps use spinners even when a progress bar would be more appropriate (e.g., file uploads), (4) the indeterminate bar animation in Windows 11 (five dots cascading) is much more subtle and elegant than most web implementations.

---

### 8. TreeView with Drag-and-Drop

**What it looks like and how it behaves:**
A hierarchical tree where items can be expanded/collapsed, with built-in drag-and-drop for reordering. Setting `CanDrag="True"` and `AllowDrop="True"` enables the behavior. During a drag: the dragged item lifts with a shadow, insertion indicators show where it will land (between items, or nested under a parent), and hovering over a collapsed node auto-expands it after a delay. Events include `ItemDragStarting`, `ItemDropping`, and `ItemDropped` for validation and custom logic. Items can be dragged between TreeViews and other controls (ListView, DataGrid).

**Where it appears:**
- File Explorer's folder tree (drag files into folders)
- Visual Studio's Solution Explorer
- Registry Editor
- Any hierarchical settings or configuration UI

**Why it works well:**
- The auto-expand on hover during drag is critical for deep trees -- without it, users cannot drag to collapsed children
- Insertion indicators distinguish "drop as sibling" from "drop as child" unambiguously
- Cross-control drag support (tree to list, tree to tree) enables powerful workflows
- The lift/shadow on the dragged item provides clear feedback about what is being moved

**How it could be implemented on web:**
HTML5 Drag and Drop API is unreliable for trees (no good insertion indicators, no auto-expand). Libraries like `dnd-kit`, `react-arborist`, or `@atlaskit/tree` provide better tree DnD. Key requirements: (1) use pointer events, not native DnD, for the actual drag, (2) calculate drop zones by measuring each tree item's rect and checking vertical position for "above/below/inside" logic, (3) implement auto-expand timers on hover, (4) render a drag preview that matches the tree item.

**Web equivalent and why it falls short:**
Web trees with drag-and-drop are almost always custom implementations with significant effort. The shortcomings: (1) HTML5 DnD API lacks insertion indicator rendering, (2) no standard auto-expand behavior, (3) accessibility is extremely difficult (keyboard-based reordering in a tree is a hard problem), (4) cross-component drag (tree to list) is rarely supported out of the box, (5) no web component library includes tree DnD as a built-in feature -- it always requires additional libraries.

---

### 9. Reveal Focus / Reveal Highlight Effects

**What it looks like and how it behaves:**

**Reveal Highlight**: When the mouse moves near interactive elements, a subtle radial gradient appears on the borders/edges closest to the pointer. The light follows the cursor, illuminating edges of nearby elements, creating a "flashlight" effect that reveals hidden borders. Multiple adjacent elements light up simultaneously based on proximity.

**Reveal Focus**: When keyboard/gamepad focus moves to an element, a glowing animated border appears around it, more prominent than the standard focus ring. Designed primarily for 10-foot/gamepad experiences.

**Where it appears:**
- Reveal Highlight: Start menu tiles, Settings app list items, navigation items (Windows 10; reduced in Windows 11 but still present in some contexts)
- Reveal Focus: Xbox/gamepad interfaces, Windows apps in full-screen/tablet mode

**Why it works well:**
- Reveal Highlight makes flat, borderless UIs feel interactive without adding visual clutter -- borders appear only when needed
- The proximity effect reveals the structure of a grid/list by showing where one item ends and another begins, exactly when you need that information
- It creates a sense of physical depth/materiality -- as if light is shining on a surface
- Reveal Focus provides much higher visibility than standard focus rings for living-room viewing distances

**How it could be implemented on web:**
Track `mousemove` events and set CSS custom properties `--mouse-x` and `--mouse-y` on a container. Each element uses `background: radial-gradient(circle at var(--mouse-x) var(--mouse-y), rgba(255,255,255,0.1), transparent 80%)` on a pseudo-element sized slightly larger than the element (to simulate border glow). The [fluent-reveal-effect](https://github.com/d2phap/fluent-reveal-effect) JS library implements this. For a pure CSS approach, `@property` registered custom properties with `pointer` events can drive the gradient position. The [Frontend Masters blog](https://frontendmasters.com/blog/glowing-hover-effect/) documents this technique in detail.

**Web equivalent and why it falls short:**
Web hover effects are per-element (`:hover` changes one element at a time). The reveal effect is fundamentally different because: (1) it is proximity-based, affecting multiple elements simultaneously without hovering over them, (2) the effect is positional (border closest to cursor glows more), not uniform, (3) standard CSS `:hover` cannot affect sibling elements based on pointer proximity, (4) implementing it properly requires JS for mouse tracking across a container, which most web UIs skip, (5) the effect is subtle enough to be perceived as "polish" rather than "feature," so web developers rarely invest in it.

---

## GNOME / LIBADWAITA

---

### 10. AdwStatusPage (Rich Empty States)

**What it looks like and how it behaves:**
A full-page (or section-sized) layout with vertically centered content: a large icon (typically 128px, from the icon theme or a paintable), a title in large text, a description in smaller muted text, and an optional custom widget below (usually a button). It has a `.compact` style class for use in smaller containers like sidebars or popovers, which reduces the icon and text sizes. The entire composition is vertically and horizontally centered within its container.

**Where it appears:**
- GNOME Files: "Folder is Empty" with a folder icon
- GNOME Software: "No Updates Available" with a checkmark icon
- GNOME Settings: error states, "No Bluetooth Adapter Found"
- Any app's initial empty state, error state, or completion state

**Why it works well:**
- The large icon creates immediate visual recognition of the state without reading
- Centering the content in the available space draws attention and feels intentional, not broken
- The action widget provides a clear path forward ("Create a Document," "Retry")
- The `.compact` variant means the same component works in both full-page and sidebar contexts
- Having a standardized empty-state component means all GNOME apps handle empty states consistently, reducing user confusion

**How it could be implemented on web:**
A flex container with `flex-direction: column; align-items: center; justify-content: center; text-align: center`. The icon is a Lucide icon at 64-128px. Title uses heading styles, description uses muted text. The action is a standard button. A compact variant reduces sizes via a CSS class. `min-height: 300px` or `height: 100%` ensures centering works.

**Web equivalent and why it falls short:**
There is no standardized empty-state component in shadcn/ui, Radix, or most web libraries. Developers build them ad-hoc each time, leading to: (1) inconsistent sizing and spacing across an app, (2) forgotten empty states (the component just shows nothing), (3) no compact variant for reuse in sidebars vs full pages, (4) no standard icon sizing convention, (5) action buttons are often omitted because there is no slot reminding developers to add one. Some design systems (Ant Design has `Empty`, Chakra has placeholder patterns) address this, but it is not universal.

---

### 11. AdwActionRow / AdwExpanderRow (Settings-Style List Rows)

**What it looks like and how it behaves:**

**AdwActionRow**: A full-width list row with: a title (primary text), a subtitle (secondary text below), an optional prefix widget (icon or avatar on the left), and suffix widgets on the right (switch, button, dropdown, etc.). It can use the `.property` style class to visually emphasize the subtitle over the title, useful for displaying read-only property values. Title and subtitle line counts can be capped.

**AdwExpanderRow**: Same as ActionRow, but with a built-in expand/collapse chevron. Expanding reveals nested child rows below it, indented. The expansion is animated. The row can show a summary of the expanded content in its subtitle when collapsed.

Both are used inside **boxed lists** (`GtkListBox` with `.boxed-list` style class), which renders them as rounded-corner card-like groups with dividers between rows.

**Where it appears:**
- GNOME Settings: every single settings page (Wi-Fi networks, Bluetooth devices, Sound output, Notifications per-app)
- GNOME Files Preferences
- Any GNOME app's preferences dialog
- ExpanderRow: VPN configuration details, advanced settings sections, Bluetooth device details

**Why it works well:**
- The title + subtitle + suffix layout is extremely information-dense yet scannable
- Suffix widgets allow interaction directly in the row (toggle a switch) without navigating to a sub-page
- ExpanderRow lets advanced options live inline without cluttering the primary view
- Boxed list grouping with rounded corners creates clear visual sections without heavy borders
- The standardized layout means users can scan settings pages from ANY GNOME app with the same mental model
- The `.property` variant solves a common problem: showing a label and its current value, like "Theme: Dark"

**How it could be implemented on web:**
A flex row with: left icon/avatar area, center flex-grow area (title above subtitle), right suffix area. Wrap in a `<ul>` or `<div role="list">` with rounded corners, `divide-y`, and a card-like background. ExpanderRow adds a chevron suffix that rotates on expand, with the child content in a collapsible container using CSS `grid-template-rows: 0fr -> 1fr` for smooth animation.

**Web equivalent and why it falls short:**
The closest web pattern is a "settings list" or "menu list," but no major web component library provides this as a first-class component. shadcn/ui has no ActionRow equivalent. Radix has no settings-row primitive. Specific shortcomings: (1) developers must manually compose icon + text + subtitle + suffix for every settings row, (2) there is no standardized suffix widget slot, (3) ExpanderRow with nested child rows is entirely custom work, (4) the `.property` variant (emphasizing value over label) has no equivalent pattern, (5) boxed list grouping with description footers requires manual composition every time.

---

### 12. AdwViewSwitcher / AdwViewStack (Responsive Tab Bar)

**What it looks like and how it behaves:**
`AdwViewSwitcher` displays tab-like buttons with icon + label. In **wide** mode, icon and label sit side-by-side. In **narrow** mode, icon stacks above label. It sits in the header bar. `AdwViewSwitcherBar` is a bottom bar variant, revealed only on narrow windows. The standard pattern uses a **breakpoint** (typically 550sp -- "sp" accounts for the Large Text accessibility setting): above 550sp, the ViewSwitcher appears in the header bar; below 550sp, it disappears from the header bar and the ViewSwitcherBar appears at the bottom. Both control the same `AdwViewStack`. The transition between top and bottom is automatic based on window width.

**Where it appears:**
- GNOME Settings (top tabs on desktop, bottom bar on phone-sized)
- GNOME Clocks (World, Alarms, Stopwatch, Timer)
- GNOME Weather
- Any GNOME app with 3-5 top-level sections

**Why it works well:**
- Solves the "where do tabs go on mobile?" question definitively: bottom, where thumbs can reach
- The transition is seamless -- same content, same icons, just repositioned
- Using "sp" units means the breakpoint adapts to the user's text size preference, not just window width
- Icon + label in both orientations ensures discoverability (unlike icon-only bottom tabs)
- The pattern is standardized across all GNOME apps, so users never have to learn a new navigation paradigm

**How it could be implemented on web:**
Render the same set of tab buttons in two locations (header area and bottom bar). Use a CSS media query or container query to show/hide the appropriate one. `position: fixed; bottom: 0` for the bottom bar. The tab buttons need both icon and text in both layouts, with `flex-direction: row` for wide and `flex-direction: column` for narrow. The "sp" concept can be approximated with `rem`-based breakpoints.

**Web equivalent and why it falls short:**
Web tab components (shadcn Tabs, Radix Tabs) are a single component in a single position. They do not move between locations based on viewport width. Mobile web apps sometimes implement bottom navigation separately from desktop tabs, but: (1) the two are usually separate components with separate state management, (2) there is no standard breakpoint convention for when to switch, (3) accessibility-aware breakpoints (accounting for font size) are not standard, (4) the transition between top tabs and bottom bar is almost never animated or even considered, (5) most web tab libraries show text-only tabs without icons, making the bottom-bar variant harder to implement.

---

### 13. Header Bar with Integrated Window Controls (CSD)

**What it looks like and how it behaves:**
GNOME's `AdwHeaderBar` merges the window title bar and the application toolbar into a single bar. The window control buttons (close, minimize, maximize) sit within the same row as application controls (back button, title, menu button, search toggle). The bar is drawn by the application, not the window manager (Client-Side Decoration). In split-view layouts, **split header bars** are used: each pane gets its own header bar, and libadwaita automatically hides redundant window buttons in the middle, showing them only at the outermost edges.

**Where it appears:**
- Every GNOME application
- Split header bars: GNOME Files (sidebar header + content header), GNOME Settings, GNOME Contacts

**Why it works well:**
- Eliminates the wasted space of a traditional title bar -- that vertical space now serves double duty
- Split header bars visually reinforce the pane structure: each pane is a self-contained unit with its own toolbar
- Automatic window button management means no duplicate close/minimize buttons at the seam of two panes
- The draggable area is the empty space in the header bar, preserving window management affordances

**How it could be implemented on web:**
In Electron, `titleBarOverlay: true` with the Window Controls Overlay API provides native window buttons positioned via CSS env vars (`env(titlebar-area-x)`, etc.). In Tauri, `decorations: false` + [tauri-controls](https://github.com/agmmnn/tauri-controls) renders platform-specific buttons. For pure web apps (browser context), this is not applicable since the browser chrome owns the title bar. However, the visual pattern of a combined toolbar/header can be implemented as a top bar with `position: sticky; top: 0` containing both navigation controls and action buttons.

**Web equivalent and why it falls short:**
Pure web apps cannot integrate with window controls. Even in Electron/Tauri, the shortcomings are: (1) the Window Controls Overlay API has limited browser support and quirks, (2) split header bars require manual management of which pane shows window buttons, (3) the drag region must be manually designated (`-webkit-app-region: drag`), (4) on Linux with GNOME, the button placement (left vs right) must be detected and respected, (5) most web app frameworks do not account for the title bar area at all in their layout systems.

---

### 14. Split Header Bars for Sidebar Layouts

**What it looks like and how it behaves:**
When using `AdwNavigationSplitView` or `AdwOverlaySplitView`, each pane (sidebar and content) has its own `AdwHeaderBar`. A vertical separator divides the two. Libadwaita automatically hides window buttons on the inner edges -- if the sidebar is on the left, only the left header bar shows the left-side window buttons, and only the right header bar shows the right-side window buttons. When the split view collapses (narrow width), the sidebar slides away, and only the content header bar remains visible with all window buttons.

**Where it appears:**
- GNOME Files (sidebar: folder tree; content: file list -- each with its own header)
- GNOME Settings (sidebar: section list; content: settings page)
- GNOME Contacts, GNOME Calendar

**Why it works well:**
- Each pane is visually self-contained, making the layout structure immediately legible
- Independent header bars allow each pane to have its own contextual actions (sidebar: "New Folder" button; content: sort/view toggle)
- The automatic window button hiding prevents visual confusion at the pane boundary
- When collapsed, the transition is clean -- no orphaned buttons or empty header areas

**How it could be implemented on web:**
Each pane gets its own `<header>` bar with `border-bottom`. A vertical `border-right` on the sidebar header creates the separator. On collapse (via media/container query), the sidebar header disappears entirely and the content header gains any necessary navigation buttons (hamburger/back).

**Web equivalent and why it falls short:**
Web split views almost never have independent header bars per pane. Typically there is one global header/navbar. This means: (1) contextual actions must be placed inside the pane content area, reducing the toolbar's usefulness, (2) there is no visual separation between sidebar controls and content controls, (3) the collapse transition often results in a visually jarring rearrangement, (4) no web component library provides split header bar management out of the box.

---

### 15. Preference Groups with Description Footers

**What it looks like and how it behaves:**
`AdwPreferencesGroup` wraps a set of `AdwActionRow` / `AdwExpanderRow` items with: a title above the group (bold text), an optional description below the title (muted text explaining the group), an optional header suffix widget (e.g., a button or link next to the title), and the boxed list of rows. The description can also appear below the group as a footer. `AdwPreferencesPage` wraps multiple groups with its own title and description, and supports search filtering across all groups.

**Where it appears:**
- GNOME Settings: every settings category groups rows under titled sections with descriptions
- GNOME Software: repository and update settings
- Any GNOME app's preferences window

**Why it works well:**
- The description footer explains WHY a setting exists or what consequences it has, right where the user is making the decision
- Group titles create scannable sections without heavy visual separators
- The header suffix allows inline actions at the group level (e.g., "Add Account" button next to "Online Accounts" heading)
- Search across all preferences groups means users do not need to know which group a setting belongs to

**How it could be implemented on web:**
A section container with: heading element for the title, `<p class="text-muted-foreground text-sm">` for the description, the boxed list inside, and an optional footer `<p>` after the list. The header suffix uses flex layout with `justify-between` on the heading row.

**Web equivalent and why it falls short:**
Web form/settings layouts use ad-hoc section headings. Specific shortcomings: (1) there is no standardized "preference group" component in any major web library, (2) description footers are almost never used -- help text appears on individual fields, not on groups, (3) header suffix widgets (buttons next to section titles) are custom one-offs, (4) built-in search across all preferences groups has no web equivalent pattern, (5) the visual consistency of title + description + boxed list + footer is recreated manually each time, leading to inconsistency.

---

### 16. Toast Overlay with Undo Actions

**What it looks like and how it behaves:**
`AdwToastOverlay` wraps a content area and displays `AdwToast` messages overlaid at the bottom. Key properties of `AdwToast`: a title (text), an optional action button (single button with a label like "Undo" attached to a GAction), a timeout in seconds (default non-zero; 0 = indefinite), and a priority (Normal or High -- high priority toasts jump the queue, pushing current toasts aside). Toasts cannot disappear while hovered, pressed on touchscreen, or when they have keyboard focus inside them. Multiple toasts queue rather than stack. The toast is a horizontal bar with rounded corners containing text on the left and the action button on the right.

**Where it appears:**
- GNOME Files: "Moved 3 files to Trash" [Undo]
- GNOME Text Editor: "Saved" confirmation
- GNOME Settings: "Wi-Fi Turned Off" [Undo]

**Why it works well:**
- The undo pattern is built into the toast primitive, not an afterthought. This encourages destructive operations to be undoable.
- The pause-on-hover/focus behavior prevents accidental dismissal when the user is reaching for the undo button
- Priority levels mean truly important toasts can interrupt less important ones without a separate notification system
- Queuing (not stacking) prevents vertical toast pile-ups that obscure content
- Single action button constraint forces clear, focused messaging

**How it could be implemented on web:**
A fixed-position container at the bottom center with `z-index` above content. Toasts enter/exit with CSS transitions (slide up). A timer starts on display, pauses on `mouseenter`/`focus-within`, resumes on `mouseleave`/`blur`. The queue is a JS array; only one toast is visible at a time. The action button triggers a callback and dismisses the toast. Sonner (used by shadcn) partially implements this.

**Web equivalent and why it falls short:**
Web toasts (sonner, react-hot-toast, shadcn Toast) are close but differ in important ways: (1) they typically stack multiple toasts vertically rather than queuing one at a time, leading to visual clutter, (2) the pause-on-hover for the undo button is not universally implemented, (3) there is no built-in priority system for urgent toasts to jump the queue, (4) the action button is often an afterthought rather than a first-class API (some toast libraries require custom rendering for actions), (5) web toasts often appear at the top-right (less reachable on mobile) rather than bottom-center, (6) the constraint of "one action button per toast" is not enforced, leading to overly complex toast messages.

---

### 17. Adaptive Layouts (Sidebar to Bottom Sheet)

**What it looks like and how it behaves:**
`AdwNavigationSplitView` shows sidebar + content side-by-side on wide screens. When the `collapsed` property is toggled (via a breakpoint), both children are placed inside an `AdwNavigationView` with animated page transitions -- the sidebar becomes a full page that navigates forward to the content page. `AdwOverlaySplitView` instead makes the sidebar overlay the content when collapsed, and it can optionally slide it from the side.

`AdwBottomSheet` presents content as a bottom sheet on narrow screens. `AdwMultiLayoutView` allows reparenting children between entirely different layouts (e.g., from a sidebar arrangement to a bottom sheet arrangement) at breakpoints, solving complex adaptive cases that cannot be handled by simple property toggles.

**Where it appears:**
- GNOME Contacts (sidebar list + contact detail, collapses to list then navigate to detail)
- GNOME Settings (sidebar section list + settings page)
- GNOME Maps (search panel is sidebar on desktop, bottom sheet on mobile)
- GNOME Weather (location sidebar on desktop, swipeable pages on mobile)

**Why it works well:**
- The sidebar-to-navigation transition is animated and uses the same back gesture as all other navigation, maintaining consistency
- The bottom sheet pattern for mobile is more natural than a hamburger menu because the content is already visible (peek state)
- `AdwMultiLayoutView` solves the hardest problem in responsive design: when a component needs to move to an entirely different part of the DOM at a breakpoint
- Breakpoints use "sp" (scalable pixels) that account for font size, not just viewport width

**How it could be implemented on web:**
For sidebar-to-navigation: at the breakpoint, hide the sidebar column and show a back button on the content pane. Use CSS `view-transition` or FLIP animations for the transition. For sidebar-to-bottom-sheet: use CSS `position: fixed; bottom: 0` at the breakpoint with a drag handle for the sheet. The bottom sheet needs touch gesture support (drag up to expand, drag down to dismiss). `AdwMultiLayoutView`'s reparenting has no direct CSS equivalent; it requires JS to move DOM nodes between containers at breakpoints, or rendering the component in two locations and toggling visibility.

**Web equivalent and why it falls short:**
Web responsive design handles simple reflow (stacking columns) well but struggles with: (1) sidebar-to-page-navigation transitions -- most web apps either always show the sidebar or always use a hamburger, with no animated transition between the two states, (2) bottom sheets are rare on web despite being common in mobile-native apps -- there is no standard web component for drag-to-expand bottom sheets, (3) reparenting components between different DOM locations at breakpoints is architecturally difficult in web frameworks (React/Svelte portals can help but are not designed for responsive reparenting), (4) "sp"-like units that combine viewport width with user font size preferences do not exist in CSS (you must use both `rem` and viewport units manually).

---

## CROSS-CUTTING RESEARCH FINDINGS

### Desktop vs Web UI Paradigm Gaps

Several overarching themes emerge from this research:

1. **Semantic component distinction**: Desktop toolkits encode meaning in the component choice itself (ProgressRing = blocking, ProgressBar = non-blocking; ContentDialog = form, TaskDialog = decision). Web libraries provide generic containers and leave semantics to the developer.

2. **Built-in adaptive behavior**: Desktop components like NavigationView, ViewSwitcher, and SplitView have responsive behavior built into the component with configurable breakpoints. Web components are static and require external responsive logic.

3. **Material/depth system**: Desktop UIs use a coherent material system (Mica base -> Layer fill -> Acrylic transients) that creates depth through translucency and blur. Web UIs use flat surfaces with borders and shadows, which communicate hierarchy less effectively.

4. **Standardized empty/error states**: AdwStatusPage means every GNOME app handles empty states identically. Web apps handle (or forget to handle) empty states individually.

5. **Undo as a first-class pattern**: GNOME bakes undo into the toast notification primitive. Web toast libraries treat action buttons as an optional addon, so undo behavior is inconsistently implemented.

6. **Settings UI as a primitive**: AdwActionRow, AdwExpanderRow, and AdwPreferencesGroup give GNOME a complete settings/preferences UI system. Web has no equivalent -- every settings page is built from scratch with generic components.

7. **Proximity-based interaction**: Fluent's Reveal Highlight responds to pointer proximity, not just pointer position. Web CSS `:hover` is binary (on/off) and per-element, making proximity effects require JavaScript.

---

## Sources

- [Mica material - Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/design/style/mica)
- [Acrylic material - Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/design/style/acrylic)
- [Materials in Fluent 2 Design System](https://fluent2.microsoft.design/material)
- [InfoBar - Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/infobar)
- [Teaching tips - Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/teaching-tip)
- [Command bar - Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/command-bar)
- [Dialog controls - Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/dialogs-and-flyouts/dialogs)
- [Progress controls guidelines - Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/design/controls/progress-controls)
- [NavigationView - Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/design/controls/navigationview)
- [Reveal Focus - Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/design/style/reveal-focus)
- [fluent-reveal-effect (GitHub)](https://github.com/d2phap/fluent-reveal-effect)
- [acrylic-mica-css (GitHub)](https://github.com/yell0wsuit/acrylic-mica-css)
- [Acrylic/Mica CSS implementation (Gist)](https://gist.github.com/AkiraVoid/b46609d53640f7ac4a05cfd2f82538d8)
- [AdwStatusPage - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.StatusPage.html)
- [AdwActionRow - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.ActionRow.html)
- [Boxed Lists - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/boxed-lists.html)
- [AdwViewSwitcher - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.ViewSwitcher.html)
- [AdwViewSwitcherBar - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.ViewSwitcherBar.html)
- [AdwToastOverlay - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.ToastOverlay.html)
- [AdwToast - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.Toast.html)
- [Adaptive Layouts - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.5/adaptive-layouts.html)
- [AdwNavigationSplitView - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.NavigationSplitView.html)
- [AdwPreferencesGroup - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.PreferencesGroup.html)
- [AdwHeaderBar - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.HeaderBar.html)
- [AdwBottomSheet - libadwaita docs](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.BottomSheet.html)
- [Header Bars - GNOME HIG](https://developer.gnome.org/hig/patterns/containers/header-bars.html)
- [Sidebars - GNOME HIG](https://developer.gnome.org/hig/patterns/nav/sidebars.html)
- [Cleaning up header bars (Alice Mikhaylenko blog)](https://blogs.gnome.org/alicem/2021/09/10/cleaning-up-header-bars/)
- [Libadwaita 1.4 (Alice Mikhaylenko blog)](https://blogs.gnome.org/alicem/2023/09/15/libadwaita-1-4/)
- [Libadwaita 1.6 (Alice Mikhaylenko blog)](https://blogs.gnome.org/alicem/2024/09/13/libadwaita-1-6/)
- [Rethinking Adaptivity (Alexander Mikhaylenko blog)](https://blogs.gnome.org/alexm/2023/06/15/rethinking-adaptivity/)
- [tauri-controls (GitHub)](https://github.com/agmmnn/tauri-controls)
- [Custom Title Bar - Electron docs](https://www.electronjs.org/docs/latest/tutorial/custom-title-bar)
- [Snackbar vs Toast comparison (Medium)](https://medium.com/design-bootcamp/ux-blueprint-01-snackbar-vs-toast-decoding-the-subtle-differences-in-design-systems-8ad82ff61115)
- [Glowing hover effect (Frontend Masters)](https://frontendmasters.com/blog/glowing-hover-effect/)
- [CommandBar spec (DeepWiki)](https://deepwiki.com/microsoft/microsoft-ui-xaml-specs/9.1-commandbar)
- [DIY Fluent Acrylic for Web (Microsoft Design on Medium)](https://medium.com/microsoft-design/diy-a-web-version-the-fluent-design-systems-acrylic-material-fe2eac2a40bb)
