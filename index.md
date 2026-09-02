---
layout: home
title: StereoGen Documentation
permalink: /
---

# StereoGen Documentation

StereoGen creates single-image stereograms from a depth map and a texture.
Image processing happens locally on your computer; no account is required.

Version 0.2.0 can generate depth from text, built-in geometry, or external 3D
models; create random, scatter, outline, flat-fill, and model-texture inputs;
calculate perspective Curve `k` from viewing geometry; and composite a small
result-layer stack without leaving the app.

- [Get StereoGen from Microsoft Store](https://apps.microsoft.com/detail/9N7Q261JQW8C)
- [What’s new in StereoGen 0.2.0]({{ site.baseurl }}/releases/0.2.0/)
- [StereoGen 0.2.0 更新说明（简体中文）]({{ site.baseurl }}/releases/0.2.0/zh-CN/)
- [English user guide]({{ site.baseurl }}/guide/en-US/)
- [简体中文用户指南]({{ site.baseurl }}/guide/zh-CN/)
- [带轮廓的三维立体图简易教程]({{ site.baseurl }}/tutorials/outline-stereogram/)
- [带皮肤的三维立体图简易教程]({{ site.baseurl }}/tutorials/skinned-stereogram/)
- [Privacy policy]({{ site.baseurl }}/privacy-policy/)

![StereoGen 0.2.0 model-texture workflow]({{ site.baseurl }}/store-listing/en-US/screenshots/03-composite-result.png)

## Test images

The repository includes three sample images for learning and testing:

- [`depth-map.png`]({{ site.baseurl }}/test-assets/depth-map.png) — depth input
- [`texture.png`]({{ site.baseurl }}/test-assets/texture.png) — repeating texture
- [`material-map.png`]({{ site.baseurl }}/test-assets/material-map.png) — mapped-texture input

## Support

When reporting a problem, include the StereoGen version, Windows version, render
algorithm, input image formats and dimensions, and the exact error message. Do
not attach private source images unless you intend to share them.
