# StereoGen documentation

This repository contains public StereoGen user documentation, privacy
information, screenshots, and test images.

- [English user guide](user-guide.en-US.md)
- [简体中文用户指南](user-guide.zh-CN.md)
- [StereoGen 0.2.0 release notes](release-notes-0.2.0.en-US.md)
- [StereoGen 0.2.0 更新说明](release-notes-0.2.0.zh-CN.md)
- [带轮廓的三维立体图简易教程](tutorial-outline.zh-CN.md)
- [带皮肤的三维立体图简易教程](tutorial-skinned.zh-CN.md)
- [Privacy policy](privacy-policy.md)
- [Test images](test-assets/)

The published website is expected at
[giantpand2000.github.io/stereogen-docs](https://giantpand2000.github.io/stereogen-docs/).

The Markdown files are the source of the HTML website built by GitHub Pages.
`_config.yml` contains the Jekyll configuration.

Copyright © 2026 Lan Fan. All rights reserved.

## Repository contents

- `index.md` — website landing page
- `user-guide.en-US.md` — English user guide
- `user-guide.zh-CN.md` — Simplified Chinese user guide
- `release-notes-0.2.0.en-US.md` / `.zh-CN.md` — Microsoft Store 0.2.0 release notes
- `tutorial-outline.zh-CN.md` — outline-stereogram tutorial in Simplified Chinese
- `tutorial-skinned.zh-CN.md` — skinned-stereogram tutorial in Simplified Chinese
- `tutorials/outline/` — tutorial script, source images, results, and screenshots
- `tutorials/skinned/` — source images, results, and screenshots for the skinned-stereogram tutorial
- `tutorials/0.2.0/assets/app/{outline,skinned}/` — separate Windows screenshot sequences for the 0.2.0 outline and skinned tutorials
- `privacy-policy.md` — public privacy statement
- `store-listing/` — customer-visible Microsoft Store screenshots
- `test-assets/` — sample images for learning and certification testing

Keep operational submission records and all account, tax, payout, signing, and
credential information outside this directory.

## Test assets

The sample files exercise the app's local image-loading and stereogram
generation workflow:

- `test-assets/depth-map.png`
- `test-assets/texture.png`
- `test-assets/material-map.png`
