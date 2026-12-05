# Foil Studio user manual

Android 0.1.163 (230)  ·  5 December 2026

Use this manual to take a project from editable artwork to cutting, pen drawing, passive engraving or scoring. It covers Foil Studio for Android 0.1.163 (230), including object settings, production layouts, Print & Cut and the current plotter connection workflows.

## 01 Your first project

1. Choose the target plotter before setting tools. Open a bundled example or create a small shape, set its exact size and assign its tool in Object properties.

2. In Prepare, check the loaded cutting mat, design bounds, tools and copies. Material belongs to a layer: open Layers, then Edit layer to assign it. New projects give Default the current material. Review job explains any missing assignment; test the actual stock before production.

3. In Cut, choose the intended Job. The preview shows its artwork and assembly marks. Press Start cutting, then confirm the installed material, tool and mat when requested. Observe the plotter and confirm completion only when it has stopped.

4. Save your project and keep an exported backup. Open Help for interactive lessons and editable examples. The example names shown in this manual identify the matching in-app projects.

### Plans and purchases

Free includes editing and preview. Basic is a one-time purchase for saving, exporting, printing and starting plotter jobs. An active Pro subscription includes Basic features and creation or regeneration with Box wizard and Craft wizard. Open Plans to view offers or restore purchases.

## 02 In this manual

01  Your first project

03  Cut draw engrave and score

04  Calibrate machine geometry

05  GCC plotters

06  Tool settings and knife calibration

07  Select and draw shapes

08  Text layouts and wizards

09  Import save and reopen projects

10  Trace images and edit curves

11  Prepare and preview production

12  Layers materials and jobs

13  Stickers and QR labels

14  Print and Cut registration

15  Connect and control the plotter

16  HPGL and DMPL setup and operation

17  Silhouette and AutoBlade

18  VEVOR Smart workflows

19  Help and plotter support

## 03 Cut draw engrave and score

### Cutting

Assign a knife to the cutting contours. Drag knife 45° is the default for new shapes; choose the blade that suits the material. Set blade exposure, passes, force and speed for the selected plotter. Test a small contour, check its corners and closure, then review and start the job. Use the calibration square grid to compare offset and pressure on the same material. Check the saved-result receipt before assigning the updated tool to existing objects.

### Drawing

Assign a pen to the lines or outlines you want to draw. Fit the pen in the holder required by the selected plotter, then test its contact and ink flow on the same material. Review the pen stage and start it. Image tracing follows outlines: a thick printed line can produce two drawn edges.

### Engraving

Assign an engraving tool to the paths to be marked. Use a compatible passive engraving tip and secure a suitable test piece. Check clearance and tool contact, then test the force, speed and passes supported by your model. Inspect the mark before reviewing and starting the full engraving stage.

### Scoring

Assign a scoring stylus to fold lines and a knife to the outer contour. Test the crease on matching cardstock and check that it folds cleanly. Keep the sheet fixed between stages. A box wizard can generate separate scoring and cutting paths; inspect its assembly instructions before folding.

### Combined jobs

A combined job runs pen drawing, engraving, scoring and then knife cutting. Review every stage and confirm each requested tool change. Printer artwork belongs to printed output; Guide objects are excluded from plotter output.

## 04 Calibrate machine geometry

### Plotter calibration

Draw a rectangle with a pen, measure X and Y between line centres, then enter both measurements. Keep controller scaling at 100%. Use the previous correction only if it was used for this test. New correction = test correction × requested / measured.

Measure X across the mat width and Y along its length. These are application axes; controller letters may differ.

FilmCut X/Y calibration starts at pen pressure 180. Adjust it for your pen and material before drawing.

Use the available mat controls here. Finish the test and wait for standstill before unloading to measure. After loading, check the origin and confirm the pen and sheet again.

Use a pen in the cutting holder to draw the cross. Without moving the sheet or changing the origin, raise the pen and move the laser pointer to the cross centre. Confirm standstill after moving. The saved pointer offset is used only for manual laser alignment; ordinary cuts are not shifted.

Calibration is saved per selected profile. Review the saved values in Plotter calibration before drawing another test.

Native optical alignment supplies the axis transform. Saved X/Y correction is used for ordinary and manually aligned cuts.

Example in Help: Plotter calibration

## 05 GCC plotters

### GCC plotters

Choose the exact GCC model and verify the coordinate axes with a small raised-tool move. Puma II profiles default to X forward and Y left. The Puma II USB-PRINTER connection sends commands only. Machine control supports repeated jogs, tool up/down and Return to origin. This returns to the prepared origin; it does not find a limit switch or restart the electronics. Reconnect after moving the head from the plotter panel.

GCC jobs use separate stages for different tools. Install and confirm each tool before its stage. Knife and pen select their own tool mode. For scoring or engraving, select the matching mode on the plotter panel. Force, speed and acceleration stay panel-controlled. Keep firmware blade offset and overcut off when the app compensates the knife.

Read material bounds is an optional idle query, available once per connection. It reports command-axis X and Y spans, not head position. Compare them with your selected coordinate axes and loaded mat; the query never changes the project. If the plotter does not reply, enter the usable mat size manually.

GCC uses manual Print & Cut with a calibrated pointer. Automatic AAS marks, segment scanning, automatic dual-holder switching, cut-off and hardware reset are not available. i-Craft and Nautilus use distinct command framing. These profiles still need a physical raised-tool check on your machine. A completed transfer does not confirm stopped motion.

Example in Help: GCC two-tool example

## 06 Tool settings and knife calibration

### Object tools and properties

Estimated pressure: 50–1000 g. All FilmCut variants use the same PWM mapping; actual force is not measured.

If Save does not close the editor, correct the highlighted pressure field. Its range follows the selected pressure units.

Pressure units remain selectable for FilmCut and VEVOR. Changing units does not convert the number; check the force before saving.

Objects use their assigned tool settings where supported by the selected model. Turn off Use tool defaults in Object properties to override them. Other models keep their saved values. HPGL/DMPL profiles use force and speed from the plotter panel; Object properties hides these values and the switch. Inspect or change assigned tool settings in Object properties.

Objects keep their assigned tool snapshot. After editing a library tool, select its updated record in Object properties.

Open Layers from the mat icon or from Edit. On a wide screen the tree can stay beside the mat. Expand a layer to select artwork, including objects hidden behind others. Hold an object name and drag it to the destination layer to use that layer’s material.

Opening properties from a selected object keeps the current selection. Tool in selection edits only objects using that tool. To replace different assigned tools together, choose Assign one tool to selection and a compatible tool, then Save. The list distinguishes library tools from tools saved in selected objects and shows their geometry settings. Compare these details when names match. Cancel discards the complete draft.

