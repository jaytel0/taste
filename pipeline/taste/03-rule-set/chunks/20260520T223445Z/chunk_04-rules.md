# chunk_04 Concrete Visual Rules

## Rules to keep

1. Use large rounded rectangles as the primary surface shape across cards, panels, pills, chips, and controls.
2. Set all nested rounded forms to the same radius family; do not mix sharp rectangles with soft containers.
3. Use white or near-white surfaces on pale backgrounds, and charcoal surfaces on near-black backgrounds.
4. Separate white-on-white surfaces with a thin pale-gray stroke and a broad low-opacity shadow.
5. Separate dark surfaces with narrow tonal steps: black field, charcoal panel, slightly lighter active surface.
6. Avoid hard black borders around cards and panels.
7. Avoid heavy drop shadows with visible hard edges.
8. Use diffuse shadows only to show shallow layering between surfaces.
9. Use generous internal padding inside every large rounded surface.
10. Keep panel contents away from edges; do not crowd text, icons, or chips against container borders.
11. Use one dominant container or one dominant foreground card per composition.
12. Avoid filling the canvas with many equally weighted cards.
13. Use overlap between surfaces to show depth; allow one floating card to partially cover a parent container.
14. Offset overlapping cards slightly rather than centering every layer on the same axis.
15. Use a small tab or notch when a lower callout must visually connect to an upper surface.
16. Use one strong left alignment rail for text-heavy layouts.
17. Use a separate right alignment rail for small glyphs such as checkmarks, chevrons, close marks, or circular tokens.
18. Keep right-side glyphs sparse; do not turn them into a full icon column unless the layout is explicitly icon-led.
19. In list panels, group each item as a primary line plus a secondary line.
20. Set row-to-row spacing larger than the spacing between a primary and secondary line.
21. Do not separate every row with dividers.
22. Use at most one divider when a panel has a major lower section or footer row.
23. Use whitespace and alignment as the main grouping tools before adding lines or fills.
24. Use large list rows with enough height for the icon-label pair to breathe.
25. Use a strict icon gutter and a strict label column when rows include icons.
26. Use monoline icons with consistent stroke weight.
27. Match icon stroke weight optically to the weight of nearby text.
28. Keep icons black, off-white, or gray unless they are part of the single accent system.
29. Use pale gray fills for selected states in neutral interfaces.
30. Mark selected rows with a rounded inset capsule instead of a colored full-row slab.
31. Mark dark-mode selection with a slightly lighter dark pill, not with saturated color.
32. Reserve the brightest value in dark layouts for one small circular token or glyph container.
33. Use off-white text on dark backgrounds; reserve pure white for the strongest small accent.
34. Use near-black text for primary content on light backgrounds.
35. Use gray or reduced-opacity text for secondary content; do not shrink secondary text until it becomes illegible.
36. Limit utility typography to a small set of sizes and weights.
37. Use plain sans-serif type for controls, lists, chips, labels, and menus.
38. Use serif type only as a large primary reading block or a large typographic card, not as a default system font.
39. Place a large serif text block directly on the background when it is the main reading surface.
40. Use open leading and visible paragraph gaps for large text blocks.
41. Avoid decorative type effects such as outlines, gradients, warped text, or shadowed lettering.
42. Use oversized low-contrast background text only as a back layer, and let foreground cards partially cover it.
43. Set background text to very low contrast so it does not compete with foreground content.
44. Use large foreground type to establish hierarchy instead of adding badges, labels, or extra chrome.
45. Use one saturated accent hue maximum.
46. Concentrate the saturated hue into one large rounded surface when color is the main focal event.
47. Repeat the accent hue once as a small nearby cue if the accent surface needs visual connection.
48. Do not scatter the accent hue across many unrelated icons, chips, links, and badges.
49. Inside a saturated color surface, use white primary text and lower-opacity white secondary text.
50. Use small inverse-color pills or badges inside a colored card only when they sit clearly within the card’s padding system.
51. Use pale gray chips for low-emphasis controls.
52. Use translucent or softly filled bottom controls on gradient mobile layouts.
53. Keep top chrome minimal: small glyphs only, no heavy navigation bar unless required.
54. Anchor mobile layouts with one low, wide rounded control surface near the bottom.
55. Keep bottom bars visually subordinate to the main typographic or card composition.
56. In collage layouts, arrange three large rounded cards in a staggered left-right-left or right-left-right cascade.
57. Allow slight overlap between collage cards, but keep enough visible gap to distinguish each surface.
58. Balance an asymmetric text block with one blank rounded rectangle or quiet geometric surface.
59. Use a subtle blurred gradient only as the canvas background, not as a card fill.
60. Keep foreground UI surfaces neutral when the background uses blush, lavender, gray, or cream tones.
61. Let small embedded images act as minor color marks; do not turn them into a full image-led layout.
62. Avoid glossy bevels, texture overlays, dramatic lighting, and skeuomorphic material effects.
63. Crop large surfaces at the frame edge when showing an interface fragment; do not force every panel to be fully visible.
64. Keep density low-to-medium: few elements, large objects, visible empty areas.
65. Use short labels in sparse list layouts to preserve a clear vertical rhythm.
66. Avoid dense dashboards, tables, stacked toolbars, or multi-panel control rooms.
67. Use circular controls as satellite forms around a pill or bottom surface when they need separation.
68. Use hairline dividers only in pale gray or dark tonal equivalents.
69. Keep all surface fills matte and flat.
70. Do not rely on domain-specific icons, product metaphors, or brand symbols to create the visual system.

