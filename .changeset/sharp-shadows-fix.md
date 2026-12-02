---
"@postenbring/hedwig-tokens": minor
---

Fix `shadow-default` colour opacity to match Figma. The colour was `#00000022` (hex alpha `0x22` ≈ 13% opacity), but Figma specifies 22% opacity. It is now `rgba(0, 0, 0, 0.22)`.

Elements using `--hds-shadow-default` (e.g. `Box`) will render a slightly darker shadow.
