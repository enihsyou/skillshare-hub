---
name: design-words
description: Use when UI feedback is vague (make it modern, make it pop, feels premium) or when a design pattern needs a name. Turns intent into precise design vocabulary and concrete specs for layout, components, overlays, surfaces, text, states and motion.
---

# Design Words

A shared vocabulary for turning subjective UI feedback into specific, buildable instructions.

Most bad UI prompts are not bad ideas. They are underspecified: "make it more modern", "make it pop", "it feels off". There is usually already a word for what the person means. Find that word, use it, and the request becomes one sentence.

## Workflow

1. **Restate the ask in one line.** "You want this features section to look less generic" becomes "bento grid, hairline borders, stagger on appear."
2. **Resolve ambiguity with a question, not a guess.** If two interpretations produce very different UIs, offer 2-3 named options. Example: "'Popup' could be a drawer, bottom sheet, popover, toast or banner - which behavior do you want?"
3. **Write the spec before the code**, grouped by layer: layout, components, surfaces, text, states, motion.
4. **Build in layer order.** Structure first, then appearance, then states, then motion.
5. **Self-check** against the guardrails below. For UI work, check desktop and mobile widths plus loading, empty and error states.

When the user does not know the word, ask what it *does*, then map it with the reverse lookup. Never invent jargon the user cannot verify.

## Vague feedback to precise terms

| They said | They probably mean | Ask for |
| --- | --- | --- |
| "make it modern" | restrained and current | hairline borders instead of shadows, balanced text, a container, one accent, ease-out motion |
| "make it pop" | hierarchy and contrast | elevation levels, badge, a larger type-scale jump, stagger on appear |
| "make it premium" | quiet and considered | hairlines, subtle grain, backdrop blur, a soft mesh gradient, low-bounce spring |
| "cleaner" | less noise | remove eyebrows, drop shadows, line clamp, more whitespace |
| "too busy" | too much at once | progressive disclosure, one accent, at most two elevation levels |
| "smooth" | motion quality | 200ms ease-out, crossfade instead of slide, 50ms stagger |
| "feels empty" | no texture or no state | empty state, dot grid, mesh gradient, marquee |
| "it feels flat" | no depth | elevation, scrim, backdrop blur |
| "like a popup" | unclear overlay | drawer, bottom sheet, popover, tooltip, toast or banner |
| "dropdown" (long list) | typeahead | combobox |
| "make it feel fast" | perceived speed | skeleton, optimistic UI |
| "more accessible" | keyboard and errors | focus ring, inline validation, reduced-motion support |
| "fix mobile" | adaptation | bottom sheet, floating nav, single column |
| "more interesting layout" | composition | bento grid, zigzag layout, split layout, full-bleed |

## Reverse lookup

When someone describes behavior instead of naming it:

| Description | Term |
| --- | --- |
| slides in from the side | drawer |
| comes up from the bottom on phones | bottom sheet |
| small box anchored to a button | popover |
| text on hover | tooltip |
| message that disappears by itself | toast |
| bar that stays until the issue is fixed | banner |
| dark layer behind a modal | scrim |
| frosted glass | backdrop blur |
| three dots on a row | kebab menu (vertical) / meatball menu (horizontal) |
| little pill you can remove | chip |
| little label that only shows status | badge |
| type to narrow a dropdown | combobox |
| Cmd+K search | command palette |
| steps in checkout | stepper |
| toggle Day / Week / Month on one chart | segmented control |
| grey blocks while loading | skeleton |
| page with nothing on it yet | empty state |
| everything hidden behind "Advanced" | progressive disclosure |
| heart fills before the server responds | optimistic UI |

## Glossary

Each term has a short definition and a prompt you can adapt.

### 01. Layout

How things are arranged on the page.

**Bento grid** - Cards of different sizes in one grid, usually one or two larger cards standing out. Shows several features without making them all look equally important.
Prompt: "Show the features as a bento grid: one large card for the main feature, three smaller ones around it."

**Masonry** - Equal-width columns where each card keeps its own height, like Pinterest.
Prompt: "Lay out the gallery as a 3-column masonry grid with 16px gaps. Don't crop the images."

**Full-bleed** - An element that stretches to the screen edges with no side margins.
Prompt: "Make the hero image full-bleed but keep the text aligned with the page container."

**Container** - The centered max-width box that stops content stretching too wide.
Prompt: "Put the content in a centered 1200px container with 16px side padding on mobile."

**Split layout** - A section in two halves, usually text on one side and an image on the other.
Prompt: "Use a split layout for sign-up: form on the left, full-height image on the right. On mobile, stack the form first."

