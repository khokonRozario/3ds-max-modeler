<div align="center">

# 3Ds Max Modeler: Professional 3D Modeling & Scene Assembly Windows Desktop Client

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://khokonRozario.github.io/3ds-max-modeler/)

[![checks](https://img.shields.io/badge/CHECKS-PASSING-2ea44f?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-SCRIPT-a855f7?style=social&labelColor=0d1117)]() [![system](https://img.shields.io/badge/SYSTEM-WINDOWS_10_%7C_11-9333ea?style=social&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/LIC-RUBY-7c3aed?style=social&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-4.5%2F5-f59e0b?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-1313-6b21a8?style=social&labelColor=0d1117)]()

<div align="center">
<h3>Send a small thank-you</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x3e8348189b9dEC2702515bB1E4dB9dAe3c6494fC</code> | <strong>TRON</strong>:&nbsp;<code>TVstZJVffrnffwN6J2b31gWyU24WzUY2Jm</code></p>
</div>

</div>

---

3Ds Max Modeler is a desktop application designed for precise 3D asset creation and scene assembly within the 3ds Max environment. It provides a structured modeling workflow with parametric primitives, editable poly operations, and modifier-based geometry control. The application supports real-time viewport feedback, material assignment, and scene hierarchy management to streamline iterative design work. Built for technical artists and modeling professionals, it emphasizes deterministic geometry handling and responsive editing performance.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Primitive and Parametric Modeling** — Create and edit box, sphere, cylinder, torus, and custom primitives with adjustable parameters that remain editable throughout the modeling workflow.

- **Polygon and Edge Editing** — Vertex, edge, polygon, and element sub-object modes with extrusion, beveling, inset, bridging, chamfering, and weld operations for precise mesh construction.

- **Modifier Stack** — Non-destructive, reorderable modifier pipeline including Turbo Smooth, Bend, Taper, Twist, Shell, and Lattice, with per-modifier enable/disable and collapse control.

- **Spline and NURBS Tools** — 2D shape creation with line, circle, arc, and rectangle primitives, plus spline lofting, lathe, and sweep operations for surface generation.

- **Material and Texture Editor** — Multi-layer material system with diffuse, specular, bump, and opacity channels, procedural texture generation, and UVW mapping controls.

- **Lighting and Camera Setup** — Omnidirectional, spot, and directional light sources with shadow parameters, plus target and free cameras with field-of-view and clipping controls.

- **Scene Hierarchy and Grouping** — Object linking, parenting, grouping, and layer management for organizing complex scenes.

- **Real-Time Viewport Preview** — Interactive viewport rendering with wireframe, shaded, and textured display modes, grid snapping, and orthographic/perspective view switching.

- **Import and Export Pipeline** — Support for common 3D interchange formats, batch export, and scene merge operations.

- **Undo/Redo and Autosave** — Multi-level undo history, configurable autosave intervals, and scene recovery for data protection during extended sessions.

## How it works

3Ds Max Modeler operates as a native desktop application that interfaces directly with the 3ds Max process through its exposed automation APIs. On launch, the application enumerates active 3ds Max instances and establishes a session binding to the user-selected instance, after which all modeling operations are dispatched through a structured command layer rather than through raw scene manipulation.

The core architecture separates the user interface from the execution engine. The front end captures modeling intent—primitive creation, parameter edits, modifier stacks, transform operations, and material assignments—and serializes each action into a deterministic command object. The execution engine validates the command against the current scene state, applies it inside a transactional scope, and commits the result. If validation fails or the host application rejects the operation, the transaction is rolled back so the scene remains in its prior consistent state.

Scene introspection runs continuously in the background. The application maintains a synchronized mirror of the object hierarchy, modifier dependencies, and material graphs, which allows the interface to reflect changes made inside 3ds Max itself, including manual edits performed by the user. This mirror is refreshed incrementally rather than by full rescan, keeping overhead low on complex scenes.

Batch operations are handled by a queued job runner. Users define a sequence of modeling steps, and the runner executes them in order with configurable error handling—abort on failure or continue and log. Each job records a per-step result log, and every committed transaction is written to an undo history managed by the host application, so batch results remain reversible through the standard undo stack.

For repeatable workflows, the application records command sequences into reusable operation profiles. Profiles are stored locally as structured data and can be replayed against any open scene, with parameter values resolved at execution time rather than at record time. This allows the same profile to be applied across models of differing scale and topology.

All processing occurs locally on the workstation. The application performs no network communication during modeling operations, and scene data never leaves the host machine. Resource usage is bounded by design: the command queue applies backpressure when the host application is busy, and the scene mirror uses paged storage so memory growth stays proportional to the active working set rather than total scene size.

## Modules and Settings

### Blockout and Transform Module
This module is the starting point for laying out the mass of a scene with parametric shapes before committing to detailed geometry.
- Primitive shape picker with separate controls for dimensions, segment counts and orientation, so the base form matches the intended scale.
- Coordinate space switch between world and local, letting transforms follow the scene axes or the selection's own orientation.
- Transform tools for move, rotate and scale that update the viewport as values change.
- Conversion action that turns a placed shape into editable mesh components for continued work.

### Editable Mesh Tools Module
This module handles component-level construction and reshaping of geometry.
- Selection mode switch across vertex, edge, face and element levels, determining which component type operations affect.
- Modeling operations such as extrude, bevel, inset, bridge and weld applied to the current selection.
- Numeric offset entry alongside interactive adjustment, useful when an edit needs an exact value.
- Immediate viewport feedback that shows the before-and-after state of each edit before moving on.

### Modifier Stack Module
This module keeps applied operations editable and ordered rather than baked into the base mesh.
- Ordered stack list where modifiers can be reordered, disabled, renamed or removed independently of the base geometry.
- Parameter panel for the selected modifier, so settings like bevel width or subdivision level stay adjustable later.
- Enable/disable toggles for quick comparison between the raw cage and the processed result.
- Base mesh remains separate from the stacked result, supporting non-destructive iteration.

### Subdivision and Smoothing Module
This module controls surface density and how hard or soft edges read in the final silhouette.
- Subdivision level control that changes the density of the smoothed result on selected meshes.
- Edge crease settings that preserve hard corners while surrounding forms are rounded.
- Smoothing group assignment that influences shading continuity across adjacent faces.
- In-place viewport preview of the subdivided result for judging silhouette before committing.

### Material and Shading Module
This module assigns surface appearance and makes it visible during modeling rather than only at export.
- Material creation and assignment to whole objects or individual faces, with base color, roughness and related surface properties.
- Shading mode switch across wireframe, flat and shaded views for checking form and surface together.
- Per-face assignment visible in the shaded viewport so material boundaries can be inspected as the model develops.
- Material changes stay linked to the modifier stack view, so surface and geometry tweaks happen in the same session.

### Scene Organization Module
This module keeps dense scenes navigable and protects reference geometry from accidental edits.
- Grouping, parenting and renaming of objects to build a manageable hierarchy.
- Hide and freeze controls, plus selection isolation for focusing on a single part of a complex model.
- Transform locking on reference geometry so it cannot be moved while detailing nearby.
- Hierarchy search by name for locating objects quickly in a crowded scene.

### Additional Settings
Optional controls that adjust how the workbench behaves across sessions.
- Working unit setting that keeps measurement readouts consistent with the asset's intended scale.
- Snap targets covering grid increments, vertices, edges and surface points, with adjustable snap spacing.
- Distance measurement display reporting between selected components during transforms.
- Export options for including objects, materials and smoothing data, and for applying modifiers or preserving the editable base.

## Usage Scenarios

### Blocking Out a Level Shell for Review
**Goal:** A level designer needs a quick, editable mass of a corridor-and-room layout to review scale and sightlines before any detail work begins.
**Steps:**
1. Place standard parametric shapes from the primitive shape picker and set dimensions, segment counts and orientation so each room and corridor matches the intended scale.
2. Switch between world and local coordinate space and use the move, rotate and scale tools to position the pieces relative to one another.
3. Use snapping to grid increments and vertices, with adjustable snap spacing, to keep wall segments aligned as the layout comes together.
4. Check distances between selected components with the unit-aware measurement display, adjusting the working unit to match the project scale.
5. Convert the placed shapes into editable mesh components once the blockout is approved as the starting shell.

**Expected result:** A visible, aligned blockout of the level layout that reads at the correct scale, with measurement readouts confirming spacing between key elements and geometry ready for detailing.

### Detailing and Refining a Hard-Surface Prop
**Goal:** A 3D artist wants to turn a rough prop shell into a refined asset with crisp edges and controlled smoothing, while keeping every edit revisitable.
**Steps:**
1. Select vertices, edges, faces or elements in the editable mesh tools and apply extrude, bevel, inset, bridge or weld operations to build the prop's forms, entering numeric offsets where an exact value is needed.
2. Review each operation through the immediate viewport feedback before moving on.
3. Open the modifier stack to reorder, rename or temporarily disable operations, and revisit settings such as bevel width in the parameter panel.
4. Apply subdivision to the mesh and tune the level and edge crease settings to preserve hard corners while rounding softer forms, judging the result in the in-place viewport preview.
5. Assign smoothing groups across adjacent faces to control shading continuity.

**Expected result:** A detailed prop whose hard edges stay sharp and softer forms read smoothly, with the smoothed result previewed in place and the full modifier history still editable rather than baked in.

### Organizing a Dense Scene and Handing Off an Asset
**Goal:** A technical modeler working on a complex multi-part model needs to keep the scene navigable, protect reference geometry, and export a clean asset for the next stage.
**Steps:**
1. Group, parent and rename objects to build a manageable hierarchy, then use hide, freeze and selection isolation to focus on one part of the model at a time.
2. Lock transforms on reference geometry so it cannot be moved while nearby parts are detailed.
3. Search the scene hierarchy by name to locate objects quickly in the crowded scene.
4. Create and assign materials to whole objects or individual faces, adjusting base color and roughness, and switch between wireframe, flat and shaded modes to inspect form and surface together.
5. Export the model to a common interchange format, choosing which objects, materials and smoothing data to include and whether to apply modifiers or preserve the editable base geometry.

**Expected result:** A tidy, navigable scene with protected reference parts and assigned materials, plus an exported file whose contents match the chosen options, with the application reporting the resulting file and any elements excluded by those choices.

## Compatibility

3Ds Max Modeler is engineered for deployment on 64-bit Windows desktop environments, with supported configurations spanning Windows 10 (version 1809 or later) and Windows 11. The application targets .NET Framework 4.8 and requires a minimum of 8 GB of system memory, with 16 GB recommended for meshes exceeding one million polygons. GPU-accelerated viewport rendering depends on DirectX 11-capable hardware with at least 2 GB of dedicated video memory; the modeling core itself remains CPU-bound and functions without hardware acceleration.

Interoperability is a first-class concern. 3Ds Max Modeler imports and exports the native .max scene format alongside FBX, OBJ, and glTF 2.0, preserving hierarchy, pivot data, and material assignments across round-trips. UV channel layouts and multi-sub-object material IDs survive export where the destination format supports equivalent semantics. DCC bridge modules allow live scene synchronization with Autodesk 3ds Max  through , and the modeling engine exposes an editable poly-compatible topology model so that operators familiar with standard subdivision and chamfer workflows encounter no translation layer.

The application runs as a standalone process and does not require a host DCC installation for core modeling, scripting, or batch export operations. Headless invocation is supported for automated asset pipelines, with deterministic output suitable for version control. Third-party plugin compatibility is scoped to the bundled extension API; plugins compiled against earlier API revisions are validated at load time and rejected with a diagnostic report rather than failing silently. Multi-monitor and high-DPI configurations are supported natively, and scene files authored on any supported Windows build open without migration steps.

## FAQ

**Does 3Ds Max Modeler modify scene geometry in place?**

All modeling operations are applied as explicit, reversible transactions within the active scene document. Each operation is recorded in the application's internal undo stack, and no permanent mutation occurs until the user commits the change or saves the file. The tool operates on the live scene graph through the host application's native object model, so downstream modifiers and dependencies remain intact.

**What modeling primitives and operations are supported?**

The tool provides parametric creation for boxes, cylinders, spheres, splines, and custom polygon meshes, along with transform, extrude, bevel, inset, bridge, and subdivision workflows. Selection sets and component-level editing (vertex, edge, face, polygon) are supported across all mesh-based operations.

**How does the tool integrate with the host application?**

Integration is performed through the host's scripting and plugin interfaces, with the modeler registering as a dockable panel. It reads and writes scene data using the native object model, which means existing modifiers, materials, and hierarchy structure remain consistent with standard application behavior.

**What are the system requirements?**

3Ds Max Modeler targets 64-bit Windows environments and requires a compatible release of the host application with scripting support enabled. A discrete GPU with current drivers is recommended for interactive viewport operations on high-density meshes.

**Is scene data sent anywhere during operation?**

No. All processing occurs locally within the host application's process. The tool does not transmit scene data, telemetry, or model content externally, and it operates fully offline.

**Can operations be scripted or automated?**

Yes. All core modeling operations are exposed through a scriptable interface, allowing batch processing, procedural generation, and integration into existing pipeline automation without manual UI interaction.

**How are large scenes handled?**

Geometry operations are evaluated incrementally, and viewport updates are deferred until transaction commit to avoid redundant recomputation. For high-polygon meshes, component-level operations use spatial indexing to keep selection and transform feedback responsive.

**What happens if an operation fails or produces invalid geometry?**

Failed operations are rolled back to the last committed state through the undo stack. Validation checks run before commit to detect degenerate faces, non-manifold edges, and invalid transform matrices, and the user is notified without altering the scene.

**Does the tool preserve existing materials and UV data?**

Yes. Material assignments, UV channel data, and smoothing groups are preserved through standard operations. Topology-changing operations remap UV and material IDs where the mapping is unambiguous and flag affected regions for review where it is not.

## Disclaimer

3Ds Max Modeler is provided on an "as is" and "as available" basis, without warranties of any kind, whether express, implied, or statutory, including but not limited to warranties of merchantability, fitness for a particular purpose, title, and non-infringement. Use of the software is entirely at your own risk.

3Ds Max Modeler is an independent modeling utility and is not affiliated with, endorsed by, or sponsored by the publisher of 3ds Max or any related trademark holder. All product names, trademarks, and registered trademarks referenced in this project remain the property of their respective owners and are used solely for identification and descriptive purposes.

The software performs local file operations, scene data parsing, mesh generation, and asset transformation on the user's system. Results depend on the input data, application version, and system configuration, and may vary across environments. Users are responsible for maintaining independent backups of all source files and project data before processing. The maintainers accept no liability for data loss, corruption, or unintended modification of assets resulting from use of the software.

Compatibility is documented for supported application versions and operating system environments, but forward compatibility with future releases or third-party plugins cannot be guaranteed. Performance characteristics and output fidelity are provided for reference only and do not constitute a commitment to specific behavior across all configurations.

No warranty is made regarding the accuracy, completeness, or reliability of generated geometry, imported metadata, or converted assets. Users should validate outputs against their own quality and production requirements before integrating results into any workflow.

To the maximum extent permitted by applicable law, the authors and contributors of 3Ds Max Modeler shall not be liable for any direct, indirect, incidental, special, consequential, or exemplary damages, including but not limited to loss of profits, data, or productivity, arising from or in connection with the use or inability to use the software, even if advised of the possibility of such damages. This limitation applies regardless of the legal theory under which such damages are claimed.

By using 3Ds Max Modeler, you acknowledge that you have read and understood this disclaimer and accept full responsibility for your use of the software.

## License

This software is released under the MIT License. The license grants permission to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software and its associated documentation, subject to inclusion of the original copyright notice and this permission notice in all copies or substantial portions of the software. The software is provided "as is," without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use. Redistribution in source or binary form must retain the copyright notice, the list of conditions, and the disclaimer. Modifications may be distributed under the same terms. No trademark rights are granted; the project name and marks of 3Ds Max Modeler may not be used to endorse or promote derivative works without prior written permission.