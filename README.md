# CNC Cycles Workbench

A standalone browser-based CAM utility for generating explicit G-code for small CNC mills. Originally developed for a Max NC 10 running FlashCut CNC 4.5.24. The application is a single HTML file with no external dependencies, server, or installation.

**Launch:** [CNC Cycles Workbench](https://rsiderits.github.io/CNC_Cycles_Workbench/)

**Offline use:** Download `index.html` from this repository and open it in a modern browser. The same application runs locally.

## Version 1.4

- Rectangular and rounded rectangular profiles (optional mounting holes)
- Rectangular and circular pockets
- Circular profiles and bolt hole patterns
- Configurable rectangular hole arrays, fitted between margins or spaced by independent X/Y pitch
- Surface milling and slot milling
- SVG stroke cutting and black-filled pocket milling
- Metric and imperial units, depth passes, cutter offsets on supported cycles, safe-Z repositioning, separate final Z retract, and manual or programmable spindle settings
- 2D, side, and rotatable 3D toolpath previews; animated playback and estimated machining time
- Editable G-code window: add comments or modify commands; Copy and Save use the current text
- Local presets and export to `.ngc`, `.fgc`, or `.nc`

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