**Zigzag layout** - Rows where text and image swap sides each time.
Prompt: "Show these three features in a zigzag layout. On mobile, always put the image above the text."

**Sticky header** - A header that stays at the top while the page scrolls under it. Sidebars, table headers and buy buttons can be sticky too.
Prompt: "Make the header sticky. Once scrolled, give it a solid background and a hairline bottom border."

**Floating nav** - A navigation pill offset from the screen edges, floating above the page instead of spanning it.
Prompt: "Replace the header with a centered floating nav pill, 16px from the top, visible while scrolling."

### 02. Components

The building blocks of an interface.

**Breadcrumbs** - The trail showing where you are, like Home / Projects / Settings.
Prompt: "Add breadcrumbs above the page title. Link every level except the current page."

**Stepper** - A progress indicator for a multi-step flow. On iOS "stepper" also means a plus/minus control, so say "progress stepper" when in doubt.
Prompt: "Split this form into Details, Shipping and Payment with a progress stepper on top."

**Tabs** - A row of labels that switch between sections in the same place.
Prompt: "Split settings into General, Team and Billing tabs, with the active one underlined."

**Segmented control** - Like tabs, but for switching how you view the same content (Day / Week / Month). Few, short options inside one rounded box.
Prompt: "Add a segmented control above the chart to switch between Day, Week and Month."

**Command palette** - A search overlay, usually on Cmd/Ctrl+K, for jumping between pages and triggering actions.
Prompt: "Add a command palette on Cmd+K with pages, recent items and quick actions."

**Combobox** - A dropdown you can type into. The list narrows as you type.
Prompt: "Make the country field a combobox: type to filter, arrow keys to pick."

**Chip** - A small rounded element you can tap, usually to filter or remove a selection.
Prompt: "Add filter chips above the list. Fill the selected ones and add a small x to remove them."

**Badge** - A small label showing status or a count. Looks like a chip but is not clickable.
Prompt: "Add a status badge to each invoice: Paid, Pending or Overdue."

**Kebab menu** - The three vertical dots revealing extra actions. Horizontal dots are a meatball menu.
Prompt: "Move Edit, Duplicate and Delete into a kebab menu at the end of each row."

**Split button** - A button whose main part runs the primary action while a small arrow opens related actions.
Prompt: "Make Publish a split button, with Schedule and Save as draft in the dropdown."

### 03. Overlays

Things that appear on top of the page. Calling them all "popups" is how you get a random one.

**Drawer** - A panel sliding in from the side, good for details without leaving the page.
Prompt: "When I click a row, open its details in a 480px drawer from the right. Keep the table visible behind it."

**Bottom sheet** - A drawer for mobile, sliding up from the bottom and usually dismissed by swiping down.
Prompt: "On mobile, open filters in a bottom sheet with a drag handle. Let people swipe down to close it."

**Popover** - A small panel anchored to the element you clicked.
Prompt: "Open the filters in a popover under the button. Close it on outside click."

**Tooltip** - A short hover label. Never put anything important in it, since phones have no hover.
Prompt: "Add tooltips to the toolbar icon buttons on hover and keyboard focus."

**Toast** - A short message near the edge that disappears by itself.
Prompt: "After saving, show a 'Changes saved' toast at the bottom right with an Undo button."

**Banner** - A full-width bar for something persistent, like a failed payment or an ending trial.
Prompt: "Show a top banner when the trial has 3 days left, with an Upgrade link and a close button."

### 04. Surfaces

How things look up close. This is usually what people mean by "premium".

**Scrim** - A translucent layer between an image and text, or the dimmed background behind a modal.
Prompt: "Add a scrim to the bottom half of the hero, 60% black to transparent, so the white text is readable."

**Backdrop blur** - Blurs what is behind an element for a frosted-glass look. The core of glassmorphism.
Prompt: "Give the nav a backdrop blur over a white background at 70% opacity."

**Mesh gradient** - Several colors blending in soft, uneven shapes instead of one direction.
Prompt: "Use a subtle mesh gradient hero background in light blue, white and a little peach."

**Grain** - Fine noise over a color, gradient or photo. Adds texture and hides banding.
Prompt: "Add subtle grain over the gradient at about 5% opacity."

**Hairline** - A barely-there 1px line that separates things quietly.
Prompt: "Remove the card shadows and use 1px hairline borders at 8% black instead."

**Elevation** - How high something appears to sit. Higher means a bigger, softer shadow.
Prompt: "Use three elevation levels: none for cards, a small one for dropdowns, a large one for modals."

