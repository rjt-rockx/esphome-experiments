# Native iOS/macOS UI Patterns Uncommon or Missing from Web UI Libraries

## 1. INTERACTION PATTERNS

### 1.1 Press-State Scale-Down (Touch Feedback)

**What it looks like and how it behaves:** When you tap and hold on a button, card, or list item in iOS, the element subtly shrinks (typically to ~0.96-0.98 scale) with a spring-timed easing. Releasing it springs back to full size. This is not a color change or opacity shift -- it is a physical, dimensional response. The scale happens immediately on touch-down, before the action fires. If you drag your finger off the element, it springs back without triggering the action.

**Where it appears:** App Store cards, Messages app conversation bubbles when tapped, all buttons in the iOS Calculator app, widget cards on the Home Screen, and virtually every tappable element in Apple's own apps. The App Store's "Today" cards are a canonical example -- the entire card physically compresses under your finger.

**Why it works well:** It provides immediate, unambiguous feedback that the system has registered your touch before any action occurs. The spring physics make it feel like you are interacting with a real physical object that has mass and elasticity. This bridges the gap between the flat glass surface and the user's mental model of pushing a button.

**How it could be implemented on web:** Use CSS `transform: scale(0.97)` with the `:active` pseudo-class. The critical missing piece is the easing. iOS uses spring physics, not cubic-bezier. On the web, you can approximate this with the CSS `linear()` timing function to encode a spring curve, or use the Motion library's `spring()` generator to produce a CSS `linear()` value. The `transition` should be short on press-down (~150ms) and longer on release (~400ms with overshoot). Touch events (`touchstart`/`touchend`) are more reliable than `:active` on mobile browsers for this pattern.

**Web equivalent and why it falls short:** Web libraries like shadcn/ui typically use `opacity: 0.8` or a darker background color on `:active`. This is a color-space change, not a spatial one. It does not communicate physicality. Some libraries use `transform: translateY(1px)` which is closer but lacks the spring-back animation. The fundamental issue is that web defaults use `ease` or `ease-in-out` curves rather than spring physics, making every interaction feel computed rather than physical.

---

### 1.2 Rubber-Band / Elastic Overscroll

**What it looks like and how it behaves:** When you scroll past the boundary of a scrollable container, the content continues to move in the scroll direction with decreasing velocity, as if attached to a rubber band, then springs back to the boundary. The resistance increases the further you pull. This was first demonstrated at the original iPhone keynote in 2007.

**Where it appears:** Every scrollable view in iOS and macOS -- Safari, Settings, Mail, all scroll views. On macOS, the effect is present in most apps on both the body and nested scrollable containers.

**Why it works well:** It provides a visceral signal that you have reached the end of content. Without it, scrolling simply stops dead, which feels like a broken interaction. The elastic response communicates the boundary while maintaining the illusion of momentum-based physics. It also prevents the jarring "scroll chaining" where overscrolling an inner container accidentally scrolls the page behind it.

**How it could be implemented on web:** Safari on iOS provides this natively on the `<body>`. For nested containers, it does not work automatically. Chrome on macOS supports it on the body but not on overflow divs. There is a polyfill (`elastic-scroll-polyfill` by atomiks on GitHub) that adds the effect to Chrome and Firefox on macOS. For custom implementations, you would track `touchmove` events past the scroll boundary and apply a `transform: translateY()` with a logarithmic resistance function, then animate back with a spring on `touchend`. `overscroll-behavior: contain` can prevent scroll chaining but does not add the elastic effect.

**Web equivalent and why it falls short:** The web typically offers nothing -- scrolling just stops. `overscroll-behavior` controls chaining but not the visual elastic effect. `-webkit-overflow-scrolling: touch` enables momentum scrolling on iOS but is deprecated and does not add elasticity to nested containers. The gap is particularly noticeable in chat apps and feeds where users frequently hit scroll boundaries.

---

### 1.3 Swipe Actions on List Items

**What it looks like and how it behaves:** Swiping left on a list row reveals one or more action buttons (delete, archive, flag) that slide in from the right edge. The row tracks your finger position in real-time. A short swipe reveals buttons; a full swipe executes the primary action immediately with a satisfying animation where the row slides entirely off screen. Swiping right reveals different actions (mark as read, pin). The buttons have distinct colors (red for destructive, blue/orange for others). The row snaps to reveal buttons or snaps back if the swipe was insufficient.

