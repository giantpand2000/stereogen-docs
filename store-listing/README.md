# Microsoft Store listing assets

These files are customer-visible publishing metadata uploaded manually to the
Microsoft Store listing. They must not be copied into the MSIX package's
`Assets/` directory.

## 0.2.0 update text

**en-US**

> Expanded Depth Map and Texture sidebars now generate text/shape/model depth
> maps, random-dot textures, and configurable preset scatter textures. A new
> model-texture tab can reuse model depth settings to output aligned transparent
> outlines or flat/textured materials. A new
> viewing-setup calculator derives Parallax, Depth factor, and perspective Curve
> k from physical viewing conditions. This Store build focuses on the streamlined
> single-image workflow and does not include node-graph editing/evaluation or the
> experimental symmetric render modes.

**zh-CN**

> 深度图与纹理侧栏现可生成文字/形状/模型深度图、随机点阵纹理和可配置的预设散射纹理。
> 模型纹理页签可复用模型深度设置，直接输出对齐的透明轮廓或平面色/模型贴图材质图。
> 新增观看条件计算器，可根据实际观看条件计算视差、深度系数与透视曲线 k。本商店版本聚焦于
> 简洁的单图工作流，不包含节点图编辑、节点图计算和实验性对称渲染模式。

Before submission, replace or supplement the existing input screenshots with
captures of the expanded Depth Map sidebar, Preset Scatter sidebar, and viewing
setup calculator in both locales.

Screenshots are grouped by Store listing locale. The current `en-US` set uses
English application UI and is ordered with generated results first, followed
by the two input steps.

| Order | File | Suggested Partner Center caption |
|---:|---|---|
| 1 | `en-US/screenshots/01-modern-stereogram-light.png` | Generate detailed single-image stereograms with the Modern renderer. |
| 2 | `en-US/screenshots/02-mapped-texture-dark.png` | Create mapped-texture stereograms with transparent backgrounds and fine-grained controls. |
| 3 | `en-US/screenshots/03-depth-map-light.png` | Load and inspect high-resolution depth maps before rendering. |
| 4 | `en-US/screenshots/04-texture-light.png` | Add a custom texture to control the stereogram's visual style. |
| 5 | `en-US/screenshots/05-mapped-texture-source-dark.png` | See the transparent texture used to create the mapped-texture result. |

The `zh-CN/screenshots/` directory contains the same sequence with Simplified
Chinese application UI:

| Order | File |
|---:|---|
| 1 | `zh-CN/screenshots/01-modern-stereogram-light.png` |
| 2 | `zh-CN/screenshots/02-mapped-texture-dark.png` |
| 3 | `zh-CN/screenshots/03-depth-map-light.png` |
| 4 | `zh-CN/screenshots/04-texture-light.png` |
| 5 | `zh-CN/screenshots/05-mapped-texture-source-dark.png` |

All current screenshots are 2560 x 1600 PNG files. The texture-input image has
substantial empty space; it is valid for submission but is the first candidate
to replace if a stronger texture preview is captured later.