**Dot grid** - Evenly spaced dots that give an empty background texture.
Prompt: "Add a dot grid behind the hero: 1px dots, 24px apart, very light grey."

**Edge fade** - A mask that fades content out at the edges instead of cutting it off.
Prompt: "Fade both sides of the logo row so the logos disappear instead of being cut off."

### 05. Text

Words for the text around the headline, and for when there is too much of it.

**Eyebrow** - A small label above a headline. AI tools over-produce these, so the word is as useful for removing them.
Prompt: "Remove the eyebrows above the section titles. Keep only the one in the hero."

**Subhead** - The sentence or two under a headline that explains it.
Prompt: "Write a subhead for the hero: one sentence, under 20 words, saying what the product does and who it is for."

**Line clamp** - Truncates text after N lines with an ellipsis, keeping cards the same height.
Prompt: "Clamp the card titles to 2 lines and the descriptions to 3."

**Balanced text** - Evens out line lengths in a headline so no word is left alone. In CSS: `text-wrap: balance`.
Prompt: "Use balanced text wrapping on all headlines."

### 06. States

What people see while something loads, is empty, or goes wrong. AI skips these unless you name them.

**Skeleton** - Grey placeholder shapes matching the eventual layout while it loads.
Prompt: "Replace the loading spinner with a skeleton that matches the list layout."

**Empty state** - What shows when there is nothing yet. A good one says what will go here and offers a way to start.
Prompt: "Design an empty state for invoices: a short title, one sentence and a Create invoice button."

**Focus ring** - The outline showing which element the keyboard is on. Some people cannot use the product without it.
Prompt: "Add a visible focus ring to every button, link and input: 2px in the brand color with a 2px gap."

**Inline validation** - Checking a field as people fill it in, with the message next to the field.
Prompt: "Validate each field on blur and show the error directly below it."

**Progressive disclosure** - Showing only what is needed now and hiding the rest until it is needed.
Prompt: "Show the required fields and hide the rest under 'Advanced options'."

**Optimistic UI** - Updating the interface immediately, before the server confirms, and rolling back on failure.
Prompt: "Make the like button optimistic: update the heart and count right away, undo if the request fails."

### 07. Motion

The hardest layer to describe without the right words. "Make it smooth" can mean almost anything.

**Ease-out** - Starts fast, slows at the end. The safe default for things appearing.
Prompt: "Open the dropdown in 200ms with ease-out. No bounce."

**Spring** - Motion that behaves like a physical spring and can overshoot before settling.
Prompt: "Use a spring for the toggle with very little bounce."

**Scroll reveal** - Elements fading and moving in as you scroll to them.
Prompt: "Fade each section in and up 16px on scroll, once only. Disable it for reduced motion."

**Stagger** - A group of items appearing one after another with a small delay.
Prompt: "Stagger the cards in with 50ms between each one."

**Marquee** - A row that loops sideways forever, like customer logos.
Prompt: "Turn the logo row into a slow marquee with edge fades. Pause it on hover."

**Parallax** - Layers moving at different speeds while scrolling, creating depth. Easy to overdo.
Prompt: "Add subtle parallax to the hero: background slower than the text."

**Crossfade** - One element fades out as another fades in, in the same place.
Prompt: "When I switch tabs, crossfade the content in 150ms instead of sliding it."

**Shared element transition** - An element moves between screens while keeping its identity, like a thumbnail growing into a header image.
Prompt: "When I open a project, use a shared element transition so the thumbnail grows into the header image."

## Guardrails

- **One surface treatment and one motion motif per section.** More reads as noise, not polish.
- **Hairline first, shadow last.** Elevation signals hierarchy (card < dropdown < modal), it is not decoration.
- **Never ship an interactive element without a focus ring.**
- **Gate motion behind `prefers-reduced-motion`**: scroll reveal, stagger, marquee, parallax.
- **No eyebrow by default.** It is the most over-generated element in AI UI.
- **Say which overlay you mean.** "Popup" is not a design term.
- **Chip is clickable, badge is not.**
- **Tabs switch sections, segmented control switches the view of one thing.**
- **Drawer is from the side, bottom sheet is mobile and from the bottom.**
- **Toast is transient, banner persists.**
- **If a term would not change the output, drop it.**

## Putting it together

Combine terms in this order: layout, components, surfaces, text, states, motion.

> Build a pricing page in a centered 1200px container. Add a segmented control to switch between monthly and yearly. Use three cards with hairline borders and a badge on the recommended one. No eyebrows. Show a skeleton while prices load, and crossfade them when the period changes.

If you do not know the word for something, take a screenshot and ask "What is this pattern called?", then use that word next time.
