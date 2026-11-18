---
name: plot-style
description: Apply the user's Origin-derived visual style to scientific figures in any plotting tool. Use when asked to draw, restyle, or export a scientific chart in the user's usual style, or to match the user's Origin figures. 适用于按我的 Origin 风格或我的绘图习惯出图、改图和导出。
---

# plot style

Apply [the style profile](assets/style.json) to figure appearance. Follow the user's requested chart type and plotting tool. When either is unspecified, choose using the data, purpose, and project context. Keep this choice independent of the supplied style examples.

## Apply the style

1. For a new single-panel Cartesian figure without supplied geometry, use the exact canvas and plot box in the profile. Keep the physical canvas at 4.095 × 3.070 in and preserve its original aspect ratio of 2457:1842. Use the specified or established geometry for other figures. Keep the chosen geometry through export, including when changing raster resolution. Use a full-canvas export with automatic trimming disabled. Ask before changing established dimensions, aspect ratio, or plot-box placement.
2. Use Arial at 11 pt for axis titles and tick labels, black axes, and a white page for normal delivery. Format a dimensioned axis as *variable* / unit, with one space on each side of the slash. Set the quantity symbol in italic and the unit in upright text, as in *E* / V and *I* / μA. Preserve the actual units, signs, scale, and label qualifiers. Use the numeric spacing targets in the profile. Measure the visible gap from the longest or outermost tick lettering to the axis title. Fit labels within the established geometry by adjusting text position or tick formatting. For unavailable Arial or unsupported glyphs, use a locally available compatible font or glyph fallback and check the result.
3. For ordinary Cartesian axes, draw the bottom and left spines at 1 pt. Use outward major and minor ticks and turn gridlines off. One minor tick per linear major interval is the usual pattern. Choose the major spacing and axis limits for the new data. Respect log scales, categorical axes, shared axes, and chart types with their own coordinate rules.
4. Apply a solid 1.2 pt stroke to data lines when the chart already uses lines. Apply marker styling only where the selected chart calls for markers. Keep the same color for the same series across panels. Use the observed blue and orange for a simple comparison, or the four-color categorical palette for three or four series. Reserve the warm sequence for an ordered group where its progression matches the data. Choose additional distinguishable colors if the dataset needs them.
5. Place a 10 pt frameless legend only where it helps identify series. Use an open corner if it clears the data. On stacked panels with a shared X axis, align plot boxes and place the shared X title and tick labels on the bottom panel. Use inset, square-data geometry, and reference lines when the task calls for them.
6. Default to 1200 dpi for raster exports when the user or destination has no specified resolution. At the standard canvas size, this gives 4914 × 3684 px. Check canvas dimensions, plot-box placement, title and tick spacing, clipping, and series distinguishability in the exported figure at its intended size.

Use [the Origin observations](references/origin-observations.md) when deciding whether to apply a conditional variation or translating a setting between plotting tools. User instructions and target-publication requirements take precedence over the profile.
