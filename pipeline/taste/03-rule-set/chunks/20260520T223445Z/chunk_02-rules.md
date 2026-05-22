# chunk_02 Concrete Visual Rules

## Rules to keep

1. Use pale neutral backgrounds: off-white, very light gray, or lightly tinted gray-lavender fields.
2. Keep the base UI palette mostly achromatic: white surfaces, black primary text, gray secondary text, pale gray fills.
3. Use saturated color only as a small accent, not as a broad surface system.
4. Reserve accent color for tiny dots, thin outlines, single status marks, small linework, or one focal text line.
5. Do not spread accent color across many buttons, icons, headings, and cards.
6. Use one dominant visual object per composition: a large card, a centered phone screen, a dark capsule, or a compact overlapping card cluster.
7. Leave broad empty space around the dominant object or hero cluster.
8. Use large rounded rectangles for primary surfaces.
9. Use consistent rounded geometry across cards, pills, image tiles, chips, thumbnails, tokens, and controls.
10. Set pills to full-radius capsule shapes.
11. Use circles for small media, status tokens, medallions, or utility controls.
12. Separate white cards from pale backgrounds with broad, low-opacity shadows instead of visible borders.
13. Avoid hard outlines around primary cards.
14. Use hairline dividers only inside cards when a lower row or footer needs separation.
15. Do not use multiple divider lines to explain structure.
16. Use generous internal padding inside every card.
17. Keep content away from rounded card corners.
18. Build hierarchy with size, weight, alignment, spacing, and gray value before adding containers.
19. Use one oversized typographic element as the main visual anchor when the layout has a hero area.
20. Use a clean sans-serif typeface throughout.
21. Avoid decorative type effects, ornamental lettering, and unnecessary font changes.
22. Limit the type system to a few roles: large hero text, small label, card title, muted support text, pill text.
23. Use black or near-black for the primary text.
24. Use medium gray or pale gray for secondary text.
25. Use small uppercase tracked labels above larger values or display text when a compact hierarchy is needed.
26. Pair small labels tightly with their related value text.
27. Increase spacing between separate information groups.
28. Use centered alignment for hero stacks, single focal cards, and compact poster-like content.
29. Shift from centered hero content to left-aligned lower modules when the screen needs both presentation and scannability.
30. Use left alignment for large prose blocks and large multiline card text.
31. Allow natural ragged-right edges on multiline text.
32. Use inline black/gray value changes inside large text blocks when emphasis is needed without adding badges.
33. Keep navigation chrome small, quiet, and subordinate.
34. Do not let top bars compete with the hero text or main card.
35. Use small muted labels in outer margins only as counterweights, not as major headings.
36. Use compact rounded image tiles or circular images as controlled color sources.
37. Keep photographic or pictorial color contained inside media frames.
38. Do not turn imagery into full-bleed backgrounds unless explicitly required.
39. Use overlapping image shapes, such as a rounded rectangle plus a circle, to create a compact hero emblem.
40. Use overlapping cards to create depth when presenting a small cluster.
41. Rotate overlapping cards only slightly and in opposing directions.
42. Make the front card clearly dominant when cards overlap.
43. Keep the rear card partially occluded and lower in visual priority.
44. Use partial offscreen cards or cropped lower modules to imply continuation.
45. Clip horizontal card rows at the viewport edge instead of adding loud carousel controls.
46. Do not add arrows, pagination dots, or navigation markers unless they are visually quiet and required.
47. Use pale ghosted slivers to suggest adjacent panels without creating competing content.
48. For dark modules, use one large matte black rounded capsule against a pale field.
49. Inside dark capsules, use generous padding and leave large uninterrupted black areas.
50. In dark capsules, pair a left typographic stack with a compact abstract graphic tile on the right.
51. Use bright cool accent text or linework on black only in one main area.
52. Use muted colored panels behind brighter linework inside abstract graphics.
53. Keep abstract graphics reduced to grids, dots, lines, paths, and simple geometry.
54. Use tiny thin-line ornament only as a small punctuation mark, never as a filled decorative badge.
55. Keep inactive states pale and low contrast.
56. Use outlined active states when the surrounding UI is very light and reduced.
57. Use small circular endpoint marks or dots as punctuation, not as large action buttons.
58. Use translucent bottom input or control pills only when they remain visually subordinate.
59. Float bottom pills above the bottom edge with side margins and clear breathing room.
60. Keep overall density low, but allow localized medium density inside cards.
61. Concentrate complexity into the main card or cluster rather than distributing many details across the canvas.
62. Alternate large quiet zones with compact content clusters.
63. Use card rows with a small thumbnail on the left, compact text in the middle, and a small endpoint mark on the right.
64. Use soft thumbnail tiles inside larger white cards to create nested structure.
65. Avoid heavy chrome around open text blocks.
66. Let unboxed large text sit directly on the background when it is the main composition.
67. Use a centered muted micro-label as a pause between large text and lower cards when needed.
68. Avoid glossy highlights, bevels, metallic effects, and glass panels.
69. Use soft environmental lighting and shadow only enough to separate layers.
70. Do not make every element equally prominent; shrink, mute, or remove secondary details.

## Numeric / relational constraints

