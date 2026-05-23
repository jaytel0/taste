# Taste Rule Set

## 1. Purpose

This is a concrete visual production rule set, not a mood board. It defines visible choices for typography, color, surfaces, spacing, density, components, and content handling so generated designs remain domain-agnostic and do not rely on vague taste terms or stereotype content.

## 2. Non-negotiable defaults

Unless the user explicitly asks otherwise:

1. Use a pale neutral base canvas: near-white, off-white, or very pale gray.
2. Place white or near-white rounded surfaces on that base with slight tonal separation.
3. Use one primary focal mass per screen: one large card, one centered slab, one dark capsule, one large text block, or one compact card cluster.
4. Keep the module count low. Do not fill the canvas with many equal cards.
5. Keep most UI chrome grayscale: white, off-white, pale gray, mid gray, charcoal, and black.
6. Use one saturated accent hue maximum per screen.
7. Keep saturated accent area small by default: dots, rings, chips, thin linework, a short text line, or one contained control.
8. Use broad low-opacity shadows with large blur and minimal offset.
9. Avoid heavy outlines. Use hairline strokes only when structure cannot be shown with spacing, tone, or shadow.
10. Use large corner radii on cards, panels, image crops, and large controls.
11. Use fully rounded pills for chips, filters, search fields, bottom docks, and active markers.
12. Use a single plain sans-serif type family for almost all UI text.
13. Use only two or three type weights in one composition.
14. Build hierarchy through size, weight, spacing, tone, alignment, and shadow before adding badges, color, borders, or extra icons.
15. Use near-black primary text on pale surfaces and off-white text on dark surfaces.
16. Use muted gray for secondary labels, captions, helper text, metadata, inactive states, and quiet controls.
17. Concentrate detail in one local area and leave surrounding zones sparse.
18. Use generous internal padding inside every card, pill, row group, dock, and panel.
19. Do not add fake device hardware unless the user specifically requests a device mockup.
20. Do not let invented content, brand names, avatars, product categories, or marketing copy carry the look; the look must come from structure, spacing, type, color placement, radius, and layering.

## 3. Typography rules

1. Default to one neutral sans-serif family similar in behavior to Inter, SF Pro, Helvetica Neue, Arial, or a comparable geometric/grotesk sans.
2. Do not switch fonts to create personality. Keep controls, cards, lists, labels, chips, menus, and navigation in the same sans-serif family.
3. Use two or three weights only:
   - Regular for secondary text and quiet labels.
   - Medium for normal primary text.
   - Semibold or bold for the main headline, selected navigation item, or key value.
4. Use three to five type roles maximum:
   - Hero/display text.
   - Primary card or row title.
   - Secondary support text.
   - Small label or eyebrow.
   - Pill/chip/control text.
5. Make the main hero text at least 2× the visual size of support text. In hero-heavy screens, 3× is acceptable.
6. On mobile-scale layouts, use approximate ranges:
   - Small labels: 10–12 px.
   - Secondary text: 12–14 px.
   - Primary row/card text: 15–18 px.
   - Section/card titles: 18–24 px.
   - Hero text or oversized numerals: 40–96 px depending on available space.
7. Keep large type relaxed. Do not compress leading. Large multiline text should have enough line height to avoid a stacked, cramped block.
8. Keep short labels close to the value or object they describe. Increase spacing between unrelated groups instead.
9. Use uppercase tracked labels only as small section markers or eyebrows. Letter spacing should be visible, roughly 0.08–0.16em when supported.
10. Do not make uppercase labels the dominant headline unless the user specifically asks for that treatment.
11. Use primary text in near-black on light surfaces. Use secondary text in muted gray. Do not use hue as the main text hierarchy.
12. Use off-white primary text on dark surfaces. Reserve pure white for one small focal token, active glyph, or highest-contrast mark.
13. Avoid dense paragraphs. Prefer short text clusters, single-line titles, compact two-line row structures, and large isolated phrases.
14. If a screen has one main value, phrase, or number, let that type become the largest visual mass instead of adding more decoration.
15. For lists, pair each row’s primary line with one smaller, grayer secondary line. Row-to-row spacing must be larger than the gap between those two lines.
16. Align related text to a consistent left rail inside cards, panels, lists, and horizontal controls.
17. Center text only inside hero stacks, single-card poster-like compositions, or compact focal modules. Do not center every list and control by default.
18. Do not use serif type for default app chrome, controls, navigation, card titles, avatars, initials, or brand-like names.
19. Serif type is allowed only as a bounded exception: one large reading block or one large typographic card when the user requests it or when the composition is explicitly about a text passage. Even then, keep all supporting UI in sans-serif.
20. Do not use decorative lettering, script faces, outlined text, warped text, gradient text, shadowed text, or ornamental wordmarks.