**Where it appears:** Mail (swipe for delete/archive/flag), Messages (swipe for delete/pin), Reminders, Notes, and essentially every list-based Apple app.

**Why it works well:** It allows quick, gestural access to common actions without requiring the user to enter an "edit mode" or open a context menu. The progressive disclosure (short swipe vs. full swipe) provides two levels of commitment. The color coding provides clear affordance. The finger-tracking makes it feel directly manipulated rather than triggered.

**How it could be implemented on web:** Listen to `touchstart`, `touchmove`, and `touchend` events. On horizontal `touchmove`, apply `transform: translateX()` to the row content to reveal absolutely-positioned action buttons behind it. Use a velocity threshold (not just distance) to determine whether to snap open or snap closed -- iOS considers flick velocity, not just displacement. For full-swipe, detect when displacement exceeds ~60% of row width or velocity exceeds a threshold, then animate the row off-screen and remove it from the DOM with a height collapse animation.

**Web equivalent and why it falls short:** Web libraries almost never include swipe actions. shadcn/ui and Radix have no equivalent component. The typical web fallback is a "..." overflow menu at the end of each row or checkboxes with a bulk action toolbar. Both require more taps and break the flow of scanning a list. Some React libraries like `react-swipeable-list` exist but feel clunky compared to native because they lack velocity-based snap decisions and spring physics on the settle animation.

---

### 1.4 Long-Press Context Menus with Preview

**What it looks like and how it behaves:** Press and hold on an element. After ~500ms, the background dims and blurs, the element lifts and scales up slightly with a spring animation, and a context menu appears below it. If the element is a link or content preview, a live preview of the content appears above the menu. The preview can be dismissed by tapping the blurred background, and the element animates back to its original position. The menu items support icons, dividers, sub-menus, and destructive action styling (red text).

**Where it appears:** Safari (long-press links for preview + menu), Photos (long-press an image for share/copy/etc.), Home Screen (long-press app icons for quick actions), Files, Notes.

**Why it works well:** It provides rich, contextual actions without navigating away from the current view. The preview eliminates the need to actually navigate to content just to check what it is. The dimmed/blurred background clearly establishes a modal context. The spring animation on the lifted element creates a sense of "picking up" the item.

**How it could be implemented on web:** The new Popover API with CSS Anchor Positioning gets close to the menu portion. For the full effect: detect long-press via `setTimeout` on `pointerdown` (cleared on `pointermove` beyond a threshold or `pointerup`). On trigger, apply `backdrop-filter: blur(20px)` to an overlay, animate the element with `transform: scale(1.05)` and `box-shadow` increase, then show an anchored popover menu. The preview could use an `<iframe>` or pre-rendered thumbnail. The View Transition API could handle the morph from in-place to lifted state.

**Web equivalent and why it falls short:** The web's native right-click context menu is not customizable and looks nothing like native app menus. Dropdown menus from libraries like Radix/shadcn are click-triggered, not long-press-triggered, and have no preview functionality. There is no concept of the element "lifting" from the page. The Popover API handles the menu positioning well but does not address the theatrical presentation (blur, lift, spring) that makes the iOS version feel cohesive.

---

### 1.5 Haptic-Like Visual Feedback

**What it looks like and how it behaves:** On iOS, haptic feedback (physical vibration) accompanies UI interactions -- toggling a switch, snapping a picker wheel to a value, confirming a destructive action. On the web, you cannot produce haptics (Safari does not support the Vibration API), but the visual patterns that accompany haptics are equally important and are missing from web UIs.

**Where it appears:** The toggle switch in Settings has a subtle bounce at the end of its travel. The date picker wheel has micro-snaps at each value. The pull-to-refresh spinner has a threshold "click" where the spinner icon changes state.

**Why it works well:** Even without physical haptics, the visual accompaniment (a bounce, a snap, a momentary pause) communicates that something has been registered. It provides rhythm to interactions.

