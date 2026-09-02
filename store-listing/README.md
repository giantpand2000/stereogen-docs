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
> k from physical viewing conditions. The result toolbar can retain, arrange,
> blend, and composite a small stack of generated or external images.

**zh-CN**

> 深度图与纹理侧栏现可生成文字/形状/模型深度图、随机点阵纹理和可配置的预设散射纹理。
> 模型纹理页签可复用模型深度设置，直接输出对齐的透明轮廓或平面色/模型贴图材质图。
> 新增观看条件计算器，可根据实际观看条件计算视差、深度系数与透视曲线 k。结果工具栏可
> 暂存、排列、混合并合成少量生成结果或外部图片。

Screenshots are grouped by Store listing locale. Both sets contain seven
2560 × 1600 Windows captures in the same order. The `en-US` set uses English
application UI; the `zh-CN` set uses Simplified Chinese UI.

| Order | File | Suggested Partner Center caption |
|---:|---|---|
| 1 | `en-US/screenshots/01-stereogram.png` | Generate detailed single-image stereograms with Modern rendering and perspective depth. |
| 2 | `en-US/screenshots/02-mapped-texture.png` | Create transparent mapped-texture stereograms with fine-grained controls. |
| 3 | `en-US/screenshots/03-composite-result.png` | Composite a base stereogram and mapped outline without leaving the app. |
| 4 | `en-US/screenshots/04-layer-stack.png` | Retain, reorder, blend, and composite a small result-layer stack. |
| 5 | `en-US/screenshots/05-scatter-texture.png` | Build seamless scatter textures from configurable built-in elements. |
| 6 | `en-US/screenshots/06-shape-depth.png` | Generate depth maps from text, built-in geometric meshes, or external 3D models. |
| 7 | `en-US/screenshots/07-model-outline.png` | Render a transparent outline aligned with the current model depth map. |

The `zh-CN/screenshots/` directory contains the same sequence with Simplified
Chinese application UI:

| Order | File |
|---:|---|
| 1 | `zh-CN/screenshots/01-stereogram.png` |
| 2 | `zh-CN/screenshots/02-mapped-texture.png` |
| 3 | `zh-CN/screenshots/03-composite-result.png` |
| 4 | `zh-CN/screenshots/04-layer-stack.png` |
| 5 | `zh-CN/screenshots/05-scatter-texture.png` |
| 6 | `zh-CN/screenshots/06-shape-depth.png` |
| 7 | `zh-CN/screenshots/07-model-outline.png` |

The order is intentional: two standalone outputs, the combined result and its
layer setup, followed by three input-generation views.