## 4. Color rules

1. Default palette:
   - Base canvas: #FAFAF8, #F7F7F5, #F4F4F2, or #F1F2F0.
   - Primary surfaces: #FFFFFF or #FCFCFA.
   - Secondary pale panels: #F2F3F1, #EEEEEC, or #E9EAE7.
   - Dividers/strokes: #E6E6E3 to #DCDCD8.
   - Primary text: #0E0E0E to #1A1A1A.
   - Secondary text: #737373 to #8A8A86.
2. Keep 80–95% of the visible interface in neutral tones.
3. Use one saturated accent hue maximum per composition.
4. Keep saturated accent area under roughly 2–5% of the visible UI area by default.
5. Use accent color as punctuation:
   - A dot.
   - A thin ring.
   - A small line or path.
   - A selected chip foreground.
   - A compact capsule.
   - A short emphasized text fragment.
   - A small active indicator.
6. Do not apply accent color simultaneously to headings, icons, borders, chips, buttons, background panels, and navigation.
7. If a second accent appears, it must be tiny and clearly secondary: a micro-dot, a short stroke, a small endpoint mark, or a minor line segment.
8. If two accent colors exist, separate them by module or vertical tier. Do not let them compete in the same control group.
9. Selected chips in neutral interfaces should use a pale tint fill from the accent family with darker accent text or icon. Do not use saturated full-chip fills by default.
10. Active navigation should be shown through near-black text weight plus a rounded underline, small ring, or quiet filled marker. Inactive navigation should remain gray and lighter.
11. Do not default to beige, tan, brown, sepia, camel, champagne, or terracotta as the palette or accent family.
12. Do not use colorful gradients as the main UI system.
13. A low-saturation blurred gradient may be used only as the outer canvas background; foreground UI surfaces must remain neutral and flat.
14. A single full-screen saturated background is allowed only as a bounded exception:
   - It must be flat and full-bleed.
   - Use white or off-white foreground text.
   - Do not add decorative overlays, patterns, images, or gradients.
   - Keep one primary focal mass.
15. Dark layouts must use narrow tonal steps:
   - Base: near-black.
   - Main surface: charcoal.
   - Active surface: slightly lighter charcoal.
   - Text: off-white and gray.
16. In dark layouts, mark selection with a slightly lighter dark pill or panel, not with saturated color unless the user explicitly requests a colored state.
17. In dark layouts, reserve the brightest white for one small glyph container, dot, token, or control.
18. Let small images, thumbnails, or circular media carry contained color. Do not let their colors become the UI palette.
19. Do not use stock photos, scenic backgrounds, product setups, or full-bleed imagery as the main color source unless the user requests image-led output.

## 5. Surface, shadow, and border rules

1. Use matte flat fills. Surfaces should not appear glossy, glassy, metallic, wet, reflective, or beveled.
2. Primary surfaces should be rounded slabs: large cards, panels, capsules, docks, or centered UI slabs.
3. Use consistent radius language:
   - Large mobile cards: roughly 24–44 px radius.
   - Small cards and tiles: visibly rounded, typically 16–28 px.
   - Pills/capsules: radius equal to half their height.
   - Circular controls and media: true circles.