**How it could be implemented on web:** For the toggle switch bounce, add a spring overshoot animation on the knob when it reaches either end. For picker snaps, use CSS `scroll-snap-type: y mandatory` with a brief `transform: scale(1.02)` animation on the snapped item. For threshold confirmation, change the element's visual state (color, icon) at a specific scroll/drag position with a brief 50ms pause before continuing. Safari on iOS 18+ supports haptic feedback through a hack: creating a hidden `<input type="checkbox" switch />` element, toggling it programmatically to trigger the haptic, then removing it.

**Web equivalent and why it falls short:** Web toggles, sliders, and pickers have no snap or bounce behavior. They transition linearly from A to B. A shadcn Switch slides the knob with a smooth ease -- there is no overshoot or bounce at the terminal position. This makes every toggle feel like a slider rather than a physical switch.

---

## 2. LAYOUT PATTERNS

### 2.1 Inset Grouped Table View (iOS Settings Style)

**What it looks like and how it behaves:** Content is organized into discrete sections, each with rounded corners (typically ~10px radius), inset from the screen edges by ~20px. Each section has an optional uppercase-small section header above it and an optional dimmer footnote below it. Rows within a section are separated by hairline dividers that are inset from the left edge (they start at the text's leading edge, not the cell's edge). The background behind the sections is a secondary system background color (slightly different from the card color).

**Where it appears:** Settings app (the canonical example), Wi-Fi picker, Bluetooth device list, Notification preferences, Health app settings, most forms in Apple's apps.

**Why it works well:** It creates clear visual grouping without heavy borders. The inset rounded sections float on the background, creating a sense of layered cards. The section headers and footers provide context without cluttering the rows. The left-inset dividers are a subtle but important detail -- they align with content rather than stretching full-width, which makes the section feel like one continuous card rather than a stack of separate rows.

**How it could be implemented on web:**
- Container: `border-radius: 10px; overflow: hidden; margin-inline: 16px; background: var(--card);`
- Row dividers: Use `border-bottom` on each row but with `margin-left: 16px` (or `padding-left` on the row with the border on an inner element) so the divider starts at the text edge, not the card edge. The last row should have no divider.
- Section header: Small, uppercase, `text-muted-foreground`, positioned above the card with `padding-left` matching the card's inset + the row's padding.
- Section footer: Same positioning as header but below, used for explanatory text.
- Page background: `bg-muted` or a slightly different shade than the card.

**Web equivalent and why it falls short:** Web forms typically use full-width cards or no card at all. shadcn's Card component could be used per-section but does not have the convention of left-inset dividers, section headers as external labels, or the specific spacing rhythm. Most web settings pages use a single scrolling form or accordion sections. The iOS pattern's visual hierarchy is much clearer because the sections, headers, and footers create a scannable table of contents for the page.

---

### 2.2 SF Symbols Integration Pattern

**What it looks like and how it behaves:** Icons that match the weight and size of adjacent text automatically. As the font weight or size changes, the icon adjusts proportionally. Icons support nine weights (ultralight through black), three scales (small, medium, large), four rendering modes (monochrome, hierarchical, palette, multicolor), and animations (bounce, pulse, variable color, scale, appear, disappear, replace, and the new Draw animation in SF Symbols 7). The icons are optically aligned with text baselines.

**Where it appears:** Every Apple app. Settings app rows (colored circle backgrounds with white symbols), tab bars, toolbars, alert icons, inline with text labels everywhere.

**Why it works well:** The tight integration with typography creates a cohesive visual language where icons never look "stuck on" -- they feel like part of the text. The rendering modes (hierarchical and palette) allow a single icon to communicate depth and emphasis. The variable color animation (where the icon fills progressively) is used for volume, signal strength, and progress indicators, providing continuous visual feedback without needing multiple icon files.

**How it could be implemented on web:** Lucide icons (which the project already uses) cover the glyph library aspect but not the multi-weight or rendering mode system. For weight matching, you would need SVG icons with variable stroke-width that responds to CSS custom properties. For the colored circle backgrounds (as in iOS Settings), wrap icons in a `w-7 h-7 rounded-[6px] flex items-center justify-center` container with a background color and white icon. For animations, CSS keyframes can reproduce bounce and pulse, but variable color fill requires animating SVG `clip-path` or gradient stops. The new CSS `linear()` function enables spring-based bounce animations that match iOS timing.