The compact Layers tree shows the material after the object count. Long layer and object names end with an ellipsis; open their properties to read the full name. Selection and properties controls sit beside each object.

Choose the target model in Connection. Tools show only its settings and remember values separately for each model. Physical speed is shown in mm/s; Silhouette uses native force and speed scales. Old raw pressure values retain their meaning. FilmCut grams are an estimate, not measured force.

Select artwork and open Edit properties. Set its name, colour, tool and number of passes. Speed and pressure are available for models that accept them from the app.

Each object keeps its own tool settings. A colour helps organise the drawing; it does not assign a tool.

Printer objects belong to printed output. Guide objects do not cut. Check the preview and tool assignments before starting a job.

Example in Help: One more chapter

### Knife calibration

Each square measures 30 × 30 mm. Columns compare offset; rows compare pressure. After cutting, choose sufficient pressure for the intended cut, then the cleanest corners in that row. Check blade exposure first. Match the sheet to the layout in Cut.

For profiles with panel-controlled pressure, the sheet compares five offsets at one panel pressure. Set pressure on the plotter; the app does not vary or save it. App-controlled profiles compare five offset columns and three pressure rows.

Enable Knife compensation to apply offset and overcut. Offset is the distance from the holder axis to the blade tip; overcut repeats the start of a closed contour. Open paths do not receive overcut. Blade angle does not change this geometry.

New calibration sheets orient the blade in fresh waste areas before every test contour and pass. Keep these areas clear and use fresh material for every trial. Saved older sheets keep their original layout; generate a new calibration to use orientation strokes.

Adjust the test ranges, prepare the sheet in Cut and start it explicitly. After the plotter stops, return to calibration, confirm inspection and select the best sample. Review both values before saving.

Save updates the knife offset in Tool library. For app-controlled pressure, it also stores the chosen pressure for this material and plotter; panel-controlled pressure is not saved. Existing objects keep their assigned tool.

Reselect the updated library tool in Object properties with Knife compensation on. The saved pressure applies to the same material, plotter and setup when tool settings are inherited. Review pressure in Cut before starting.

Every trial uses the same positions. Load a fresh, uncut area or new material before each trial, including refinement and retries.

Choose the material for knife calibration. It stays fixed for all trials.

The bundled sheet previews the 30 × 30 mm square grid without cutting. Use Calibrate knife for the selected material, tool and plotter.

Example in Help: Knife calibration

## 07 Select and draw shapes

### Select move and resize

Tap an object to select it, then drag it to move it. Drag across unused mat space to select several objects.

Double-tap an object to reveal resize handles. Drag a handle, then choose Finish resizing to return to moving.

Use two fingers to pan and zoom. Zoom in before working on small details.

Hold the Edit points or Select area label for gesture guidance. With a mouse, hover over the label.

Enter a width or height to set the selection size. Keep proportions updates the other dimension. Open Scale factor for sliders and percentages. The selection centre stays fixed; groups resize together. Apply creates one undo step.

New configurations use a visible 1 mm line grid, stronger lines, slim rulers and 1 mm grid snapping. Open Grid & scale to change them. Saved preferences are preserved. Zoom may hide fine grid lines without changing snap spacing.

Open Shape tools with the small tab on the left frame: tap it or swipe right from it. Compact icons fit the mat height. On short screens, scroll the tool list; the close arrow stays at the top. Swipe left or tap the arrow to close the panel.

Open Layers from the mat icon or from Edit. On a wide screen the tree can stay beside the mat. Expand a layer to select artwork, including objects hidden behind others. Hold an object name and drag it to the destination layer to use that layer’s material.

Opening properties from a selected object keeps the current selection. Tool in selection edits only objects using that tool. To replace different assigned tools together, choose Assign one tool to selection and a compatible tool, then Save. The list distinguishes library tools from tools saved in selected objects and shows their geometry settings. Compare these details when names match. Cancel discards the complete draft.

The compact Layers tree shows the material after the object count. Long layer and object names end with an ellipsis; open their properties to read the full name. Selection and properties controls sit beside each object.

Open Details for extra guidance. Help contains full lessons and editable examples.

Example in Help: A little thank you

### The object menu

Ungroup separates grouped objects. Split contours separates one ungrouped drawing into its individual contours, keeping their positions and tool settings. Undo restores the original object. Filled artwork, text, QR, wizards, images and linked sticker objects cannot be split this way.

The object menu shows a compact grid with Group and Ungroup beside properties. Move, Scale, Rotate, Duplicate and stacking remain available. Delete is last. Open Edit for Align and distribute or Fill sheet.

Select an object, then hold your finger on it without moving. With a mouse, press and hold.

In the object menu, choose Move for exact horizontal and vertical offsets or Scale for a width, height or scale factor. Grouped artwork changes together; ungroup it to edit individual parts.

The object menu fits the available screen without scrolling. With large text or a short window, use the arrows to change pages. Editing commands are also available in Edit.

Example in Help: A little thank you

### Shape tools

Arc draws a 90° elliptical quarter inside the dragged bounds. Use Add → Arc to enter another angle.

Freehand keeps drawing active and saves each stroke when you lift your finger. It follows your finger without grid snapping. Tap the active Freehand icon again or Exit drawing to finish.

Choose Rectangle, Circle, Ellipse, Line, Arc, Triangle or Star. The panel closes. Drag on the mat to preview the shape; release to add one object and return to selection. A tap alone adds nothing.

Grid snapping follows Grid & scale. Start inside the mat; the other end stays within its edges. Circles keep equal width and height. Hold the completed object and choose Scale or Move for exact dimensions and offsets.

Two fingers cancel an unfinished shape and pan or zoom the view. To cancel drawing, reopen Shape tools and tap the highlighted shape again. Undo removes a completed shape in one step.

Example in Help: Three shapes and a reference

### Precision sketch and keyboard

Open Shape tools in Design and choose Precision sketch. Tap to start or enter X and Y. In Exact dimensions, enter a line length and direction or an arc radius and sweep, then choose Add segment. Use Edit precision sketch to join endpoints, set corner angles and add fillets. Close the path before reviewing an outline for cutting.

Use Spline to draw through points. In Edit points, move Bézier handles and use Smooth join to align tangents. When resizing, set a scale anchor to hold one point in place. Keep proportions when scaling circular arcs.

With a physical keyboard, tap the mat first. Ctrl+Z undoes, Ctrl+D duplicates and the arrow keys move the selection by 1 mm. Add Shift for 10 mm. Alt+1, Alt+2 and Alt+3 open Design, Prepare and Cut. F1 opens the Keyboard shortcuts lesson.

### Editing and pen fills

