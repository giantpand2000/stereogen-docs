---
layout: page
title: StereoGen 0.2.0 Release Notes
permalink: /releases/0.2.0/
lang: en-US
---

# StereoGen 0.2.0 Release Notes

StereoGen 0.2.0 is a Microsoft Store feature update centered on the focused
Depth Map → Texture → Stereogram workflow.

## New in this release

- An expanded Depth Map sidebar can generate depth from text, built-in shapes,
  and OBJ/GLB/GLTF models, with geometry, canvas, depth-range, and blur controls.
- An expanded Texture sidebar adds configurable random-dot textures and preset
  scatter textures with multi-element, distribution, transform, and color controls.
  Each successful built-in texture generation selects its compatible renderer
  once: Modern for Random/Scatter and Mapped Texture for Model output.
- When the current depth map was generated from a 3D model, a Model tab can
  output a perfectly aligned transparent outline or material image. Position,
  rotation, and canvas settings stay on the Depth Map tab; the Texture tab only
  exposes outline styling or flat/model-texture material choices.
- A viewing-setup calculator derives Parallax, Depth factor, and perspective
  Curve `k` from screen DPI, eye separation, viewing distance, and near/far depth.
- Linear and perspective convex depth mappings are available; `k` changes the
  intermediate-depth curvature while preserving the endpoints.
- The Stereogram result toolbar adds a simple layer stack. Arrange the Current
  placeholder with up to four retained or external layers, enable the layers
  you need, set Alpha and a standard blend mode independently, and composite
  them in one pass. Matching stereo geometry may use different depth maps for
  layered-depth effects.
- Sidebar parameters, live previews, and reroll behavior have been refined and
  are retained locally.

## Release scope

The Microsoft Store 0.2.0 build does not include node-graph editing or node-graph
evaluation. Node-graph work remains on the main development line; this release
focuses on a fuller and more stable single-image workflow. Symmetric Constraints
and Symmetric Mapped Texture are also excluded; older test settings migrate to
Modern and Mapped Texture respectively.

The application version is `0.2.0`; the Microsoft Store package version is `1.2.0.0`.