**Web equivalent and why it falls short:** Web icon libraries (Lucide, Heroicons, Phosphor) provide single-weight icons. They do not respond to surrounding font weight. Heroicons offers outline/solid variants but no continuous weight spectrum. None support rendering modes (hierarchical coloring where primary/secondary/tertiary parts of the icon have different opacities). Animation is entirely manual. The result is that web icons always look like a separate design system from the text, whereas SF Symbols look like they grew from the same typographic roots.

---

### 2.3 Navigation Stack with Interactive Swipe-Back

**What it looks like and how it behaves:** Pushing a new view slides it in from the right edge. The previous view simultaneously slides left and dims slightly. The navigation bar title cross-fades. Swiping from the left edge of the screen interactively reverses this transition -- the current view tracks your finger and you can see the previous view sliding back in underneath. Releasing mid-swipe snaps forward or backward based on velocity and position. The back button's chevron is connected to this gesture -- its position subtly tracks the swipe progress.

**Where it appears:** Every UINavigationController-based app (Settings, Mail, Messages, Files, etc.).

**Why it works well:** It provides a spatial mental model -- "deeper" content is to the right, and you can always gesture back. The interactive, cancellable nature means the user never feels trapped. The parallax between the incoming and outgoing views (the back view moves at ~1/3 speed) creates depth.

**How it could be implemented on web:** The View Transition API (Baseline Newly Available as of late 2025) is the closest web primitive. You can assign `view-transition-name` to page containers and define `@keyframes` for `::view-transition-old` and `::view-transition-new` pseudo-elements. For the interactive swipe-back, you would need to detect edge swipes with Pointer Events and manually interpolate the transition progress (the View Transition API does not support interactive/gesture-driven progress natively yet). SvelteKit could integrate this with its `$navigating` store and `afterNavigate` lifecycle. Cross-document view transitions (MPA) work in Chrome 126+ and Safari 18.2+.

**Web equivalent and why it falls short:** Web navigation is a hard cut (or a full-page fade/slide). Even with the View Transition API, transitions are fire-and-forget -- they cannot be scrubbed interactively by the user's finger. There is no convention for edge-swipe navigation. The back button is a browser chrome element with no visual connection to the page content. Mobile web apps feel "webby" primarily because navigation lacks this spatial, interactive transition.

---

## 3. VISUAL PATTERNS

### 3.1 Materials: Vibrancy and Translucency

**What it looks like and how it behaves:** In Apple's design system, a "material" is a translucent layer that blurs the content behind it while also tinting it. There are multiple material thicknesses: ultra-thin, thin, regular, thick. "Vibrancy" is applied to foreground content (text, icons) on top of a material -- it pulls color from behind the blur to make the text/icons appear luminous and integrated with the background rather than simply opaque white/black on blur.

**Where it appears:** macOS menu bars, Notification Center, iOS Control Center, the tab bar in most iOS apps, sidebar in iPadOS/macOS apps, the Lock Screen notifications.

**Why it works well:** Materials create a sense of spatial hierarchy -- you can see that content exists behind the current layer, which maintains context. Vibrancy makes text feel like it belongs to the blurred layer rather than floating on top of it. The varying thickness levels give designers a vocabulary for how much background context to preserve.

**How it could be implemented on web:** CSS `backdrop-filter: blur()` combined with a semi-transparent `background-color` gets the basic effect. For varying thicknesses:
- Ultra-thin: `backdrop-filter: blur(10px); background: rgba(255,255,255,0.1)`
- Thin: `blur(20px); rgba(255,255,255,0.15)`
- Regular: `blur(30px); rgba(255,255,255,0.25)`
- Thick: `blur(40px); rgba(255,255,255,0.4)`

Vibrancy is harder. The closest approximation is using `mix-blend-mode: overlay` or `plus-lighter` on text over a blurred element, which allows background colors to bleed through. True vibrancy would require the text to be aware of the content behind the blur, which CSS cannot do (the blur happens in the compositor). `backdrop-filter` is now supported in all major browsers including Firefox.

**Web equivalent and why it falls short:** Web apps typically use solid backgrounds with drop shadows for layering. Even when `backdrop-filter: blur()` is used, it is usually applied uniformly without the material thickness vocabulary, and vibrancy (luminous, color-responsive text) is essentially impossible to replicate faithfully. The result is that web overlays feel like they sit on top of the page rather than within it.