Select closed artwork and open Pen fill in Edit. Try Solid fill, Parallel lines or Crosshatch and review the strokes before applying. Assign a pen to the original outline if you want to draw it too. Round corner supports asymmetric settings, Split here divides an open path, and the Box Wizard offers more folding constructions.

## 08 Text layouts and wizards

### Edit text

Choose Text under Add. Arc bends the text upward or downward. Straighten text returns the arc to 0°. Width (%) previews the width relative to the font. Open Edit text to change the saved arc or width.

Choose Import font for a TTF or OTF file. Saved fonts appear under My fonts. Projects keep their outlines. To edit the text on another device, import the same font file or select a replacement.

Choose one parametric text object.

If you have edited the text contours manually, create new text to change the wording, or keep the existing contours.

Tracking requires a bundled font with shaping support.

Select one text object and choose Edit text. Capital height, width, cluster spacing and the nine anchors update one preview.

Apply creates one undo step. Cancel preserves the original text, tool and contours.

In a short window, scroll the form to reach its actions. Keyboard entry keeps the same draft.

Example in Help: Edit text

### Arrange and repeat

Open Align and distribute from Edit. The operation menu covers alignment, equal spacing, repeating on a grid, arranging in rows and auto-packing. The mat is the default reference. For equal gaps, choose the mat width or height, the current selection or a fixed gap. Select the target icon to centre both axes. Inspect the preview before choosing Apply.

Select artwork, then use the Align icon beside Undo and Redo. The action bar stays within the canvas width and wraps when space is limited.

Choose Relative to, then tap an alignment or distribution icon. Hold an icon for its name; swipe the alignment strip to reveal more icons. Top means the largest project Y.

Use Layout options for usable-area margins or a fixed gap. Toggle the arrow icon for horizontal or vertical distribution. To choose a reference, select Reference object, tap the pointer icon and then an object in the preview; it stays still.

Inspect the large preview or open its full-screen icon. The check mark applies one undoable edit; the cross cancels without changing the project.

Select several objects and open Edit → Layout. Align, space or repeat artwork, then inspect the preview before applying.

Use Group to keep a composition together. Use Duplicate to make an editable copy. Undo restores the previous edit.

The Bloom example uses repeated, rotated petals. Try changing one petal, then compare it with the others.

Example in Help: Bloom

### Fill a sheet with one motif

The original counts as the first copy. Choose a total or calculate the maximum; gaps and four margins stay explicit.

Other included artwork blocks grid cells. Apply creates one undo step and keeps groups and linked artwork together.

Example in Help: Twenty-four labels

### Editable project wizards

Add → Box wizard and Craft wizard create parts with separate cutting, scoring, drawing or printing roles.

Select a generated part and reopen its wizard from Edit. Change dimensions, quantities or sheets and inspect the preview.

The Box and Craft wizards hide the preview while the keyboard is open. Dismiss the keyboard to see the updated preview.

Regeneration can replace manual edits. Read the confirmation and assembly instructions before applying changes.

Open Details for setting explanations. In the box wizard, open Assembly for folding instructions.

Box cuts keep their order. Consecutive operations with the same knife and settings run from one start. A settings change pauses the job so you can check the next stage with the knife still installed.

Choose a no-glue box for captured corners and locking walls. Start with the lock-fit coupon, enter measured stock thickness and adjust lock clearance. Lock width controls the retaining tongues; lid clearance remains separate.

Four returned walls and folded gussets offer different corner constructions. The drawer uses two separate folded seam keys; fit them before inserting the tray. The organizer captures divider ends under its walls. The hexagonal box uses across-flats dimensions and has a separate lid.

Use the small fit sample to check folds and joints on the actual stock. Extra layers do not establish a load rating. The presentation wallet closes with a broad tuck tongue and is intended for light, flat contents.

The handle box is an open tray with a separate locking handle. Pass each handle tongue through both aligned wall slots and check its shoulders. Test your stock and contents before carrying; no load rating is specified.

Example in Help: A gift with a window

## 09 Import save and reopen projects

### Keep your own copy

In Add, Import drawing opens Artwork library. Choose a saved drawing or open Import from phone to select a file. Before adding editable paths, use Import cleanup to select Reduce nodes, Smooth curves or Prepare for plotter. All three start off. Compare Before and After when cleanup is selected. Undo removes the entire import.

Editable drawing import keeps supported solid colors, source layers and original contours. Review the assignments in Layers and prepare the jobs before cutting.

PDF, EPS, compatible AI and CDR offer editable paths when the whole selected page can be preserved. Unsupported text, images, clipping, gradients or effects keep Render for printing available. Stroke width is not a cutting offset.

DXF keeps source layers and colors using a fixed preview palette. CAD plot styles and unsupported entities are not reproduced.

Import PSD layers keeps supported pixel layers as separate aligned printable images, including their names and visibility. For unsupported layer effects, insert the merged image instead.

Insert for printing preserves image colors and transparency. Use Trace instead to create cutting or drawing contours from contrast.

Editable SVG import keeps solid RGB colors and named layers. Review the assignments in Layers and prepare the jobs before cutting.

SVG fills keep their holes and alignment as editable contours. If a shape has both fill and stroke, its fill color is used. Stroke widths, transparency, gradients and effects require Render for printing for their original appearance.

SVG previews include artwork beyond the source page. Object clipping and the original proportions are preserved.

Drawing previews use a white background. CDR includes printable artwork beyond the source page; DXF includes the full model-space drawing. The rendered image inserted for printing matches the preview.

Import image accepts PNG, JPEG, WebP, GIF, BMP, ICO, TIFF and PSD merged previews. Animations and multipage TIFF use the first frame or page. HEIC and AVIF depend on the device. Camera import uses the full-size photo.

Drawing files are selected without a file-type filter so Android can show CDR and AI files too. DXF print previews include geometry on both sides of the drawing origin.

For editable drawings outside the sheet, choose Fit drawing to sheet to keep every contour visible. This may reduce dimensions. Keep original coordinates preserves the source size and placement. A blank AI PDF preview needs a new export or another format.

Choose Editable cut paths to keep supported vectors, or Render for printing to insert the shown image. Set the image width, inspect small details, then insert.

Open an example to explore it. The bundled original stays available; save your edited version as your own project.

The project name is shown at the top. A check mark means saved; an asterisk means unsaved changes.

The app saves the active project on this device for returning from the background or restarting. After restarting, choose the job again and confirm the installed material and mat alignment before cutting.

Opening another project asks about unsaved work. Use Project → Save or Save as when available for your plan.

Open Language and Help & examples from the Project menu.

Language changes affect the interface and help. Your text, object names and file names stay unchanged.

Example in Help: A little thank you

## 10 Trace images and edit curves

### Edit curves and nodes

