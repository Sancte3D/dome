# AGENTS.md

## Cursor Cloud specific instructions

This repository contains a **Blender extension** (addon) for creating geodesic dome objects. It targets **Blender 4.2+** using the modern extension manifest format (`blender_manifest.toml`).

### Project Structure
- `blender_manifest.toml` — Extension metadata (replaces legacy `bl_info`)
- `__init__.py` — Entry point: registers operators and menus
- `third_domes_panel_271.py` — Main operator with all UI properties and execute logic
- `vefm_271.py` — Core mesh/vertex/edge/face data structures
- `forms_271.py` — Parametric form generators (grid, cylinder, parabola, torus, sphere)
- `geodesic_classes_271.py` — Geodesic polyhedra classes (tetra, octa, icosahedron variants)
- `add_shape_geodesic.py` — Shape key helper operator

### Development Notes
- This is a pure Python addon with **no external dependencies** — no `pip install` or build step needed.
- The addon cannot be imported/tested outside of Blender (it depends on `bpy`, `bmesh`, `mathutils`, `bpy_extras`).
- To test changes: install in Blender via Preferences → Add-ons → Install from Disk, then enable the extension.
- Syntax validation can be done with `python3 -m py_compile <file>.py` for each source file.
- The extension zip can be built with: `zip -r geodesic_domes.zip blender_manifest.toml __init__.py vefm_271.py forms_271.py geodesic_classes_271.py third_domes_panel_271.py add_shape_geodesic.py`

### Key API Details
- Minimum Blender version: 4.2.0 (set in `blender_manifest.toml`)
- The addon registers under `VIEW3D_MT_mesh_add` menu
- Main operator: `mesh.generate_geodesic_dome`
