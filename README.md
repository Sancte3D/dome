# Geodesic Domes - Blender Extension

A Blender extension for creating geodesic dome type objects.

## Features

- Geodesic spheres based on Icosahedron, Octahedron, and Tetrahedron
- Triangular, Hexagonal, and Star face options
- Grid, Cylinder, Parabola, Torus, and Sphere primitives
- Superformula deformation parameters
- Struts and Hubs for edge/vertex decoration
- Face panel customization with multiple styles

## Compatibility

- **Blender 4.2 LTS** and newer (including Blender 5.1+)
- Uses the modern Blender extension manifest format (`blender_manifest.toml`)

## Installation

### From Blender Extensions Platform

1. Open Blender Preferences → Get Extensions
2. Search for "Geodesic Domes"
3. Click Install

### Manual Installation

1. Download or clone this repository
2. In Blender: Edit → Preferences → Add-ons → Install from Disk
3. Select the folder or zip file containing this extension

### Building the Extension Zip

```bash
zip -r geodesic_domes.zip blender_manifest.toml __init__.py vefm_271.py forms_271.py geodesic_classes_271.py third_domes_panel_271.py add_shape_geodesic.py
```

## Usage

After installation, access the addon from: **3D Viewport → Add → Mesh → Geodesic Dome**

## Credits

- Original addon by Andy Houston
- Contributed to by PKHG, Meta Androcto, Noctumsolis, Lijenstina, Spivak Vladimir (cwolf3d)

## License

GPL-2.0-or-later