Prepare smoother cutting paths while keeping the original artwork.

Select artwork in Design and choose Prepare for plotter from Edit or the object's long-press menu. Compare Before and After on the mat, choose a tolerance and use the compass and polyline icons to control arc recovery and straight-section simplification. Presets range from 0.005 to 1 mm. Apply saves the preparation settings for future cuts.

The deviation bound compares prepared paths with the original artwork. Plotter approximation and coordinate rounding add their own error. Nearby details and holes are protected; uncertain contours stay unchanged. Open paths stay open, and duplicate contours are retained. Images, guides and calibration samples are skipped.

Apply saves preparation with these objects for future cuts. Original artwork, tools, pressure, speed and passes are preserved. Preparation is recalculated after edits, transforms and mirroring. Use original cut paths or Undo reverses the preparation. Check the tool-path preview and test a small scrap before production.

For camera tracing, use even light, a contrasting background and face the design straight on. Start with Auto contrast, compare the image with its paths and pinch to inspect details. Use simpler detail if the cutting point limit is exceeded. Speck removal is optional and keeps holes. Choose Cut outlines for a knife or Draw outlines for a pen. Tracing follows outlines, so thick lines have two edges.

Tracing shows progress while preparing the preview. You can cancel or change the threshold; only the newest preview can be inserted.

Choose Trace instead in image import. In Vectorize image, switch between the original image, the image with paths and the vector paths. Pinch to inspect detail. Open Trace detail for pixel smoothing, speck removal and resolution. Import cleanup options work on the resulting paths. Check the outline and any holes before choosing Create vector.

Image tracing smooths pixel stair-steps into cutting paths while retaining corners, holes and separate shapes. Review the traced preview before inserting; use print-only import to keep the image appearance. Large photos are resized automatically to fit the project.

Select editable artwork and choose Edit points. Drag a node to adjust the contour; zoom in for precise changes.

Hold the Edit points or Select area label for gesture guidance. With a mouse, hover over the label.

Curve approximation in Application settings controls new circles, ellipses and Bézier curves, and arc-to-line conversion for plotters. Default: 0.01 mm; smaller values produce more segments. Exact FilmCut arcs and existing line drawings stay unchanged. Changing accuracy requires reviewing the job again. Device rounding adds its own error.

Add → Bézier curve creates a curve from control points. Keep a copy before simplifying or smoothing a complex shape.

Example in Help: Bloom

## 11 Prepare and preview production

In Design, tap Production layout beside Mat size. In Prepare, open Prepare jobs. Expand Material or Cutting mat for their settings.

### Production layout

Set total copies, orientation, margins and weeding. The preview reserves room for weeding frames and any assembly marks. Apply saves the production settings. Choose Apply layout to design to place the artwork on the mat. Undo in Design reverses the placement. Choose Reset layout followed by Apply to save the default settings.

Open Prepare jobs to check artwork assignments and assembly marks. The checklist on a job opens Assign objects. Select entire layers or individual objects and choose Apply, then Save jobs. A job uses one material. If a selection contains several materials, the app splits it into jobs by material. The layer determines the material.

Check the motion bounds, preview and tool settings on a small piece of stock. In Cut, select the job and confirm the installed material, tool and alignment when requested. For FilmCut, use Recover plotter after an interruption and complete the checks before starting again.

Example in Help: Production layout

## 12 Layers materials and jobs

### Layers and jobs

Assign a material in Edit layer. Every object inherits its layer material. Moving an object to another layer changes its material; tools and pass counts stay with the object.

Editable SVG import keeps solid RGB colors and named layers. Review the assignments in Layers and prepare the jobs before cutting.

SVG fills keep their holes and alignment as editable contours. If a shape has both fill and stroke, its fill color is used. Stroke widths, transparency, gradients and effects require Render for printing for their original appearance.

Editable drawing import keeps supported solid colors, source layers and original contours. Review the assignments in Layers and prepare the jobs before cutting.

Insert for printing preserves image colors and transparency. Use Trace instead to create cutting or drawing contours from contrast.

Assembly marks are auxiliary cut squares, not optical Print & Cut marks. Each material change requires confirmation.

HTV mirrors the job automatically. Select the job in Cut to inspect its final orientation and assembly marks.

Assembly order and cut order are separate. Use the saved inverse sheet translation to align the layers.

New layers start with the current material. Change a layer material in Edit layer.

New projects start with the current material on the Default layer. Assign any missing material in Edit layer before reviewing the job.

Tap the checklist on a job to assign whole layers or individual objects. Use Apply and Save jobs. A job uses one material, inherited from its layers. A mixed-material selection is split into separate jobs.

In Design, tap Production layout beside Mat size. In Prepare, open Prepare jobs. Expand Material or Cutting mat for their settings.

Save settings and review jobs in Prepare. In Cut, choose a production job and press Start cutting, then confirm the material, tool and mat alignment.

Cut keeps the Job selector, material name and a large preview visible. Change tools and pass counts in Object properties.

Review jobs in Prepare. Choose a job in Cut to preview its artwork and assembly marks, then press Start cutting. Confirm the installed material and complete the tool and mat checks before movement starts.

Layers keeps artwork organization and material assignments together. Open Edit layer for material assignment. Prepare jobs controls assembly marks, job order and sheet placement.

Open Layers from the mat icon or from Edit. On a wide screen the tree can stay beside the mat. Expand a layer to select artwork, including objects hidden behind others. Hold an object name and drag it to the destination layer to use that layer’s material.

### Editing overlapping artwork

Select an object in Layers and choose Isolate selection. The surrounding artwork is dimmed while you edit. End isolation to work on the whole drawing again. Use the eye when you want to hide artwork on the mat and omit it from the preview and plotter jobs. In Object properties, the eye and the colour swatch sit beside the object count. Tap the swatch for presets or hue, saturation and brightness. Apply the colour, then save the object.

For a pen drawing, choose Project → Create pen version. Enter the tip diameter in millimetres and preview the colours. Save the copy to keep the cutting original. In Edit, Outline stroke makes closed outlines at the chosen width. Match height scales selected objects proportionally to a reference.

Opening properties from a selected object keeps the current selection. Tool in selection edits only objects using that tool. To replace different assigned tools together, choose Assign one tool to selection and a compatible tool, then Save. The list distinguishes library tools from tools saved in selected objects and shows their geometry settings. Compare these details when names match. Cancel discards the complete draft.

The compact Layers tree shows the material after the object count. Long layer and object names end with an ellipsis; open their properties to read the full name. Selection and properties controls sit beside each object.

Artwork color, material and production job are independent. Several design layers can share a job, and the same material can be used in separate jobs.

In a short window, scroll the form to reach its actions. Keyboard entry keeps the same draft.

