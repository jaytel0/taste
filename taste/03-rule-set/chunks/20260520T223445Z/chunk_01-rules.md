# chunk_01 Concrete Visual Rules

## Rules to keep

1. Use a near-white or very pale gray background as the base canvas.
2. Place white rounded surfaces on that pale base with only slight tonal separation.
3. Use broad, low-opacity, high-blur shadows to separate white surfaces from the background.
4. Avoid heavy outlines around primary cards, pills, and panels.
5. Use hairline dividers only when a zone needs structure; keep them pale gray and low contrast.
6. Do not box every row or section inside its own bordered panel.
7. Use large corner radii on primary cards and canvases.
8. Use fully rounded pill geometry for chips, capsules, search fields, docks, and active indicators.
9. Repeat the same radius language across cards, pills, chips, dots, circular controls, and small glyph containers.
10. Keep the visible module count low; allow each module to occupy clear space.
11. Use generous internal padding inside every card, pill, dock, and row group.
12. Separate major vertical zones with blank space before adding dividers.
13. Concentrate detail in one compact region and keep surrounding areas sparse.
14. Build hierarchy first through size, spacing, weight, tone, alignment, and shadow.
15. Reserve saturated color for one main UI accent per screen.
16. Keep core UI chrome grayscale: white, off-white, pale gray, mid gray, charcoal, and black.
17. Let small illustrations, avatars, or image marks carry color instead of coloring the full UI shell.
18. If using a selected pill, pair saturated foreground text or icon color with a pale tint fill from the same hue family.
19. If using an active navigation state, show it with heavier black text plus a thick rounded underline or a thin accent ring.
20. Keep inactive navigation labels gray and lighter in weight.
21. Use outline accents for small active markers when the rest of the layout is sparse.
22. Avoid spreading accent color across many buttons, icons, headings, and backgrounds.
23. If two accent colors are present, separate them by vertical tier or module so they do not compete.
24. Use a clean sans-serif type family only.
25. Use no decorative display faces, script faces, or serif branding treatments.
26. Limit type hierarchy to a few sizes and weights.
27. Use black or near-black for primary text.
28. Use muted gray for secondary labels, captions, metadata, helper text, and inactive states.
29. Use large type or oversized numerals as the dominant visual mass when the screen has one main value or message.
30. Keep secondary type small, gray, and close to its related primary line.
31. Use uppercase letter-spaced labels only as small section markers, not as dominant headings.
32. Use sentence-like large text inside compact modules when the module has only one or two rows.
33. Treat inline emphasis as a tinted rounded pill embedded in the text line.
34. Keep inline emphasis lower in saturation than the main accent control.
35. Align related content to a consistent left axis within cards, rows, and controls.
36. For centered compositions, keep most elements on a single vertical spine.
37. Do not mix centered and left-aligned structures randomly; assign each zone a clear alignment logic.
38. Use a centered hero module above a flatter left-aligned list when both focus and scanning are needed.
39. Build list rows with a consistent icon gutter, text start, divider inset, and trailing control position.
40. Let list dividers begin after the icon column instead of spanning the full width.
41. Keep trailing controls pale, circular, and visually secondary.
42. Use repeated icon-over-label groups only when they are evenly spaced and share the same vertical structure.
43. Keep monochrome utility glyphs subordinate to text and cards.
44. Match icon stroke weight to the nearby text weight.
45. Use thin, crisp glyph strokes for plus signs, chevrons, carets, and small icons.
46. Use one small high-contrast mark, such as a black caret, to create focus instead of increasing contrast everywhere.
47. Use a single large rounded card or pill as the primary top-level surface when the screen needs one main focal area.
48. Inside a hero card, use either balanced side stacks around a dominant center mark or a clear text-side/image-side split.
49. Do not place saturated UI color inside every list row.
50. Do not use gradient backgrounds, glass effects, glossy panels, or hard directional lighting on UI surfaces.
51. Keep UI surfaces matte; if glossy 3D objects appear, confine them to small focal illustrations or badges.
52. Allow a small overlap or slight rotation in one card stack only if the rest of the layout remains orderly.
53. Use partial occlusion sparingly, such as a lower card peeking behind a bottom dock.
54. Use bottom navigation as simple evenly spaced circular marks or subdued glyphs when it is present.
55. Keep bottom docks pale, rounded, and minimally detailed.
56. Anchor long horizontal cards with left text and a far-right capsule, glyph, or control.
57. Use a two-row card structure with one faint divider when the module contains two related actions or statements.
58. Keep large empty areas empty; do not fill them with filler copy, extra icons, badges, or decoration.
59. When presenting a UI mockup on a larger field, center the UI surface and give it large exterior whitespace.
60. Do not add a hardware phone frame unless the request specifically asks for device hardware.

## Numeric / relational constraints

