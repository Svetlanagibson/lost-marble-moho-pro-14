<h1 align="center">Lost Marble Moho Pro 14 - 2D Vector Animation Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1f6feb?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Lost Marble Moho Pro 14 - vector animation software, bone rigging, smart mesh deform, frame-by-frame drawing, motion tracking</i></p>

<p align="center"><img src="./assets/cover.png" alt="Lost Marble Moho Pro 14 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">⬇️ PowerShell Setup Button</h2>

<p align="center">
  <a href="https://svetlanagibson.github.io/lost-marble-moho-pro-14/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added a physics bounce solver for bone chains that supports friction, gravity scale, and wind force per layer in the Physics panel.
* Fixed Smart Mesh deform artifacts that appeared on shapes with more than one closed contour after a cage point was moved with the Transform Points tool.
* Improved viewport redraw speed by roughly 35 percent on high-DPI monitors when the Display Quality is set to Smooth.
* Added .PSD and .AI import support that reads layer names and blend modes into the Layers panel without an intermediate export step.
* Removed the legacy 32-bit renderer, so the Windows install now ships a single 64-bit executable and its bundled codecs.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 14.3.0 | 2026-02-18 | Bone physics solver, faster high-DPI redraw, PSD/AI layer import |
| 14.2.1 | 2026-01-09 | Mesh curvature fix, timeline scrub accuracy, 64-bit tooling cleanup |
| 14.2.0 | 2025-11-21 | Motion tracking on mask layers, new stroke profiles, SVG export options |
| 14.1.2 | 2025-10-02 | Sound sync drift fix, brush lag on large canvases, crash on autosave |
| 14.1.0 | 2025-08-14 | Frame-by-frame drawing layer improvements, group blend modes |

## Core features

* Bone rigging with hierarchical chains, constraints, and pin bones driven from the Bone Tools toolbar.
* Smart Mesh deform that warps vectors and bitmaps through a per-shape control cage with adjustable bend points.
* Frame-by-frame drawing on dedicated layers with onion skinning, stroke smoothing, and pressure input.
* Physics and dynamics for bone chains, point motion, and particle layers, editable directly in the Physics panel.
* Motion tracking that follows points or regions in imported video and writes keys onto any layer transform.
* Vector and bitmap layer support in one document, including .PSD and .AI import and SVG and PNG sequence export.
* Timeline with keyframe interpolation types, easing presets, and a motion graph editor for per-channel curves.
* Standalone .moho project format plus lighter .mohoproj exchange files for sharing rigs between machines.

## Migration from previous versions

Version 14 stores projects in the .moho format introduced in 13.x, and the loader reads both .moho and older .anme files on open. The 32-bit renderer has been retired, so scripts and preview presets that called the legacy output pipeline need to be recreated against the 64-bit renderer. Custom shortcuts and workspace layouts moved from the registry into per-user `.xml` files under Documents, and any dynamic stick figures saved with the old physics model are converted when opened but will keep their pre-14 motion until the physics solver is re-run. Layer blend modes and tint values carry over unchanged.
​
Back up your tools, brushes, and shortcut folders from the previous install before upgrading, then install 14.3.0 over the existing version. On first launch, use File > Import > Import Preferences to pull shortcuts and workspace settings from the old XML export if you kept one. Existing projects open directly; save them under a new name to keep a pre-14 copy for comparison.
​
## FAQ

### Does Moho Pro 14 still open my old .anme projects?

Yes. The .moho loader accepts .anme files from earlier versions, and rigs with bone sets, smart meshes, and switch layers convert on load. Save the converted file as .moho to keep the new structure.

### Can I run the 64-bit build on an older Windows 10 machine?

The installer requires a 64-bit Windows 10 or 11 system with a DirectX 11 capable GPU. Machines that ran the 32-bit build will still install, but very old integrated graphics may fall back to a lower display quality setting.

### How do the new physics bone constraints interact with existing switch layers?

Physics acts on the bone chain in the layer it is assigned to, so a switch layer's visibility rules still apply first. Enable physics on the individual bone layers inside the switch if you want each drawing to move on its own.

### Where are my brushes and shortcut sets stored after the upgrade?

Brushes live in your user Documents folder under the Moho Pro 14 directory, and shortcuts are in the workspace `.xml` files beside them. Copy both folders from the previous version's directory to carry them forward.

## Notes

Moho Pro is a product of Lost Marble. Windows is a trademark of Microsoft Corporation. Feature names, menu labels, and file formats referenced here are those of the Lost Marble Moho Pro 14 release for Windows 10 and 11.

<!-- m:545c5941da -->