Example in Help: Layers and jobs

## 13 Stickers and QR labels

### Make a sticker

The selected objects form one sticker. Import artwork first, then select it here.

The offset is a cutting margin; it does not add white ink.

One sheet at 1:1. Paper size and margins are saved in Prepare; registration space is reserved. Recheck margins whenever you select a different printer.

Print artwork and alignment marks, then use the existing manual Print & Cut registration. Preview never starts a cut.

Silhouette masks are explicit; an opaque image does not identify its background.

Label and sticker wizards can apply their draft and continue to Make a sticker or QR label.

Use Preview & print, verify the sheet ID and 100% scale, then confirm printing and printer margins before continuing to alignment.

Printing requires Basic or Pro. Open Plans to restore your purchase or choose a plan.

Open Details for extra guidance. Help contains full lessons and editable examples.

In a short window, scroll the form to reach its actions. Keyboard entry keeps the same draft.

Example in Help: Make a sticker

### QR label

I checked the complete encoded payload.

Separate pieces and holes remain. Keep a light background and the full quiet zone during assembly.

Minimum detail is unvalidated for this material. Make a test and independently scan the produced QR.

The quiet zone is four modules on every side and stays inside the chosen size. Regeneration is explicit.

Size includes the quiet zone.

Example in Help: QR label

## 14 Print and Cut registration

### Manual Print Cut

Draw a rectangle with a pen, measure X and Y between line centres, then enter both measurements. Keep controller scaling at 100%. Use the previous correction only if it was used for this test. New correction = test correction × requested / measured.

For manual Print & Cut, print at actual size and confirm the margins. Load the sheet without a tool and align the holder centre to marks A, B, D and C. Small jogs refine each position; capture only after the plotter stops.

The fourth mark checks alignment within 0.50 mm. Fit the tool without moving the sheet, then confirm Start cutting. Use one holder; tool changes with different physical offsets require a new alignment.

Reconnecting, moving material, editing the project or leaving the app expires manual alignment. Start again instead of reusing old positions. Position tracking is based on commands and operator observation, not an optical sensor.

Example in Help: Manual Print & Cut

### Optical Print Cut

Mark settings are saved with the project. Reopening Cut requires printing and confirming the current sheet again; alignment and loading confirmations are never restored automatically.

Optical Print & Cut omits the blade-setting stroke at the mat origin and cut-only mirroring so paths match the printed sheet. Ordinary jobs keep their existing settings.

In Cut, open Advanced settings, then Silhouette options and enable Optical Print & Cut. Set mark positions, print the registered sheet at actual size, then confirm it is loaded. Editing the project or marks requires a new print. XY corrections apply only in the app, in printed-sheet coordinates.

Print the current sheet at 100%, aligned to the top-left paper corner. Printer margins must leave all marks visible. Keep artwork 22 mm inside the marks. A fresh three-mark scan runs before each stage; failed scans never authorize cutting.

Advance material moves the loaded sheet with the tool raised and sets a new origin. It requires a clear path and confirmation of standstill afterwards. Use the plotter panel to load or eject. Optional return to origin runs after the final stage.

By default, check physical standstill and choose Done after transfer. Complete on device-ready status can finish each stage automatically after the final ready reply; it does not independently measure motor movement. Failures and Stop always keep observation required.

Example in Help: Optical Print & Cut

## 15 Connect and control the plotter

### From design to output

Materials covers adhesive and heat-transfer films, sticker media, paper, board, fabric and specialty sheets. Nominal thickness describes a stock example; edit it to match your sheet. Thickness not set means measure the stock first. Film references exclude the liner and may exclude adhesive; include all layers when checking tool clearance.

Selecting a material does not set cutting force, speed or blade depth. Set these for the selected plotter in the tool or object settings, or on the plotter panel. Use a small test cut to choose passes and cut depth; keep the backing intact for a kiss cut. Check mirroring for heat-transfer film.

New projects start with the current material on the Default layer. Assign any missing material in Edit layer before reviewing the job.

Review jobs in Prepare. Choose a job in Cut to preview its artwork and assembly marks, then press Start cutting. Confirm the installed material and complete the tool and mat checks before movement starts.

About application shows the current Free, Basic or Pro plan. This updates when the app receives a purchase or subscription change.

In Plotter connection, choose vendor, model and connection, then select a device and Connect. Device lists refresh automatically while disconnected and the app is visible; Refresh devices starts another search. Grant Bluetooth access when requested. For USB, choose Connect and allow Android access; the connection continues automatically. Protocol settings and FilmCut connection options are grouped below. Disconnect before changing the plotter. Connected confirms the link, not completed movement. Auto-connect uses the last successful connection for the selected plotter. USB requires Android permission and a uniquely identified device. Disconnect pauses retries. A job requires an explicit start.

FilmCut job G-code applies only to FilmCut. Saved Header and Footer commands remain available when you switch back; other plotters do not send them.

Choose the loaded size in Prepare → Cutting mat. Prepare warns when the mat exceeds the selected plotter’s known cutting width. Work area presets cover registered plotter widths; adjust the dimensions with Resize mat or save a custom mat. These sizes describe the usable design area, not the outside of a carrier mat.

In Mat library, tap a record to apply it. With large text or a short window, section icons switch between materials, tools and mats; the plus icon adds a custom record. Hold an icon for its name.

Machine control uses the same arrow pad for all plotters. Choose a jog distance: 0.1, 1, 5, 10, 50 or 100 mm, or the saved distance. Distance options stay in one row. Confirm the first manual action, then jog or lift/lower the tool without repeating that confirmation. FilmCut homing and work-origin changes always require separate confirmation. FilmCut pressure uses PWM, VEVOR Smart uses grams, Silhouette uses its native force scale, and HPGL/DMPL plotters use their panel settings. Manual pressure for VEVOR Smart 1–4 starts at 250 g and is adjustable within 250–500 g. On VEVOR Smart, Tool up requests a 0.025 mm carriage step left and an equal step right. Keep clearance on both sides of the carriage. On VEVOR models other than Smart, tool buttons request a small carriage step and return. Tool down may lift again at rest; later jogs use the requested tool state. After moving this plotter from its panel, reconnect before using app controls. Later jogs retain the tool state. FilmCut and Silhouette wait for controller readiness; VEVOR Smart and HPGL/DMPL require standstill confirmation when leaving a manual session. After Stop or an error, check the plotter before continuing. Stop sending cannot stop buffered HPGL/DMPL motion. Load material using the plotter panel.

Design creates the artwork. Prepare checks layout and tools. Cut contains the job preview and controls.

Inspect every tool stage and choose settings suitable for your material. Practise with the virtual plotter before using hardware.

