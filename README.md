# Foil Studio

Create artwork, prepare material jobs and send them to a compatible plotter in the Android Design → Prepare → Cut workflow.

- [English workflow guide](docs/user-manual.md)
- [Full manuals in English, Polish, German and Spanish: PDF, Word and text](docs/manual/README.md)
- [Four-language quick start](docs/quick-start.md)
- [Release notes and version guide](docs/release-notes.md)
- [Reviewer guide and hardware-free demo](docs/reviewer-guide.md)
- [Screenshot versions](screenshots/README.md)
- [Store graphics and phone/tablet screenshots](store-assets/README.md)
- [Privacy policy](PRIVACY.md)
- [Report an issue](https://github.com/plotter-doctor/Foil-Studio/issues)
- [Support](mailto:pratanczuk@gmail.com)

## Versions

**0.1.214 (282)** was submitted to Google Play on 22 December 2026 for full production rollout and is awaiting approval. The latest confirmed Google Play release is **0.1.194 (262)**. See the [version guide](docs/release-notes.md) for rollout updates.

Choose Add → Box wizard with Pro access. Tap the picture to browse 45 designs. Filter for glue-free construction or a single sheet. The space already in use matters. Check the flat layout and folded preview before creating the box. A window needs enough clearance from edges, folds and tabs.

For engraving, use Print & Engrave with the placement outline. For relief on a compatible profile, assign one ball tip and select the closed outline in Edit → Material template. Use the template at 100%. Face the tip with the front for debossing or the back for embossing. The back is already mirrored. Confirm the face, align A, B, C and D and check the tool. Repeat alignment after turning the material.

DXF import can join compatible endpoints up to 0.01 mm apart. Turn joining off to keep deliberate gaps. In Motion preview, check the order of holes and outer cuts. Imported paths may start at a closer vertex, and open paths may alternate direction between passes.

Try the [first sticker sheet](docs/first-sheet.md) in 0.1.214. Start with the Sunshine project, check the printed artwork against its outline and fit six copies on the sheet. Add frames and split lines to peel away the spare vinyl in small sections.

Choose Print & Cut in Prepare. Select manual alignment or a compatible USB camera before printing. For manual alignment, use an empty holder or a calibrated laser. A built-in sensor on a supported model needs its own sheet. If you decline camera permission, choose manual alignment.

## Artwork, materials and jobs

Assign stock in **Layers → Edit layer → Material**. Objects inherit their layer's material; moving an object to another layer uses the destination stock. Materials remain reusable stock presets, while Object properties holds tool and process settings. New projects seed Default with the current material. Review warns when included cutting artwork has no material.

In 0.1.214, open **Sheet layout** beside **Mat size** in Design to review copies, margins and weeding. You can also arrange copies while making stickers. In Prepare, open Prepare jobs and use the checklist beside each job to assign layers or objects. The layer material determines the jobs. In Cut, inspect the selected job with its assembly marks and complete the installed-stock, tool and mat checks before starting.

The active project is saved on this device for background return and app restart. After restarting, review and confirm the physical stock and mat again. Export important work as a separate backup. [The guide](docs/user-manual.md#projects-languages-and-purchases) explains migration from versions that did not record the active project.

Supported SVG/DXF and eligible PDF/EPS/AI/CDR inputs preserve supported original paths, solid colours and source layers. Use Import cleanup to reduce nodes, smooth curves or prepare paths for the plotter when importing an editable drawing or tracing an image. The larger vectorization preview offers the source image, overlay and vector views. PSD offers supported aligned pixel layers. Review the import preview and reported limitations. Knife calibration uses the selected stock, asks when a choice is needed, and leaves the source unchanged on cancellation.

Open Layers from the mat or Edit to select artwork hidden behind another shape. Isolate it while editing, or use the eye to control its presence in preview and plotter jobs. The Project menu can create a separate pen drawing for a chosen tip diameter.

## Prepare paths and calibrate the knife

Select artwork in Design and open Prepare for plotter from Edit or the object’s long-press menu. Compare Before and After and set the geometric tolerance. The preparation settings apply to future cuts while the design remains editable.

Knife calibration uses 30 × 30 mm squares: five offset columns and three pressure rows where the application controls pressure. Choose a sample after inspecting the cut, then check the saved-result receipt. Existing objects retain their tool snapshot; reselect the updated library tool to use its saved settings. About shows the current Free, Basic or Pro plan.

## Plotter control and editing

Use Precision sketch for exact lines and arcs. The Text editor imports TTF or OTF fonts and previews curved text. Align and distribute groups arrangement operations in one dialog. Press F1 on a physical keyboard to open the keyboard lesson.

Machine control offers 0.1, 1, 5, 10, 50 and 100 mm in one row. Project contains Language and Help. The long-press menu includes Group/Ungroup, with Split contours for eligible drawings. Tool stages require installation confirmation before each start.

Non-Smart VEVOR profiles use DMPL with improved direct USB and serial handling. GCC profiles add model-specific command framing, manual control, logical origin return and manual Print & Cut; force and speed remain panel-controlled. USB printer connections accept supported one-way interfaces and show optional reported Device ID information. Choose the exact model and language yourself. IEEE 1284.4 remains unavailable.

Puma II profiles offer direct USB output on the supported interface. CE LITE-50 offers an optional raised-tool return to the prepared origin. Cut warns when the mat exceeds the selected profile’s width. The support report can include adapter modem inputs when available.

## Compatibility and access

Choose the exact plotter profile and supported transport. FilmCut/GRBL, supported Silhouette/VEVOR Smart and named raw-protocol profiles have different capabilities. USB, Bluetooth Classic, BLE and TCP support is model dependent. Use a trusted network for TCP and supervise real machines.

The app is free to install. Free supports design/editing, previews and active-design recovery; Basic unlocks named saves, export, printing and production. Optional Pro adds Box/Craft wizard creation and regeneration and includes Basic while active. Restore purchases with the same Google Play account. See the [guide](docs/user-manual.md#projects-languages-and-purchases).

## This repository

This repository contains public documentation and publication materials. The proprietary application source, signing credentials and customer projects are not published here. Existing screenshots retain their version context. Application and third-party component rights remain separate.