## Numeric / relational constraints

- Use **one accent hue maximum** per screen or component.
- If an accent hue appears, allocate most of it to **one large surface**, not many small elements.
- Use **thin borders only**: hairline strokes around 1px or visually equivalent.
- Keep borders **low contrast** against the adjacent surface.
- Use shadows with **large blur, low opacity, and minimal hard offset**.
- Do not use shadows that are darker or sharper than the border they accompany.
- Use corner radii large enough that cards read as soft slabs; pills should have radius near **half their height**.
- Keep radius relationships consistent: large panels > cards > chips, but all should belong to the same rounded system.
- Set internal padding on cards and panels to feel generous relative to text size; avoid tight 8px utility padding on large surfaces.
- Make row-to-row gaps at least **2×** the line gap inside a two-line row.
- Use no more than **one structural divider** inside a sparse panel.
- Use no more than **two or three type weights** in a single composition.
- Keep secondary text at a readable size; reduce contrast before reducing size.
- Use primary text as near-black on light surfaces and off-white on dark surfaces.
- Use gray secondary text around a visibly lower contrast level than primary text.
- In dark layouts, reserve pure white for one small focal element; use off-white for regular text.
- Keep background gradients low saturation and low contrast.
- Keep saturated color out of gradients unless the source specifically requires a single colored callout.
- Allow collage cards to overlap by a small portion of their height or width; do not stack them so much that content becomes hidden.
- Preserve visible background space around floating cards; do not pack cards edge-to-edge.
- Bottom controls should sit detached from the screen edge with visible margin below or around them.
- Icon stroke, text weight, and glyph size should appear optically matched.
- Use large row heights for icon-label menus; avoid compressed 32px desktop-menu rhythm.
- Use localized density: top field sparse, middle or card area structured, bottom control compact.

## Prohibited model shortcuts

- Do not translate these rules into a beige luxury fashion default.
- Do not add serif monogram avatars, crest logos, or boutique-style brand marks.
- Do not default to terracotta, tan, cream, and sepia palettes unless explicitly requested.
- Do not invent lifestyle product copy, wellness claims, concierge language, or personal assistant framing.
- Do not use stock fashion photography, perfume-bottle staging, jewelry props, or hotel-lobby cues as a substitute for the UI rules.
- Do not add a fake phone frame unless the prompt asks for a device mockup.
- Do not add decorative sparkles, AI stars, robot icons, or “magic” glyphs.
- Do not create a dense SaaS dashboard with charts, sidebars, tables, and badges.
- Do not use Material-style heavy dividers between every row.
- Do not use colorful pill soup, multi-color status tags, or rainbow icon systems.
- Do not use neumorphic raised blobs or deep inset shadows.
- Do not use glossy glass cards with strong refraction or lens effects.
- Do not add gradients to every surface.
- Do not use large hero photography as the main visual move unless specifically requested.
- Do not replace the rules with vague labels such as luxury, premium, editorial, tactile, sophisticated, elegant, boutique, fashion, lifestyle, atmospheric, cinematic, gallery-like, high-end, tasteful, beautiful, elevated, object-like, or refined.
- Do not make every element equally prominent.
- Do not add explanatory labels, badges, or helper text to force hierarchy.
- Do not use saturated color for selection states in otherwise monochrome interfaces.
- Do not turn sparse layouts into generic minimal landing pages with marketing headlines.
- Do not use serif typography everywhere just because one source contains a large serif text block.

## Source-specific content to discard

- Discard the exact written copy from all screens.
- Discard names, greetings, dates, weekdays, placeholders, and assistant-like phrasing.
- Discard model names, product names, option names, and any AI-specific wording.
- Discard the programming-language labels from the dark list.
- Discard the literal meaning of checkmarks, chevrons, arrows, plus signs, microphones, close icons, and tabs.
- Discard the specific menu item order and count.
- Discard the functional interpretation of menus, selectors, command palettes, sidebars, toolbars, or chat inputs.
- Discard the photo subject, clothing, plants, interior setting, and thumbnail contents.
- Discard status bar time, signal, battery, home indicator, and operating-system details.
- Discard any workflow reading tied to assistants, tools, research, writing, coding, planning, reminders, journaling, productivity, onboarding, announcements, or personal profiles.
- Discard the exact blue hue as a brand requirement; keep only the rule of one concentrated accent hue.
- Discard the exact pastel colors as fixed brand colors; keep only the rule of a low-saturation blurred background with neutral foreground surfaces.
- Discard the exact crop or screenshot source; keep only the rule that cropped oversized surfaces may extend beyond the frame.
- Discard any assumption that these visuals belong to a specific app category, platform, brand, or product scenario.