4. Do not mix sharp rectangles with pill controls in the same system.
5. Separate white-on-white layers through slight fill-value changes, whitespace, and broad diffuse shadows.
6. Use shadows with blur larger than offset. The shadow should separate layers without forming a dark edge.
7. Shadow opacity should remain low, roughly 5–15% on light surfaces.
8. Use minimal shadow offset. Avoid strong directional casting.
9. Do not use hard black drop shadows, deep inset shadows, neumorphic blobs, dramatic cast shadows, or spotlight effects.
10. Use borders sparingly. If needed, use a 1 px or hairline stroke in pale gray or the dark-mode tonal equivalent.
11. Borders must be lower contrast than secondary text.
12. Do not put thick outlines around primary cards, panels, chips, or pills.
13. Do not box every row, section, and control. Use spacing and alignment first.
14. Use at most one internal divider in a sparse card or panel.
15. Dividers should be hairline-thin, pale, and inset to align with content columns when used in lists.
16. Do not run list dividers full width if there is an icon or thumbnail gutter; start the divider after the visual gutter.
17. Use nesting for depth:
   - White chip inside pale-gray panel.
   - Raised white card on pale field.
   - Bright small graphic inside dark capsule.
   - Floating card partially covering a parent surface.
18. When a floating card overlaps another surface, offset it slightly and keep the shadow soft.
19. Use one strong raised surface per screen. Secondary modules should be flatter, smaller, or lower contrast.
20. Large pale containers must stay simple. Do not fill them with controls just because space exists.
21. Dark capsules should be large, matte, rounded, and padded. Preserve visible unused dark area inside them.
22. If a saturated color surface is the main focal event, make it one contained rounded card or capsule and repeat that hue at most once as a small nearby cue.
23. Do not use glassmorphism, frosted panels, strong refraction, glossy highlights, chrome rims, metallic edges, leather texture, paper texture, cloth texture, marble texture, or skeuomorphic material effects.

## 6. Layout, spacing, and density rules

1. Build every composition around one dominant focal mass.
2. Acceptable focal masses include:
   - A large rounded card.
   - A centered mobile-like slab.
   - A large typographic block.
   - A compact overlapping card stack.
   - A dark capsule.
   - A circular image constellation.
   - A single saturated rounded surface.
3. Leave broad empty space around the focal mass.
4. Do not distribute equal visual weight across the entire canvas.
5. Keep overall density low to medium. Place complexity inside one local cluster, not everywhere.
6. Use large vertical gaps between major zones. These gaps should be more visually important than dividers.
7. Use tighter spacing within a related group: label plus value, icon plus text, title plus subtitle.
8. Use generous card and panel padding. On mobile-scale cards, internal padding should be roughly 8–12% of card width or large enough that content never approaches rounded corners.
9. Maintain outer side gutters on mobile-scale layouts of roughly 6–10% of viewport width.
10. Keep inset cards and panels away from screen edges unless the user asks for dense utility or edge-to-edge treatment.
11. For presentation layouts, center the UI surface on a large neutral canvas and give it more exterior whitespace than internal gutter space.
12. Do not add hardware frames, camera cutouts, bezels, ports, status bars, or home indicators unless requested.
13. Use a clear alignment rule per zone:
   - Centered for hero stacks or single focal cards.
   - Left-aligned for lists, prose blocks, menus, and scannable support modules.
   - Consistent right rail for trailing glyphs, checkmarks, close marks, and circular tokens.
14. Do not randomly mix centered and left-aligned content inside one zone.
15. A strong pattern is: centered hero module above flatter left-aligned support rows.
16. If using a hero card plus list beneath it, make the hero card roomier and visually stronger; the list must be quieter.
17. In list panels, keep a strict icon/thumbnail gutter, strict text start column, and strict trailing-control column.
18. Row-to-row gaps should be at least 2× the gap between a row’s primary and secondary line.
19. Do not separate every row with a divider.
20. Horizontal card rows may imply continuation by clipping the next card at the viewport edge by roughly 15–40%.
21. Do not add loud carousel arrows, large pagination dots, or heavy progress controls unless requested.
22. Overlap and rotation are allowed only in one compact focal cluster:
   - Rotation: roughly 3–8 degrees.
   - Rear card occlusion: roughly 15–35%.
   - Front card must remain dominant.
23. Do not scatter tilted cards across the canvas.
24. Cropped oversized panels may extend beyond the frame when showing an interface fragment, but the crop must feel intentional and not hide key structure.
25. On wider canvases, do not turn the design into a generic equal-card grid. Preserve one focal area and one or two support zones.
26. Detached annotations or tiny marks may balance negative space, but they must remain small and must not become a second interface system.
27. Bottom controls should float above the bottom edge with visible side and bottom margin.
28. Top chrome should be minimal: small glyphs, compact labels, or quiet controls only.

## 7. Detail and component treatment