Examples are learning designs, not calibrated material presets. Test a small scrap and check printed alignment before production.

Open Details for extra guidance. Help contains full lessons and editable examples.

Example in Help: One more chapter

### Roland CAMM-1 and DIY Plotters

Under Connection, choose Roland and the exact CAMM-1 CM, CX or PNC model. All eleven PNC profiles support a USB–RS-232 adapter. Match the panel’s serial settings and select MODE2 where available. A PNC-1100 was observed running with a crossed RS-232 cable and MODE2. Enter the measured usable area for the PNC-1000, PNC-1100 and PNC-1800. Use the Roland panel to set cutting speed and force.

For a midTbot ESP32, open DIY Plotters and select the installed Grbl_ESP32 or FluidNC firmware. Enter the measured drawing area and use the selected profile’s connection settings.

For a custom FluidNC build, select **DIY Plotters → Generic FluidNC**. Choose the Z drive configured in FluidNC and set the raised and lowered machine positions in millimetres. Set the settling time for a solenoid or the Z feed for a stepper. Use the measured area of your own mat and check the lift before running the first job.

In **Prepare**, open the motion preview to seek through each stage, see pen colours and check repeated passes. Use **Blade** to choose the knife-setting position. In **Layers**, tap the eye to show or hide a layer.

## 16 HPGL and DMPL setup and operation

### HPGL DMPL plotters

Home raises the tool and returns to the logical origin established for this connection. This can differ from the artwork corner. It does not seek a limit switch or restore an origin from before reconnecting. Home becomes available after a normal move or job establishes the frame and you confirm standstill. Confirm the plotter is stationary after Home.

Review the tool sequence before starting. Fit and confirm the first tool. After each stage, wait until all movement stops and confirm completion. The next tool stays visible in Cut: choose Change tool, fit it and confirm before starting its stage. Uploading data does not confirm finished motion. Keep the material in place during tool changes.

Box cuts keep their order. Consecutive operations with the same knife and settings run from one start. A settings change pauses the job so you can check the next stage with the knife still installed.

VEVOR KH, KI, SK, KW, X, Y and B models use one DMPL profile per model. Smart models keep their own protocol. Direct USB uses USB printer interface with XON/XOFF off by default; grant Android access. The same connection and movement handling applies to all these DMPL profiles. Choose the model again if an older HPGL profile is no longer listed. Check axes and prepare the job again. Set the actual loaded work area; an unspecified width is not a verified limit. HPGL/DMPL Machine control is available in Free. Starting a job requires Basic.

Draw a rectangle with a pen, measure X and Y between line centres, then enter both measurements. Keep controller scaling at 100%. Use the previous correction only if it was used for this test. New correction = test correction × requested / measured.

Use a pen in the cutting holder to draw the cross. Without moving the sheet or changing the origin, raise the pen and move the laser pointer to the cross centre. Confirm standstill after moving. The saved pointer offset is used only for manual laser alignment; ordinary cuts are not shifted.

In Plotter connection, choose vendor, model and connection, then select a device and Connect. Device lists refresh automatically while disconnected and the app is visible; Refresh devices starts another search. Grant Bluetooth access when requested. For USB, choose Connect and allow Android access; the connection continues automatically. Protocol settings and FilmCut connection options are grouped below. Disconnect before changing the plotter. Connected confirms the link, not completed movement. Auto-connect uses the last successful connection for the selected plotter. USB requires Android permission and a uniquely identified device. Disconnect pauses retries. A job requires an explicit start.

USB printer interface supports one-way and two-way raw connections. One-way connections disable XON/XOFF and buffer queries. If a device offers several interfaces, select the one documented for the plotter. Match its language; USB detection does not identify HPGL or DMPL. IEEE 1284.4 is unavailable; vendor-specific USB is limited to explicitly supported GCC devices. Use USB–serial for serial adapters.

After connecting through a USB printer interface, open USB device information to read the reported product, manufacturer, model and command languages. The optional IEEE 1284 Device ID query may be unavailable; the connection still works. These details do not uniquely identify a unit or verify its plotter language. Choose the model and language yourself.

For CE LITE-50, choose the Graphtec profile and USB. Set the plotter to GP-GL and match its step to the app. New connections default to 0.100 mm. Keep X forward and Y right. Match the design mat to the usable area of the loaded stock. With app settings enabled, set speed, acceleration and force in the tool record or Object properties and set condition priority to PROGRAM on the plotter. On profiles with saved panel conditions, check the tool assigned to the chosen condition.

On CE LITE-50, select Return to plot origin after cutting in the first start dialog. After the last tool stage, the plotter lifts the tool and moves to the job’s starting origin. Wait until this move ends before confirming completion.

For HPGL/DMPL, the project mat sets the cutting and Machine control bounds and the width used for axis conversion. Connection keeps protocol and transport settings. Match the loaded usable area to the project mat. Model limits are checked before movement.

Choose the loaded size in Prepare → Cutting mat. Prepare warns when the mat exceeds the selected plotter’s known cutting width. Work area presets cover registered plotter widths; adjust the dimensions with Resize mat or save a custom mat. These sizes describe the usable design area, not the outside of a carrier mat.

In Mat library, tap a record to apply it. With large text or a short window, section icons switch between materials, tools and mats; the plus icon adds a custom record. Hold an icon for its name.

Machine control uses the same arrow pad for all plotters. Choose a jog distance: 0.1, 1, 5, 10, 50 or 100 mm, or the saved distance. Distance options stay in one row. Confirm the first manual action, then jog or lift/lower the tool without repeating that confirmation. FilmCut homing and work-origin changes always require separate confirmation. FilmCut pressure uses PWM, VEVOR Smart uses grams, Silhouette uses its native force scale, and HPGL/DMPL plotters use their panel settings. Manual pressure for VEVOR Smart 1–4 starts at 250 g and is adjustable within 250–500 g. On VEVOR Smart, Tool up requests a 0.025 mm carriage step left and an equal step right. Keep clearance on both sides of the carriage. On VEVOR models other than Smart, tool buttons request a small carriage step and return. Tool down may lift again at rest; later jogs use the requested tool state. After moving this plotter from its panel, reconnect before using app controls. Later jogs retain the tool state. FilmCut and Silhouette wait for controller readiness; VEVOR Smart and HPGL/DMPL require standstill confirmation when leaving a manual session. After Stop or an error, check the plotter before continuing. Stop sending cannot stop buffered HPGL/DMPL motion. Load material using the plotter panel.

Plotters without relative jog use X and Y target coordinates with Move; these fields are targets, not a position readout.

In Machine control, Target coordinates are X and Y destinations. Open Details for coordinate guidance.