- Use a palette dominated by white, near-white, pale gray, mid gray, charcoal, and black.
- Limit saturated UI accents to one main color per screen; if a second accent exists, keep it in a different tier and smaller than the first.
- Keep saturated accent area small relative to the whole composition: a ring, capsule, chip, underline, or tiny glyph, not a full-screen field.
- Use accent color as punctuation; grayscale should cover most visible UI chrome.
- Use no more than one or two colored illustration/image moments per main module.
- Set borders to either absent or hairline-thin; never use thick card outlines.
- Use hairline dividers at low contrast, lighter than secondary text.
- Use shadows with large blur and low opacity; the shadow should separate layers without forming a dark edge.
- Keep shadow offset subtle compared with blur radius.
- Make card radii visibly large relative to card height; make pills fully rounded.
- Keep inner padding large enough that text and icons never touch the perceived shadow or rounded corners.
- Use one primary focal module per screen or section; secondary modules must be flatter, smaller, or lower contrast.
- Keep overall density low; place dense details in one local cluster rather than throughout the canvas.
- Use one dominant typographic scale per focal area, with secondary text clearly smaller and grayer.
- Limit typography to one sans-serif family and roughly two or three weights.
- Make primary text at least clearly darker than secondary text; do not rely on color hue for text hierarchy.
- Keep navigation and utility icons smaller or lighter than primary content.
- Maintain consistent row height and equal spacing in repeated lists.
- Keep list divider insets consistent across rows.
- Give exterior whitespace around centered modules more area than the module’s internal gutters.
- Use blank vertical gaps between major zones at least as visually strong as any divider.
- In a horizontal card, keep the right-side control smaller than the left text mass unless it is the only accent.
- In a centered spine layout, keep off-axis elements rare and small.
- In a two-zone layout, make the hero card visually roomier than the list beneath it.
- Use pale tint fills for selected chips; keep tint saturation lower than foreground accent text.
- Use active underlines thick enough to read as rounded capsules, not hairlines.
- Use accent rings thin enough to remain punctuation, not filled badges.
- Keep bottom navigation marks evenly spaced and visually equal except for the active marker.
- Use 3D or rendered objects at meaningful size only when surrounded by mostly neutral UI; do not scatter tiny rendered scraps everywhere.
- Avoid edge-to-edge cards unless the design brief asks for dense utility; these sources favor inset modules with air around them.

## Prohibited model shortcuts

- Do not use a beige luxury fashion default.
- Do not add serif monograms, serif wordmarks, or crest-like avatars.
- Do not invent boutique brand naming or fashion-house copy.
- Do not default to terracotta, cream, and brown as the palette.
- Do not add lifestyle product copy, aspirational taglines, or marketing prose.
- Do not add a fake phone frame unless the request explicitly asks for hardware presentation.
- Do not use “premium,” “luxury,” “editorial,” “tactile,” “sophisticated,” “elegant,” “boutique,” “fashion,” “lifestyle,” “atmospheric,” “cinematic,” “gallery-like,” “high-end,” “warm,” “tasteful,” “beautiful,” “elevated,” “object-like,” or “refined” as generation instructions.
- Do not replace the observed UI rules with generic minimalist branding.
- Do not add glassmorphism, translucent neon panels, lens blur, or frosted backgrounds.
- Do not add dramatic cast shadows, spotlight lighting, or dark vignette backgrounds.
- Do not use colorful gradients as the main surface treatment.
- Do not add multiple accent colors across every component.
- Do not turn every row into a filled rounded rectangle.
- Do not add dense dashboard widgets, charts, notifications, or metrics unless requested.
- Do not insert stock-photo hero imagery as the main layout device.
- Do not make the accent a large filled button by default.
- Do not use ornamental icons or illustrative flourishes in the chrome.
- Do not use skeuomorphic leather, metal, paper texture, cloth texture, or marble texture.
- Do not add decorative background blobs, sparkles, stickers, or confetti.
- Do not treat the mobile status bar, notch, or device model as part of the style.

## Source-specific content to discard

- Discard all specific app categories implied by the notes: travel, lodging, hospitality, booking, concierge, scheduling, messaging, sports, search, notes, automation, productivity, and people-management.
- Discard all visible names, dates, times, month names, numbers, scores, counts, records, and metadata.
- Discard the literal meanings of selected days, schedule rows, message bubbles, search suggestions, segmented controls, and bottom navigation items.
- Discard the exact text strings, including headings, labels, section names, and words such as “NEW.”
- Discard the specific subject matter of icons and 3D objects, including house, balloon, bell, calendar, emblems, and badges.
- Discard the functional meaning of chevrons, carets, plus signs, close buttons, dropdowns, and trailing glyphs.
- Discard the identities, demographics, clothing, and context of people shown in circular images or avatars.
- Discard exact brand or team associations from colored emblems.
- Discard exact accent hues as brand rules; keep only the rule that accent color is small and controlled.
- Discard the exact number of rows, tokens, dots, avatars, segments, or navigation items.
- Discard the phone model, operating-system status bar, notch, signal icons, battery icons, and hardware frame.
- Discard any interpretation that placeholder bars are literal loading skeletons.
- Discard the specific workflow implied by two-row cards, lower-right capsules, top pills, docks, or list rows.
- Discard product-domain copy and scenario assumptions; retain only layout, spacing, typography, color placement, radius, shadows, dividers, and alignment.