---

### 3.2 Variable Blur (Gradient Blur)

**What it looks like and how it behaves:** A blur that varies in intensity across a surface. The bottom of the Lock Screen has a strong blur that fades to clear toward the middle of the screen. The Music app's "Now Playing" screen blurs album art more at the top and bottom edges. This is not a uniform blur with a gradient overlay -- the blur radius itself changes.

**Where it appears:** iOS Lock Screen (bottom edge), Music app Now Playing, some notification backgrounds, macOS Finder window backgrounds.

**Why it works well:** It preserves context where it matters (center/focus area) while softening distracting areas (edges). Uniform blur is an all-or-nothing approach; variable blur is surgical.

**How it could be implemented on web:** CSS `backdrop-filter` does not support gradient blur natively. Workarounds:
1. Stack multiple blur layers with CSS `mask-image: linear-gradient(...)` to control where each blur level is visible. For example, three stacked `div`s with `backdrop-filter: blur(5px)`, `blur(15px)`, `blur(30px)`, each masked to show in a different vertical band.
2. Use SVG `<feGaussianBlur>` with `<feComponentTransfer>` referenced via `filter: url(#...)`, though this is expensive and hard to apply to dynamic backgrounds.
3. Canvas-based approaches with `CanvasRenderingContext2D.filter` applied in progressive strips.

None of these are performant for real-time use on dynamic content.

**Web equivalent and why it falls short:** There is no web equivalent. Developers either use uniform blur or no blur. The inability to do gradient blur means web apps cannot create the sophisticated depth-of-field effects that make iOS screens feel like physical layers at varying distances from the viewer.

---

### 3.3 Dynamic Island / Morphing Containers

**What it looks like and how it behaves:** A pill-shaped container (the Dynamic Island on iPhone 14 Pro+) that morphs its shape to accommodate different content states. It expands smoothly from a small pill to a larger rounded rectangle, with content cross-fading during the morph. The shape transition uses spring physics and the corners maintain continuous curvature (squircle, not CSS `border-radius` circles). The expansion can be asymmetric -- it might grow more in one direction. Content within it uses the FLIP principle (First, Last, Invert, Play) to animate from one layout to another.

**Where it appears:** Dynamic Island on iPhone (timer, music, navigation, calls, Live Activities), Live Activities on the Lock Screen (sports scores, delivery tracking, ride-sharing).

**Why it works well:** It reuses a fixed screen element for multiple purposes, reducing cognitive load ("the same spot always has contextual info"). The smooth morphing makes state changes feel continuous rather than replacing one UI with another. The spring physics make it feel alive.

**How it could be implemented on web:** The FLIP technique is the core approach. Record the bounding box of the container in state A, apply state B, record the new bounding box, then use `transform` to animate from A to B. GSAP's Flip plugin automates this. For the morphing shape, animate `width`, `height`, `border-radius`, and `translate` simultaneously. Use the CSS `linear()` function or a spring animation library to get the spring easing. For squircle corners, use SVG `clip-path` with superellipse curves or the `paint()` worklet (Houdini API, Chrome only). Content inside should use the View Transition API or FLIP for layout animation.

**Web equivalent and why it falls short:** Web UI has no concept of a persistent container that morphs between states. Toasts and notifications pop in/out as discrete elements. Dialogs appear/disappear. Nothing on the web smoothly transforms its shape to contain different content. The closest is an animated toast library, but toasts do not morph -- they slide in, show content, and slide out. The web lacks the concept of a shape-shifting persistent UI element.

---

### 3.4 Continuous Corner Radius (Squircle)

**What it looks like and how it behaves:** iOS app icons and UI elements do not use circular `border-radius`. They use a "superellipse" or "squircle" -- a curve that transitions more gradually from the flat edge to the curved corner, creating a smoother, more organic shape. The mathematical formula is `|x/a|^n + |y/b|^n = 1` where n > 2 (typically ~4-5 for iOS).

**Where it appears:** All iOS app icons, widget corners, notification cards, card UI throughout the system.

