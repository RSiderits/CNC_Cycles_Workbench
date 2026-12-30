# CNC Cycles Workbench

A standalone browser-based CAM utility for generating explicit G-code for small CNC mills. Originally developed for a Max NC 10 running FlashCut CNC 4.5.24. The application is a single HTML file with no external dependencies, server, or installation.

**Launch:** [CNC Cycles Workbench](https://rsiderits.github.io/CNC_Cycles_Workbench/)

**Offline use:** Download `index.html` from this repository and open it in a modern browser. The same application runs locally.

## Version 1.6

- Rectangular and rounded rectangular profiles (optional mounting holes)
- Rectangular and circular pockets
- Circular profiles and bolt hole patterns
- Configurable rectangular hole arrays, fitted between margins or spaced by independent X/Y pitch
- Surface milling and slot milling
- SVG stroke cutting and black-filled pocket milling
- Text engraving: single-line, outline and recessed raster lettering with two embedded outline font weights, multiline layout and rotation
- Metric and imperial units, depth passes, cutter offsets on supported cycles, safe-Z repositioning, separate final Z retract, and manual or programmable spindle settings
- 2D, side, and rotatable 3D toolpath previews; animated playback and estimated machining time
- Editable G-code window: add comments or modify commands; Copy and Save use the current text
- Local presets and export to `.ngc`, `.fgc`, or `.nc`
- Cycle queue: up to 30 ordered operations, individual XY placement and machining settings, shared setup, color-coded combined simulation, manual tool-change pauses and project JSON save/load

## Multi-operation jobs

1. Configure any cycle as usual. Set its X/Y anchor (lower left or center) and position offsets in **Position in cycle queue**. The offsets refer to one common work zero. Add to queue.
2. Configure another cycle, including its geometry, depth, cutter and feeds, then add it. Edit, duplicate, reorder or remove queue rows as desired. Cut interior features before through-cut profiles that could release the part.
3. Expand **Shared job settings** to set clearance, final retract height, spindle mode/RPM, and optional combined travel-span limits. These initially copy the first operation. The units from Machining setup apply to the entire job; stored distances are internally millimeters.
4. A different cutter diameter requires the explicit manual tool-change checkbox on the later operation. The job retracts to the configured final Z, stops the configured spindle and issues M00. The operator must verify the spindle has stopped, change the tool safely, re-establish tool length/Z0, keep the same XY zero, and verify clearance before starting again. There is no automatic tool changer or tool setter. A manual spindle must be controlled by the operator.
5. Click **Generate combined toolpath**. The colored preview is a single continuous program, with safe-Z XY repositioning and one final M30. Spindle commands are emitted at the beginning/end and where requested tool changes require them. Review the order, tool and position of each operation in FlashCut.
6. **Save project** exports the queue and setup as JSON (including SVG geometry if used); **Open project** restores it. Save edited G-code separately via the existing editor and Save G-code. Presets are single-cycle setups, not project files.

Job limit: 30 operations and 50,000 generated moves. The combined preview represents commanded cutter-center geometry, not remaining stock, actual machine position or collision detection. The simulated time excludes pauses and manual tool changes.

## Text engraving

1. Choose **Text engraving** and type up to 160 printable ASCII characters on at most eight lines.
2. Select single-line strokes, outline lettering, or recessed/pocket lettering. Outline and pocket styles use embedded DejaVu Sans Regular or Bold glyph outlines; single-line strokes are an original workshop alphabet.
3. Enter the capital letter height (descenders and multiple lines may extend the bounds), width percentage, extra character spacing, line pitch, alignment, rotation and a separate engraving depth. Set your actual cutter diameter, depth per pass, feed, plunge, safe Z and spindle mode in Machining setup.
4. Generate and inspect the preview. The XY anchor refers to the rotated visible text bounds. Queue text with other cycles using XY offsets and manual tool-change pauses as needed. Save presets/project and export G-code normally.
5. Single-line and outline engraving use centerlines without G41/G42 compensation. For V-bit stroke/outline engraving, the diameter setting represents the effective cutting width at final depth; V-bit geometry is not simulated. Recessed lettering uses a flat center-cutting mill and conservative clipped raster toolpaths with nominal radius plus 0.025 mm allowance. Counters are preserved, but narrow strokes and curved edges may retain stock. The generator rejects overlapping glyph bounds and components into which the cutter does not fit.

All lettering is available offline. DejaVu Sans glyph data is distributed under the Bitstream Vera font license, included in the HTML source; DejaVu changes are public domain. No font downloads or external libraries are required.

## SVG convention

Solid visible strokes are cutter centerlines. Explicit black or near-black solid filled, closed simple shapes represent pockets. In mixed mode the pocket is milled first at its independent depth, before profile strokes. Stroke thickness is not cutter compensation. SVG compound filled shapes with islands are not supported; concave pockets may retain material. Use the built-in generic stroke or mixed example to explore this workflow.

## Quick start

1. Choose a machining cycle and set geometry, tool diameter, depth per pass, feeds, clearance Z and work origin.
2. Set spindle mode and final retract Z. The default is M03/M05 without an S word, with optional M00 spindle-speed verification pause enabled. RPM-controlled and manual modes remain available. Final retract Z defaults to 10 mm above stock, must be at least clearance Z, and is included in the generated path and optional travel-span checks. Verify actual available travel.
3. Generate and review the toolpath. Add comments in parentheses or edit code in the editor if needed. Regenerating replaces edits after confirmation. Export the current G-code and open it in your controller (FlashCut accepts its native FGC format; additional extensions may need to be configured).
4. Confirm that the controller interprets all commands correctly. Run a dry run and verify workholding, tool and stock clearance, offsets, units, spindle control, and machine limits before cutting.

## Safety and limitations

This is a geometric toolpath generator, not a certified CAM system or collision simulator. It neither monitors nor controls the CNC machine. No fixture-collision analysis, workpiece holding tabs, or validated material-specific feeds and speeds are included. Example cutting values are illustrative, not recommendations. The preview is not verification of stock removal. Manual G-code edits are not interpreted by the simulator or validated by generated-program checks. Review and dry-run the edited output in FlashCut. Spindle commands require correctly configured hardware; confirm how your controller handles M00 and verify spindle speed before resuming. Always examine exported code and test it safely on your machine. The operator is responsible for setup and safe operation.

The project was developed iteratively with ChatGPT and user feedback. The user has reported successful use on their own Max NC 10; no general compatibility or safety certification is claimed.

See [CHANGELOG.md](CHANGELOG.md) for version history.