Skycut, USCutter and Teneth presets support basic cutting and pen jobs. Set the active tool, force and speed on the plotter. Camera alignment and automatic tool changes require additional model-specific support.

For HPGL devices with documented ESC.B support, enable Buffer control in Protocol settings. The connection must return decimal free-byte counts ending in CR. This replaces timed pacing with queries before blocks of up to 256 bytes, for cutting and Machine control. XON/XOFF remains available when supported. A full buffer is polled every 100 ms, for up to 60 seconds; a missing reply stops transfer after 5 seconds. Errors close the connection without replay. Free buffer space never confirms motion completion. Leave this option off for other devices and DMPL.

In Generic Cut, the percentage measures data sent, not completed motion. After all data is sent, an activity bar stays visible while waiting for cutting to finish. Confirm completion only after the plotter has finished all motion. An interrupted or restored job is marked unconfirmed. No elapsed-time estimate or incoming byte automatically completes a job.

Choose the exact vendor and model, or Generic with HPGL or DMPL when no preset is listed. Named presets define language, scale and available connections; they do not identify the attached device. Graphtec includes Craft Robo with its own connection workflow. VEVOR Smart uses its own protocol; KH, KI and SK presets use the language shown for that model. Match the plotter panel settings shown in Protocol settings. Set the loaded working area, tool, force and speed on the plotter. USB availability depends on the selected model. Choose one of its available connections.

For named HPGL/DMPL profiles, check Coordinate axes before moving. These are the positive command directions viewed from the front: forward means away along the feed axis. Presets use documented axes where available; otherwise choose explicitly. Match the origin on the device and turn off device rotation, mirroring and scaling. Check a small pen-up movement before a job. Serial requires a supported USB–serial adapter; other options use a transparent SPP adapter or raw TCP bridge.

For HPGL/DMPL, enable XON/XOFF or ESC.B only when the device and connection support it, and set the transfer rate for the buffer. Machine control uses the shared jog and tool-lift controls. Stop sending closes the link; stop buffered motion on the plotter panel. Confirm standstill after a job or when leaving manual control. Each tool stage starts separately; interrupted jobs never resume automatically.

Example in Help: HPGL / DMPL plotters

## 17 Silhouette and AutoBlade

### Silhouette Craft Robo first job

In Plotter connection, choose vendor, model and connection, then select a device and Connect. Device lists refresh automatically while disconnected and the app is visible; Refresh devices starts another search. Grant Bluetooth access when requested. For USB, choose Connect and allow Android access; the connection continues automatically. Protocol settings and FilmCut connection options are grouped below. Disconnect before changing the plotter. Connected confirms the link, not completed movement. Auto-connect uses the last successful connection for the selected plotter. USB requires Android permission and a uniquely identified device. Disconnect pauses retries. A job requires an explicit start.

Machine control uses the same arrow pad for all plotters. Choose a jog distance: 0.1, 1, 5, 10, 50 or 100 mm, or the saved distance. Distance options stay in one row. Confirm the first manual action, then jog or lift/lower the tool without repeating that confirmation. FilmCut homing and work-origin changes always require separate confirmation. FilmCut pressure uses PWM, VEVOR Smart uses grams, Silhouette uses its native force scale, and HPGL/DMPL plotters use their panel settings. Manual pressure for VEVOR Smart 1–4 starts at 250 g and is adjustable within 250–500 g. On VEVOR Smart, Tool up requests a 0.025 mm carriage step left and an equal step right. Keep clearance on both sides of the carriage. On VEVOR models other than Smart, tool buttons request a small carriage step and return. Tool down may lift again at rest; later jogs use the requested tool state. After moving this plotter from its panel, reconnect before using app controls. Later jogs retain the tool state. FilmCut and Silhouette wait for controller readiness; VEVOR Smart and HPGL/DMPL require standstill confirmation when leaving a manual session. After Stop or an error, check the plotter before continuing. Stop sending cannot stop buffered HPGL/DMPL motion. Load material using the plotter panel.

Cut keeps a large preview visible. Edit tools and passes in Object properties. Advanced settings contains mat settings, optical registration, return to origin and device-ready completion.

For Bluetooth LE, enable Bluetooth in Android and choose Bluetooth LE in Connection. Device lists refresh automatically and keep your selection until you change the model or connection. Choose Refresh devices to grant access or search again. Choose USB in Connection to search USB devices only. Initial BLE error 133 allows up to three connection attempts. Later failures never replay commands or resume a job.

Mark settings are saved with the project. Reopening Cut requires printing and confirming the current sheet again; alignment and loading confirmations are never restored automatically.

Optical Print & Cut omits the blade-setting stroke at the mat origin and cut-only mirroring so paths match the printed sheet. Ordinary jobs keep their existing settings.

In Cut, open Advanced settings, then Silhouette options and enable Optical Print & Cut. Set mark positions, print the registered sheet at actual size, then confirm it is loaded. Editing the project or marks requires a new print. XY corrections apply only in the app, in printed-sheet coordinates.

Print the current sheet at 100%, aligned to the top-left paper corner. Printer margins must leave all marks visible. Keep artwork 22 mm inside the marks. A fresh three-mark scan runs before each stage; failed scans never authorize cutting.

Advance material moves the loaded sheet with the tool raised and sets a new origin. It requires a clear path and confirmation of standstill afterwards. Use the plotter panel to load or eject. Optional return to origin runs after the final stage.

By default, check physical standstill and choose Done after transfer. Complete on device-ready status can finish each stage automatically after the final ready reply; it does not independently measure motor movement. Failures and Stop always keep observation required.

Silhouette changes force and speed between objects in the same tool stage. Passes repeat each outline automatically. Tool, holder, depth and process-order changes can require separate stages.

Objects use their assigned tool settings where supported by the selected model. Turn off Use tool defaults in Object properties to override them. Other models keep their saved values. HPGL/DMPL profiles use force and speed from the plotter panel; Object properties hides these values and the switch. Inspect or change assigned tool settings in Object properties.

Objects keep their assigned tool snapshot. After editing a library tool, select its updated record in Object properties.

AutoBlade is available for knife stages on Cameo 3, 4, 5 and Portrait 2, 3, in holder 1 only. Enable it in the tool or object settings and choose depth 0–10. This scale is not millimetres.

Cameo 4, Cameo 5 and Portrait 3 must report AutoBlade before adjustment. Empty, unknown or different tools block the job. On Cameo 3 and Portrait 2, confirm that AutoBlade is installed before starting.

Blade adjustment is followed by a readiness check before cutting paths. Stop can interrupt this wait. After a lost connection the adjustment is never replayed automatically.

Silhouette / Craft Robo supports pens, manual blades and AutoBlade on selected models. Cameo and Portrait offer optical Print & Cut.