**Why it works well:** Circular border-radius creates an abrupt transition from straight edge to curve. The squircle's gradual transition looks more natural and premium. It is a subtle difference but contributes significantly to the overall "polished" feel of iOS.

**How it could be implemented on web:** No native CSS support. Options:
1. SVG `clip-path` with a hand-drawn superellipse path.
2. The CSS `paint()` worklet (Houdini) can draw squircle shapes, but this is Chrome/Edge only.
3. A pre-generated SVG mask applied via `mask-image`.
4. The `figma-squircle` npm package generates SVG paths.

**Web equivalent and why it falls short:** CSS `border-radius` produces circular arcs. There is no `border-radius-smoothing` or `corner-shape` property in CSS (though it has been proposed). Every rounded rectangle on the web has slightly harsher corners than its iOS equivalent.

---

## 4. CONTROL PATTERNS

### 4.1 Segmented Controls

**What it looks like and how it behaves:** A pill-shaped container with two or more segments. The selected segment has a white/elevated "thumb" that slides between segments with a spring animation. The thumb casts a subtle shadow. Tapping a different segment animates the thumb to that position. The segments are not separate buttons -- they are a unified control where the thumb is the moving element.

**Where it appears:** Maps (Map/Transit/Satellite), Calendar (Day/Week/Month/Year), Files (Recents/Browse), Settings sections throughout.

**Why it works well:** It makes the current selection spatially obvious through the elevated thumb. The sliding animation shows the transition between states rather than an instantaneous swap. It is compact, touch-friendly, and communicates mutual exclusivity (only one option is active).

**How it could be implemented on web:** Create a container with `bg-muted rounded-lg p-1`. Position an absolutely-positioned "thumb" `div` with `bg-background rounded-md shadow-sm` behind the segments. On selection change, animate the thumb's `left` (or `transform: translateX`) to the new segment's position using a spring easing. Use `transition: transform 300ms` with a spring-approximating `linear()` function. Radio inputs can provide the accessible semantics with `sr-only` styling.

**Web equivalent and why it falls short:** shadcn/ui has a Tabs component that uses a bottom underline indicator. Radix has a Tabs primitive. Neither has the elevated sliding thumb. The underline is a 2D indicator; the iOS thumb is a 3D element with shadow. Some component libraries (like the one in iOS-style CSS frameworks) attempt this but usually lack the spring animation, the shadow, or both.

---

### 4.2 Steppers

**What it looks like and how it behaves:** A compact control with a minus button on the left and plus button on the right, separated by a hairline divider. The current value is displayed nearby (usually to the left as a label, not inside the stepper). Tapping +/- changes the value by a fixed increment with a brief haptic and a number change animation. Long-pressing +/- begins auto-repeating at an accelerating rate.

**Where it appears:** Settings (text size adjustment), Timer, Alarm (number of snoozes), Shopping apps (quantity selectors).

**Why it works well:** It constrains input to valid increments, eliminating invalid entries. The auto-repeat on long-press allows quickly reaching distant values without typing. The compact form factor fits inline with other content.

**How it could be implemented on web:** A `div` with two buttons and `border-radius`, with the value displayed externally. For auto-repeat: on `pointerdown`, start a `setTimeout` for the first repeat (~500ms), then `setInterval` at decreasing intervals (300ms, 200ms, 100ms). Clear on `pointerup` or `pointerleave`. Animate the value change with the View Transition API or a simple CSS counter animation.

**Web equivalent and why it falls short:** Web number inputs (`<input type="number">`) have browser-provided spinners that are tiny, unstyled, and desktop-oriented. shadcn/ui has no Stepper component. Most web apps use a plain number input or a +/- button pair without auto-repeat, without the connected visual treatment, and without the value-change animation.

---

### 4.3 Date/Time Wheel Picker

**What it looks like and how it behaves:** Rotating drums that scroll vertically through values (month, day, year, hour, minute). Each drum scrolls independently with momentum. Values snap to center with a spring animation. The selected value (at center) is highlighted with a semi-transparent background band. Scrolling has the rubber-band effect at boundaries. The 3D perspective effect makes items above/below center appear to curve away.

**Where it appears:** Clock app (set alarm), Calendar (date entry), Reminders (due date), any date/time input.

