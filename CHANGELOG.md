# Changelog

## 1.6
- Eleventh cycle: text engraving with original single-line ASCII glyphs and embedded DejaVu Sans regular/bold contour lettering.
- Single-line, outline and recessed modes; capital height, width scale, spacing, multiline alignment, rotation and independent engraving depth.
- Conservative pocket raster preserves enclosed counters; rejects cutter-fit failures and overlapping glyph bounds. Residual stock may remain.
- Existing queue, depth passes, previews, presets, project files, and editable G-code exports support text.

## 1.5
- Multi-cycle queue, up to 30 operations, with per-operation depth, tool, feed rates, geometry and independent X/Y placement.
- Edit, duplicate, reorder and remove operations; shared job settings and explicit manual tool-change pause for different cutter diameters.
- Unified G-code, safe-Z transitions, final retract, combined travel-span checks, color-coded toolpath and active-tool visualization.
- Portable JSON project save/load including SVG sources and shared settings.

## 1.4
- Default M03/M05 spindle mode without an RPM word; optional RPM-controlled or manual operation and optional spindle verification pause.
- Configurable final Z-only retract after cutting, represented in animated paths and travel-span checks.
- Editable G-code, comment support, exact edited-text export and copy, original-code restoration and warnings for executable edits.
- Older presets remain compatible; missing final Z defaults to at least the existing clearance height.

## 1.3
- Variable rectangular hole arrays: integer rows and columns, fitted or fixed X/Y pitch.
- Serpentine positioning; independent margins and overlap, clearance, and program-size checks.
- Default 2 × 2 fitted pattern retains the original four-corner layout.

## 1.2
- SVG black and near-black filled shapes as pockets with separate pocket depth and stepover.
- Mixed, stroke-only, and pocket-only machining modes.
- Pocket-first sequencing and shared geometry alignment between modes.

## 1.1
- Offline SVG stroke import, scaling, and separate compound-path contours.
- Default smaller closed contours before outer contours.

## 1.0
- Nine standard machining cycles, shared parameters, toolpath visualization and animation, presets, and G-code export.

The initial public repository contains Version 1.3 with generic SVG examples replacing the original development drawings.