1. Icons must be simple monoline glyphs with consistent stroke weight.
2. Match icon stroke optically to nearby text weight.
3. Keep icons black, gray, off-white, or part of the single accent system.
4. Do not use ornamental icon sets or icon clusters to create visual interest.
5. Use a few icons only. Text, spacing, and surface hierarchy should do most of the work.
6. Chips and pills must be fully rounded.
7. Low-emphasis chips should use pale gray fills and gray or near-black text.
8. Selected chips should use pale tint fill plus stronger text/icon color from the same hue family.
9. Do not use saturated color for every chip in a group.
10. Active indicators should be small and contained:
    - Rounded underline.
    - Thin ring.
    - Small dot.
    - Subtle filled pill.
    - Slightly darker text weight.
11. Inactive states must be pale, gray, and visually subordinate.
12. Primary cards should have large radius, generous padding, and little internal chrome.
13. Long horizontal cards should use left text mass and a far-right small capsule, glyph, image, or control.
14. Two-row cards may use one faint divider when the lower row is structurally different.
15. Do not place saturated UI color inside every list row.
16. Data/list rows should use:
    - Optional small left icon or thumbnail.
    - Primary line.
    - Secondary line.
    - Optional trailing circular mark, chevron, or endpoint token.
17. Trailing controls should be pale, circular, small, and secondary unless they are the single black anchor control.
18. Use circular controls as satellites around a pill or bottom surface only when they need clear separation.
19. Bottom navigation should be simple, evenly spaced, and low contrast.
20. Bottom docks should be pale, rounded, inset, and minimally detailed.
21. Active bottom-navigation state should be the only item with stronger weight, a small rounded marker, or a subtle ring.
22. Search fields and input bars should be pill-shaped, pale, and visually quieter than the main focal card.
23. Translucent bottom input/control pills are allowed only if they remain subordinate and do not create glass-like effects.
24. Media thumbnails should be small rounded rectangles or true circles.
25. Photographic color must remain contained inside the media frame.
26. Do not use full-bleed photos as the default composition device.
27. Avoid faces, portraits, and avatar clusters as default decoration.
28. If circular media are used, keep them in a controlled cluster and vary size only within the same circular language.
29. Abstract graphics, when needed, should be reduced to simple geometry: dots, lines, paths, grids, circles, and rounded rectangles.
30. Abstract graphics must stay sparse and contained, especially inside dark capsules or small tiles.
31. A single black circular control or dark capsule may act as a strong visual stop, but do not repeat strong black controls throughout the screen.
32. Inline emphasis inside text may be a small tinted rounded pill, but it must be lower in saturation than any main accent control.
33. Do not add decorative background blobs, sparkles, stickers, confetti, AI stars, robot marks, or magic glyphs.
34. Do not add charts, maps, feeds, metrics, notifications, toolbars, sidebars, or tables unless the user explicitly asks for those functions.

## 8. Content neutrality rules

1. Use the user’s provided content and domain first.
2. If content is missing, use neutral structural placeholders such as “Title,” “Label,” “Detail,” “Item,” “Status,” or short generic phrases.
3. Do not invent brand names, product names, personal names, initials, taglines, slogans, campaigns, or app identities to make the design work.
4. Do not use monogram avatars, crest-like marks, initials in circles, or fake brand seals as default identity devices.
5. Do not use content categories as visual shortcuts. The design must still work with finance, tools, education, logistics, health, notes, media, operations, or any other neutral domain.
6. Do not choose clothing, hotel, jewelry, perfume, candles, home goods, travel scenes, cafés, interiors, or staged objects as automatic content.
7. Do not use aspirational or sales-like copy when the user has not asked for marketing.
8. Do not add dates, times, ratings, names, counts, locations, or metadata unless the user asks for them or the requested UI needs them.
9. Do not make avatars, portraits, demographics, or people imagery part of the default look.
10. If a row needs a thumbnail, use an abstract color tile, neutral placeholder, simple geometric crop, or user-provided image.
11. Do not infer a platform, operating system, phone model, app store category, brand, or product scenario from the visual rules.
12. Do not let icon meaning drive the aesthetic. Plus signs, carets, checkmarks, microphones, close marks, arrows, and dots are structural glyphs unless the user defines their function.
13. Do not add explanatory helper text, badges, or labels just to fill space.
14. Leave large blank areas blank. Do not insert filler copy or extra marks into negative space.
15. The final design should remain valid if all text is replaced with generic labels; the visual system must come from layout, spacing, type scale, radius, color placement, and surface depth.