**Why it works well:** It provides spatial, tactile navigation through sequential values. The momentum scrolling lets you quickly traverse large ranges. The snap behavior ensures valid selections. The 3D perspective creates an affordance that says "this rotates." It is far more compact than a full calendar grid for simple date entry.

**How it could be implemented on web:** Use a scrollable container with `scroll-snap-type: y mandatory` and `scroll-snap-align: center` on each item. Apply CSS `perspective` to the container and `transform: rotateX()` calculated based on each item's distance from center (via `IntersectionObserver` or scroll position). The highlight band is a fixed-position semi-transparent stripe at the container's vertical center. The BetterScroll library's Wheel plugin provides the JS scroll physics. For the 3D curve effect, each item needs a dynamically calculated `rotateX` and `translateZ` based on its offset from center.

**Web equivalent and why it falls short:** HTML `<input type="date">` opens a native picker that looks different on every browser and cannot be styled. Custom date pickers on the web are almost always calendar grids (like shadcn's DatePicker which uses a month calendar). Calendar grids work for date ranges but are overkill for simple "pick a time" interactions. No web component library ships a wheel picker. The wheel provides a more embodied, faster interaction for sequential value selection.

---

### 4.4 Pull-Down Menus (iOS 14+)

**What it looks like and how it behaves:** A menu that appears below (or contextually near) a button when tapped. It is not a dropdown select -- it is a full menu with icons, dividers, sub-menus, checkmarks for current selection, and destructive styling. The menu appears with a scale-up spring animation from the button's position. It supports inline section headers. Sub-menus expand horizontally to the side. The menu dismisses with a scale-down animation back to the button.

**Where it appears:** The "+" button in Notes, the sort button in Files, the "..." overflow button in Safari, virtually any action button in iOS 14+ apps.

**Why it works well:** It replaces action sheets (which slide up from the bottom and are disconnected from the trigger) with menus that are spatially connected to their trigger. The spring animation from the trigger button creates a causal relationship between tap and menu. Sub-menus provide hierarchy without navigation. Checkmarks show current state inline.

**How it could be implemented on web:** The Popover API + CSS Anchor Positioning gets the positioning right. Use `popover` attribute on a `<div>`, `popovertarget` on the button, and `anchor-name`/`position-anchor` for spatial relationship. For the spring scale animation, set `@starting-style { transform: scale(0.8); opacity: 0; }` and transition to `scale(1); opacity: 1` with a spring-like `linear()` easing and `transform-origin` set to the anchor point. For sub-menus, nest popover elements. For checkmarks and icons, use flexbox rows with leading icons and trailing check marks.

**Web equivalent and why it falls short:** shadcn's DropdownMenu (via Radix) is functionally close but uses a fade-in animation rather than a spring-from-origin animation. The menu does not visually originate from the button -- it appears in place. Radix does support sub-menus and checkmarks, so the content model is similar, but the presentation lacks the spatial animation that connects menu to trigger. The `@starting-style` CSS feature enables the scale-from-origin effect but few libraries have adopted it yet.

---

### 4.5 Inline Editing with Confirm/Cancel

**What it looks like and how it behaves:** In list views, tapping "Edit" transitions cells into an editable state in-place. Delete controls (red minus circles) slide in from the left. Reorder handles appear on the right. The transition is animated -- controls slide/fade in, content shifts to accommodate them. Tapping "Done" reverses the transition. Individual items can also enter inline edit mode (e.g., renaming a file in Files by long-pressing and selecting "Rename" -- the label becomes an editable text field in place).

**Where it appears:** Reminders (edit/reorder items), Phone app Favorites (edit), Home Screen (jiggle mode), Files (rename inline).

**Why it works well:** The user never leaves the current context. Editing happens where the content lives, not in a modal or separate screen. The animated transition between view and edit states makes the mode change clear without being jarring.

**How it could be implemented on web:** For list editing: toggle a CSS class that controls the visibility of delete buttons (with `transform: translateX` animation from `-30px` to `0`) and reorder handles. For inline rename: replace a `<span>` with an `<input>` pre-filled with the current value, auto-focused, with Enter to confirm and Escape to cancel. Use the View Transition API to animate the morph from span to input. For reorder, integrate a drag-and-drop library or the native HTML Drag and Drop API with `draggable` attribute.

**Web equivalent and why it falls short:** Web apps typically use modal dialogs for editing or navigate to an edit page. Inline editing exists in some apps (Notion, Trello) but is implemented ad-hoc without the choreographed iOS transition where all rows simultaneously shift to accommodate edit controls. The coordinated animation of multiple elements entering/exiting edit mode simultaneously is rare on the web.

---

## Summary of Key Gaps

The most impactful patterns that are missing from web UI libraries and would most differentiate a web app's feel:

1. **Spring physics everywhere** -- iOS uses spring animations as the default, not `ease-in-out`. The CSS `linear()` function now makes this achievable but no library has adopted it as the default timing function.

2. **Press-state scale-down** -- A trivial CSS change (`transform: scale(0.97)` on `:active`) that almost no web library implements but that immediately makes touch interactions feel physical.

3. **Inset grouped table view** -- The most recognizable iOS layout pattern has no direct shadcn/web equivalent. It is entirely achievable with CSS but requires a deliberate component.

4. **Swipe actions on list items** -- A high-impact mobile interaction pattern that web libraries completely ignore.

5. **Morphing containers / FLIP animations** -- The View Transition API is enabling this but no component library packages it into reusable patterns.

6. **Squircle corners** -- A subtle but pervasive difference. CSS has no native solution and likely will not for some time.

---

## Sources

- [Springs and Bounces in Native CSS - Josh W. Comeau](https://www.joshwcomeau.com/animation/linear-timing-function/)
- [CSS Spring Easing Generator](https://www.kvin.me/css-springs/how-to-use)
- [elastic-scroll-polyfill - GitHub](https://github.com/atomiks/elastic-scroll-polyfill)
- [iOS Crystalline Blurred Backgrounds with CSS Backdrop Filters](https://fjolt.com/article/css-ios-crystalline-effect-backdrop-filter)
- [Create OS-style backgrounds with backdrop-filter - web.dev](https://web.dev/articles/backdrop-filter)
- [Materials - Human Interface Guidelines - Apple](https://developer.apple.com/design/human-interface-guidelines/materials)
- [Popover Context Menus with Anchor Positioning - Frontend Masters](https://frontendmasters.com/blog/popover-context-menus-with-anchor-positioning/)
- [Menus, toasts and more with the Popover API - Frontend Masters](https://frontendmasters.com/blog/menus-toasts-and-more/)
- [Animating Layouts with the FLIP Technique - CSS-Tricks](https://css-tricks.com/animating-layouts-with-the-flip-technique/)
- [FLIP Your Animations - Aerotwist](https://aerotwist.com/blog/flip-your-animations/)
- [View Transition API - MDN](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API)
- [Mastering Smooth Page Transitions with View Transitions API in 2026](https://dev.to/krish_kakadiya_5f0eaf6342/mastering-smooth-page-transitions-with-the-view-transitions-api-in-2026-31of)
- [SF Symbols - Apple Developer](https://developer.apple.com/sf-symbols/)
- [What's new in SF Symbols 7 - WWDC25](https://developer.apple.com/videos/play/wwdc2025/337/)
- [Momentum Scrolling on iOS Overflow Elements - CSS-Tricks](https://css-tricks.com/snippets/css/momentum-scrolling-on-ios-overflow-elements/)
- [overscroll-behavior - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overscroll-behavior)
- [backdrop-filter - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter)
- [The Path To Awesome CSS Easing With linear() - Smashing Magazine](https://www.smashingmagazine.com/2023/09/path-css-easing-linear-function/)
- [Framework7 - List View Documentation](https://framework7.io/docs/list-view)
- [ios-haptics - GitHub (Safari iOS haptic hack)](https://github.com/tijnjh/ios-haptics)
- [What's New in Web UI: I/O 2025 Recap - Chrome Developers](https://developer.chrome.com/blog/new-in-web-ui-io-2025-recap)
- [GSAP Flip Plugin](https://gsap.com/docs/v3/Plugins/Flip/)
- [BetterScroll Wheel Plugin](https://better-scroll.github.io/docs/en-US/plugins/wheel.html)
- [Context Menus - Human Interface Guidelines - Apple](https://developer.apple.com/design/human-interface-guidelines/context-menus)
