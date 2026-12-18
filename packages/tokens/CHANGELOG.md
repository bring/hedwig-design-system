# @postenbring/hedwig-tokens

## 4.0.0

### Major Changes

- 37d9ec5: convert from px to rem on font-sizes

## 3.4.0

### Minor Changes

- 1800ab4: Fix `shadow-default` colour opacity to match Figma. The colour was `#00000022` (hex alpha `0x22` ≈ 13% opacity), but Figma specifies 22% opacity. It is now `rgba(0, 0, 0, 0.22)`.

  Elements using `--hds-shadow-default` (e.g. `Box`) will render a slightly darker shadow.

## 3.3.0

### Minor Changes

- 01eb139: Add `--hds-border-radius-4` token (4px) and use it for the checkbox

## 3.2.0

### Minor Changes

- 3dc18a4: Add Tag component

## 3.1.0

### Minor Changes

- b6143e9: Add new color scheme to tailwind preset

## 3.0.0

### Major Changes

- b0c21d8: Update tokens

## 2.0.2

### Patch Changes

- 6e1ff1d: Deprecate some colors that were missed

## 2.0.1

### Patch Changes

- bbbb0f3: just readme

## 2.0.0

### Major Changes

- 81c377f: Hds dark mode

## 1.3.1

### Patch Changes

- 5fadb01: :adhesive_bandage: fix tokens js file import for vite dev server

## 1.3.0

### Minor Changes

- fb067fa: Update token colors for posten

### Patch Changes

- 064012d: Bump the minor-and-patch group across 1 directory with 36 updates
- d980967: Bump the minor-and-patch group with 16 updates
- d5f7e24: Updated link colors and icon use

## 1.2.0

### Minor Changes

- f7aafd6: Update border-radius

## 1.1.0

### Minor Changes

- 24dd8ed: Change Bring signature colors to the Bring 2.0 colors

## 1.0.0

### Major Changes

- bc12777: :tada: Version 1.0.0 of Hedwig Design System

  From now on we won't do breaking changes without bumping the major version

## 0.0.16

### Patch Changes

- 83f4c38: :recycle: radio-button: rename `Radiobutton` to `RadioButton`

  Matching what the rest of the world seems to be doing.

## 0.0.15

### Patch Changes

- 3435c56: :recycle: ensure kebab-case in all token names & add line-height to tailwind config

## 0.0.14

### Patch Changes

- f635eed: :fire: typography: Posten Sans Light for Bring brand is deprecated and replaced with Posten Sans Medium

## 0.0.13

### Patch Changes

- 3956336: :wrench: add default animation duration and ease function for the tailwind config

## 0.0.12

### Patch Changes

- 16137bd: new spacing token names

  added in this commit https://github.com/bring/hedwig-design-system/commit/b39cd4fbcd71c6f8a1cffdad16e53558e2932a6d

## 0.0.11

### Patch Changes

- 2cb7e81: :recycle: remove `-brand` prefix from tokens and rename `header-h3` -> `h3`

## 0.0.10

### Patch Changes

- 0509d61: :memo: Update docs

## 0.0.9

### Patch Changes

- 11e31f5: Rename `breakpoints` -> `breakpoint` and move all shared tokens into `shared.json`

## 0.0.8

### Patch Changes

- 6f1f198: update design tokens format. no change for the output

## 0.0.7

### Patch Changes

- 2d2945d: :arrow_up: bump dependencies

## 0.0.6

### Patch Changes

- 5011816: :lipstick: ensure fluid typography stays within bounds using `clamp`

## 0.0.5

### Patch Changes

- c5597ea: ✨ One `Posten Sans` font-family with multiple `font-weight` for choosing the correct font file to use

## 0.0.4

### Patch Changes

- 20c62c5: Make posten tokens apply to root.

## 0.0.3

### Patch Changes

- 179fcb0: Adding description lists to the mix for hedwig components
- 430b517: update tailwind config to use literal values instead of variables, makes for better DX when used with the tailwind plugin for vscode
- 856c871: Fix caption title to correctly use medium font
- 321c814: :sparkles: extract, min, max, and fluid font-size and line-height from all typography tokens

## 0.0.2

### Patch Changes

- ef9551a: :sparkles: add simple tailwind config that uses the css variables
- 8cdb781: add tsconfig for token package

## 0.0.1

### Patch Changes

- 9d31ff5: fix font, transition, and responsive mobile width for button
- a0a4916: :recycle: rewrite tokens generation