Choose the exact model in Connection. All listed models support USB; Cameo 3–5 and Portrait 2–3 also offer Bluetooth LE. Load and unload material using the plotter controls.

The app polls ready/busy/unloaded status between small batches. After the last ready reply, check the result and choose Done. An interrupted job is never resumed or resent automatically. Stop requests a reset; always verify physical standstill.

Example in Help: Silhouette / Craft Robo first job

## 18 VEVOR Smart workflows

### VEVOR Smart first job

Smart4 can use Bluetooth SPP or USB with an OTG connection. USB is a separate raw PLT connection: grant Android access, confirm the loaded mat and start explicitly. Written bytes do not confirm completed movement. Wait for the plotter to stop before confirming completion. USB support is limited to the identified Smart4 interface; Smart1–3 use Bluetooth.

In Cut, open Advanced settings for Use app force and speed and Unload mat.

In Plotter connection, choose vendor, model and connection, then select a device and Connect. Device lists refresh automatically while disconnected and the app is visible; Refresh devices starts another search. Grant Bluetooth access when requested. For USB, choose Connect and allow Android access; the connection continues automatically. Protocol settings and FilmCut connection options are grouped below. Disconnect before changing the plotter. Connected confirms the link, not completed movement. Auto-connect uses the last successful connection for the selected plotter. USB requires Android permission and a uniquely identified device. Disconnect pauses retries. A job requires an explicit start.

Machine control uses the same arrow pad for all plotters. Choose a jog distance: 0.1, 1, 5, 10, 50 or 100 mm, or the saved distance. Distance options stay in one row. Confirm the first manual action, then jog or lift/lower the tool without repeating that confirmation. FilmCut homing and work-origin changes always require separate confirmation. FilmCut pressure uses PWM, VEVOR Smart uses grams, Silhouette uses its native force scale, and HPGL/DMPL plotters use their panel settings. Manual pressure for VEVOR Smart 1–4 starts at 250 g and is adjustable within 250–500 g. On VEVOR Smart, Tool up requests a 0.025 mm carriage step left and an equal step right. Keep clearance on both sides of the carriage. On VEVOR models other than Smart, tool buttons request a small carriage step and return. Tool down may lift again at rest; later jogs use the requested tool state. After moving this plotter from its panel, reconnect before using app controls. Later jogs retain the tool state. FilmCut and Silhouette wait for controller readiness; VEVOR Smart and HPGL/DMPL require standstill confirmation when leaving a manual session. After Stop or an error, check the plotter before continuing. Stop sending cannot stop buffered HPGL/DMPL motion. Load material using the plotter panel.

After the final tool stage, VEVOR receives PU0,0;PG; to return and eject the mat. Keep the mat clear and confirm Done only when movement has stopped.

VEVOR Bluetooth sends up to 30 commands per packet. CRC errors or missing replies allow three retries, after pauses of 0.5, 1 and 2 seconds. USB uses bounded raw writes and never repeats a block after an uncertain write. Transfer progress does not confirm finished motion; inspect the result after an interrupted transfer.

The outline has details smaller than the plotter resolution. Simplify or enlarge the artwork and review again.

After restarting with an unconfirmed operation, you can continue designing. Choose Check previous plotter operation, then Done in Cut after observing that the plotter is stationary. Cutting and changing plotters stay blocked until confirmation; no job is resumed.

To switch an idle connected VEVOR, choose Change plotter beside the vendor and model selectors. This disconnects and pauses auto-connect so you can select another plotter.

Use app force and speed in Cut is on by default. It sends object/tool force and speed. Turn it off to use the plotter settings; neither FS nor VS is sent. Speed is mm/min divided by 60, rounded to whole mm/s: 2500 becomes VS42. Allowed input is 600–18000 mm/min.

Connect once to remember the Bluetooth identity and model. Auto-connect works in the foreground and never restarts a job. Disconnect pauses automatic attempts.

Choose the original 12 × 12 or 12 × 24 inch VEVOR mat in Prepare. The profiles use 304.8 × 304.8 mm and 304.8 × 609.7 mm. Smaller custom work areas use the smallest original profile that contains them.

Review jobs in Prepare. Choose a job in Cut to preview its artwork and assembly marks, then press Start cutting. Confirm the installed material and complete the tool and mat checks before movement starts.

Pressure and passes use object or tool settings. VEVOR rates the right holder at 10–500 gf and the left at 50–500 gf. FS values still require a material test.

Press Start cutting and confirm the tool, mat and origin. A material-test check appears only when the selected process requires it.

Smart 1 and 2 use physical feed and start keys. If prompted, press the key on the machine, then confirm in the app. Unknown material status never means unloaded.

If material status is unknown, check the machine and choose Check mat to query it again. The app does not repeat setup or send an automatic stop. A lost connection, timeout or rejected setup blocks the job and requires observation.

Load the mat using the plotter controls. To unload, connect while the plotter is stationary and choose Unload mat in Cut. Keep the mat clear, watch it move, then choose Done when it is out and the plotter is stationary.

Stop can interrupt cutting or mat ejection while movement may continue. Choose Done after checking the plotter is stationary. Healthy connections stay open; interrupted sessions reconnect only after observation.

The percentage shows acknowledged Bluetooth data or written USB data, not executed cutting. A full transfer does not prove the plotter has finished. Confirm completion after observing the machine.

Install knives in the right holder (R). Pens, scoring and engraving tools use the left holder (L). The app selects the holder automatically for each tool stage; confirm the fitted tool before starting that stage.

In a short window, scroll the form to reach its actions. Keyboard entry keeps the same draft.

Example in Help: VEVOR Smart first job

## 19 Help and plotter support

### Plotter support

Open More, then Report a plotter problem or Request a new plotter. Select the affected plotter before creating a problem report. Reports use the current app session; collect one soon after a failure.

Describe the problem, expected result and steps to reproduce it. The report can include the selected plotter and recent connection metadata. It does not run a device test.

Session diagnostics can include the model, transfer progress and USB–serial modem inputs such as CTS when the port opens. Device addresses, raw traffic and artwork are excluded.

Attaching the full project is off by default. The complete project may contain names, text, photos and imported artwork. Attach it only if you want support to receive it.

Enter the manufacturer and exact model from the label. Add available connections, firmware and a manual link if known. A request does not enable the plotter automatically.

Review the report, then save it or share it with support by email. Nothing is uploaded automatically. Choose your email app and check the recipient and attachment before sending.

For a repeatable test, open a bundled example on a clear mat and follow its lesson. Reporting itself never sends commands or restarts a job. A saved report has not been sent; sharing opens another app where you complete sending.

Example in Help: HPGL / DMPL plotters