## 9. Anti-patterns and banned shortcuts

Do not use or rely on the following:

1. Beige luxury commerce defaults.
2. Broad mood words as generation instructions: luxury, premium, editorial, tactile, sophisticated, elegant, boutique, fashion, lifestyle, atmospheric, cinematic, gallery-like, high-end, warm, tasteful, beautiful, elevated, object-like, refined, crafted, polished.
3. Serif monograms, serif initials, crest logos, fake seals, or ornate wordmarks by default.
4. Boutique-style brand naming, fashion-house copy, fake founders, fake collections, or initials-based brand systems.
5. Terracotta, tan, camel, mocha, champagne, sepia, cream, brown, or beige palettes as automatic defaults.
6. Gold foil, marble, leather, jewelry props, perfume bottles, candles, runway imagery, hotel-lobby cues, or staged homeware as shortcuts.
7. Stock lifestyle product copy, aspirational taglines, fake manifestos, concierge phrasing, or wellness claims unless requested.
8. Fake phone hardware, iPhone frames, camera islands, Dynamic Island shapes, side buttons, status bars, home indicators, ports, or device branding unless requested.
9. Glassmorphism, frosted panels, refraction effects, neon panels, aurora backgrounds, bokeh fields, glossy 3D blobs, chrome rims, bevels, or metallic UI.
10. Dramatic cast shadows, hard black shadows, spotlight lighting, dark vignettes, and harsh directional lighting.
11. Colorful gradients across every component.
12. Multi-color pill soup, rainbow icon systems, saturated selection states everywhere, and accent color repeated across unrelated elements.
13. Dense SaaS dashboards with charts, tables, sidebars, metrics, badges, notifications, and stacked toolbars unless explicitly requested.
14. Material-style dividers between every row.
15. Turning every row into its own filled rounded rectangle.
16. Generic minimal landing pages with marketing headlines instead of the requested UI or component.
17. Large hero photography as the main layout device unless the user asks for it.
18. Decorative background blobs, sparkles, confetti, stickers, AI stars, robot icons, and “magic” glyphs.
19. Using faces, portraits, or avatar clusters as default decoration.
20. Replacing concrete spacing, type, color, radius, and layering rules with vague taste labels.

## 10. Final generation checklist

Before finishing, verify all of the following:

1. Is there one clear focal mass, not many equal modules?
2. Is the base canvas near-white, off-white, pale gray, dark, or a single flat saturated field only when allowed?
3. Are 80–95% of the UI tones neutral?
4. Is there no more than one saturated accent hue?
5. Is saturated color limited to a small signal or one contained focal surface?
6. Are beige, tan, brown, terracotta, sepia, and similar default palettes avoided unless explicitly requested?
7. Is the typography a single plain sans-serif family, except for a bounded requested serif text block?
8. Are there only two or three type weights?
9. Is the main text hierarchy created through size, weight, spacing, tone, and alignment rather than extra badges or colors?
10. Are primary and secondary text colors clearly separated by value?
11. Are cards, panels, pills, chips, and controls using consistent rounded geometry?
12. Are pills fully rounded?
13. Are shadows broad, soft, low-opacity, and free of hard dark edges?
14. Are borders absent or hairline-thin and low contrast?
15. Is there at most one structural divider inside a sparse card or panel?
16. Is there generous internal padding so content never crowds rounded corners?
17. Are major vertical gaps larger than the spacing inside related groups?
18. Is density localized to one card, cluster, capsule, or support zone?
19. Are surrounding blank areas left empty?
20. Are icons simple monoline glyphs and visually subordinate to text and surfaces?
21. Are selected and active states restrained: pale fills, small dots, rings, rounded underlines, or slight text-weight changes?
22. Are images, thumbnails, and media contained in small rounded frames or circles?
23. Are fake device frames and operating-system chrome absent unless requested?
24. Is the content domain-neutral, with no invented brand story, names, taglines, avatars, or product category shortcuts?
25. Would the design still match these rules if all visible text were replaced with generic labels?