- Use no more than one saturated accent color per composition; a second accent may appear only as a tiny thin-line mark.
- Keep saturated accents below roughly 2–5% of the visible UI area.
- Keep 80–95% of the interface in neutral tones: white, off-white, black, charcoal, and gray.
- Use borders sparingly; when unavoidable, keep them hairline-thin and low contrast.
- Primary cards should use large radii relative to their size; on mobile-scale layouts, use roughly 24–44 px radii for large cards.
- Pills should use a radius equal to half their height.
- Circular tokens and media should remain true circles, not slightly rounded squares.
- Use broad shadows with high blur and low opacity; prefer soft spread over sharp offset.
- Keep shadow opacity low, approximately 5–15%, unless on a dark surface where contrast must remain subtle.
- Card padding should feel large: roughly 8–12% of the card width, or enough that content never approaches the rounded corners.
- Maintain outer side gutters around mobile content of roughly 6–10% of viewport width.
- Use large vertical gaps between hero, status/pill, and card regions.
- Use only 2–3 font weights in a composition.
- Use 3–5 typographic roles total.
- Make the hero/display text at least 3× the size of secondary metadata.
- Make labels much smaller than values; labels should read as support, not titles.
- Use tracked uppercase labels with visible letter spacing, roughly 0.08–0.16em when supported.
- Use relaxed line height for large multiline text; avoid compressed leading.
- Keep card footers compact and clearly lower in hierarchy than the main card headline.
- Use at most one internal divider per card.
- If rotating cards, keep rotation slight: approximately 3–8 degrees.
- When overlapping cards, occlude roughly 15–35% of the rear card.
- When implying continuation, crop only part of the next card; do not reveal a crowded stack.
- Horizontal overflow cards may be clipped by the viewport edge by roughly 15–40% of the next card.
- Keep bottom floating controls inset from the screen edge; do not make them touch the sides or bottom.
- Bottom input/control pills may span most of the width, roughly 70–90%, but must remain low contrast.
- In dark capsule layouts, preserve large unused black regions; avoid filling more than about half the surface with active content.
- In two-column dark modules, make the text side visually larger and the graphic tile compact.
- Keep abstract graphic details thin and sparse; do not turn grids or paths into dense diagrams.
- Use localized medium density inside cards only when the surrounding canvas remains sparse.
- Keep inactive indicators pale; active indicator marks should be small, outlined, or otherwise restrained.

## Prohibited model shortcuts

- Do not convert these rules into a beige luxury fashion default.
- Do not use the words “luxury,” “premium,” “editorial,” “boutique,” “sophisticated,” “elegant,” “tactile,” “lifestyle,” “cinematic,” or “high-end” as style instructions.
- Do not add serif monogram avatars by default.
- Do not invent boutique brand names, fashion-house marks, or initials-based logos.
- Do not default to terracotta, tan, camel, champagne, or beige palettes when a pale neutral system is requested.
- Do not add gold foil, marble, perfume bottles, candles, handbags, jewelry, or runway imagery as shortcuts.
- Do not add lifestyle product copy or travel-concierge wording to explain the design.
- Do not create fake phone frames unless the task explicitly asks for a device mockup.
- Do not add iPhone hardware details, Dynamic Island shapes, or status bars unless required.
- Do not use glassmorphism as a substitute for the observed soft white surfaces.
- Do not add heavy drop shadows, bevels, chrome rims, or glossy highlights.
- Do not use dramatic gradients across every component.
- Do not add dense icon systems, busy tab bars, or app-store-style navigation.
- Do not turn every content region into a boxed module.
- Do not add many accent colors to make the design feel “designed.”
- Do not replace large typography and spacing with decorative illustrations.
- Do not use loud carousel arrows, progress bars, or pagination unless they are explicitly part of the requested UI.
- Do not make the background a stock photo, scenic scene, or product set.
- Do not make all text centered; use centered alignment only for hero/card compositions and switch to left alignment where the notes show scannable modules.
- Do not make all modules edge-to-edge; keep breathing room around cards and objects.

## Source-specific content to discard

- Discard all exact written copy, names, labels, dates, times, numbers, and locations.
- Discard hospitality, concierge, guest, travel, itinerary, booking, scheduling, reservation, and service interpretations.
- Discard event, invitation, attendance, social planning, recap, and gathering interpretations.
- Discard delivery, logistics, tracking, map, route, waypoint, and transportation meanings.
- Discard the literal function of pill labels, chips, status text, and footer rows.
- Discard the specific subjects of photos: people, drinks, buildings, aircraft, food, landscapes, maps, or objects.
- Discard identity or demographic readings from any depicted person.
- Discard exact circular-image content; retain only the visual role of contained media.
- Discard exact thumbnail content; retain only the rule of small rounded visual anchors.
- Discard exact icon meanings, including plus, microphone, dismissal, status, and utility icons.
- Discard exact hardware details, phone model, camera cutout, status bar, and home indicator.
- Discard exact color names from individual screens; retain the relational system of neutral base plus tiny accent.
- Discard exact counts of carousel dots, cards, chips, and rows.
- Discard the literal map-like thumbnail or abstract path meaning; retain only reduced geometric linework.
- Discard product category assumptions and workflow assumptions.
