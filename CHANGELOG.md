# Changelog

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased](https://github.com/georglauterbach/evergruv/compare/0.8.0...HEAD)

> [!NOTE]
>
> Changes listed in this section have not been published yet!

## [0.8.0](https://github.com/georglauterbach/evergruv/releases/tag/0.8.0)

- **Changed**
  - the title bar uses the dim background and blends into the surrounding Modern UI frame
  - text inputs in the settings editor use the same background as number inputs and dropdowns
- **Fixed**
  - input validation messages (e.g., when creating a file that already exists) have an opaque background and a visible border
  - search matches (light), the focused list item, and the hovered resize handle are visible
  - prominent status bar items (e.g., "Tab Moves Focus") are legible in the light variant
- **Added**
  - colors for errors, disabled & strong text, merge conflicts, the merge editor, debugging, activity bar error & warning badges, code lenses, the auto fix light bulb, hovered tool bar items, offline & prominent status bar items, and constructor & field symbols

## [0.7.1](https://github.com/georglauterbach/evergruv/releases/tag/0.7.1)

- **Fixed**
  - scaled the icon down to 1024x1024, the maximum size the Visual Studio Marketplace accepts ([`5a6e460`](https://github.com/georglauterbach/evergruv/commit/5a6e460))

## [0.7.0](https://github.com/georglauterbach/evergruv/commit/c3ab3cd1fe1e2a9fb2036023b8f0121e291b8bff)

- **Changed**
  - raised the minimum required VS Code version to `1.140.0` (the version all color keys the theme sets, including those for the Modern UI, were verified against)
  - updated the light foreground color to `505D65` and aligned the theme with the Sway configuration in [`github.com/georglauterbach/desktop`](https://github.com/georglauterbach/desktop)
  - borders are now opaque and use the new border colors; widgets, sticky scroll, and scroll bars use the new shadow colors
  - updated `README.md` (light variant link and image description) and the light palette asset
- **Fixed**
  - `inputValidation.errorForeground` was blue instead of red
  - aligned the terminal's cyan (dark), bright white (light), and cursor color with the Alacritty theme
  - aligned `debugTokenExpression.*` colors with the token colors
  - placeholder text in inputs is legible again with opaque borders
- **Added**
  - `theme.yaml` now contains the transparent dim background, border, active border, shadow, and inactive shadow colors
  - colors for the top activity bar, overview ruler, status bar item errors & warnings, SCM graph, terminal command decorations, quick input groups, indent guides, ghost text, block quotes & code blocks, menus, and chat
  - colors for the experimental Modern UI (`workbench.experimental.modernUI`)

## [0.6.0](https://github.com/georglauterbach/evergruv/releases/tag/0.6.0)

- **Changed**
  - updated terminal colors to align better with recent changes in [`github.com/georglauterbach/desktop`](https://github.com/georglauterbach/desktop/commit/510ea658605334161a35a9c29a756380d4327221)
  - updated linter image in the CI and `AGENTS.md`

## [0.5.6](https://github.com/georglauterbach/evergruv/releases/tag/0.5.6)

- **Changed**
  - updated links in `README.md`
- **Added**
  - added `AGENTS.md`

## [0.5.5](https://github.com/georglauterbach/evergruv/releases/tag/0.5.5)

- **Fixed**
  - corrected the terminal's ANSI white colors (they were black) ([`2ed7170`](https://github.com/georglauterbach/evergruv/commit/2ed7170))
- **Changed**
  - updated bright terminal colors for light variant ([`d0aa28b`](https://github.com/georglauterbach/evergruv/commit/d0aa28b))

## [0.5.4](https://github.com/georglauterbach/evergruv/releases/tag/0.5.4)

- **Changed**
  - renamed files to accommodate for other themes, not just VS Code, as well ([`9d434e9`](https://github.com/georglauterbach/evergruv/commit/9d434e9))
  - updated assets and [`README.md`](./README.md) ([`0136d65`](https://github.com/georglauterbach/evergruv/commit/0136d65) & [`703b30f`](https://github.com/georglauterbach/evergruv/commit/703b30f))
  - lower version requirement for VS Code theme ([`31d291e`](https://github.com/georglauterbach/evergruv/commit/31d291e))

## [0.5.3](https://github.com/georglauterbach/evergruv/releases/tag/0.5.3)

- **Changed**
  - make documentation comments stand out more ([`4094dce`](https://github.com/georglauterbach/evergruv/commit/4094dce))
  - make border colors (more) visible ([`0716cae`](https://github.com/georglauterbach/evergruv/commit/0716cae))

## [0.5.2](https://github.com/georglauterbach/evergruv/releases/tag/0.5.2)

- **Changed**
  - make booleans non-italic ([`dac4c5c`](https://github.com/georglauterbach/evergruv/commit/dac4c5c))
  - add colors again for `editorBracketHighlight` ([`03a457d`](https://github.com/georglauterbach/evergruv/commit/03a457d))
  - _slightly_ mute brackets (when they're not colored) ([`08ac1fb`](https://github.com/georglauterbach/evergruv/commit/08ac1fb))

## [0.5.1](https://github.com/georglauterbach/evergruv/releases/tag/0.5.1)

- **Changed**
  - make accent color more transparent in dark theme ([`078bc3c`](https://github.com/georglauterbach/evergruv/commit/078bc3c))

## [0.5.0](https://github.com/georglauterbach/evergruv/releases/tag/0.5.0)

- **Changed**
  - integrated another linter for the CI ([`eb81c28`](https://github.com/georglauterbach/evergruv/commit/eb81c28))
  - unify button.secondaryHoverBackground to use BG ([`b351982`](https://github.com/georglauterbach/evergruv/commit/b351982))
  - add more ACTIVE colors ([`d9c7c6d`](https://github.com/georglauterbach/evergruv/commit/d9c7c6d))
  - update `widget` colors ([`bc3cb25`](https://github.com/georglauterbach/evergruv/commit/bc3cb25))
  - tone down find match background in light them ([`9f42989`](https://github.com/georglauterbach/evergruv/commit/9f42989))
  - update tree and list colors to make them more coherent ([`7f05aff`](https://github.com/georglauterbach/evergruv/commit/7f05aff))
  - make line numbers more visible ([`b4e090b`](https://github.com/georglauterbach/evergruv/commit/b4e090b))
  - update breadcrumb colors ([`d32e3ce`](https://github.com/georglauterbach/evergruv/commit/d32e3ce))
  - make colors of `editorGroupHeader` and tabs more consistent ([`00b842f`](https://github.com/georglauterbach/evergruv/commit/00b842f))
  - update terminal colors in light theme ([`0eabbfa`](https://github.com/georglauterbach/evergruv/commit/0eabbfa))
  - make links in text blue ([`8b1351e`](https://github.com/georglauterbach/evergruv/commit/8b1351e))
- **Added**
  - completed editor gutter and git decoration colors ([`d43c5b6`](https://github.com/georglauterbach/evergruv/commit/d43c5b6))
  - add proper `rangeHighlight` colors ([`93f3beb`](https://github.com/georglauterbach/evergruv/commit/93f3beb))
  - add `sidebar.border` ([`457d102`](https://github.com/georglauterbach/evergruv/commit/457d102))
  - add colors for sticky scrolls in the editor ([`09938b9`](https://github.com/georglauterbach/evergruv/commit/09938b9))
  - add indicators of difference between light and dark ([`d25b4c4`](https://github.com/georglauterbach/evergruv/commit/d25b4c4))

## [0.4.0](https://github.com/georglauterbach/evergruv/releases/tag/0.4.0)

- **Added**
  - programmatic theme generation from a template ([`946eec4`](https://github.com/georglauterbach/evergruv/commit/946eec4))
- **Changed**
  - reworked application of colors in both themes and unified them based on the new programmatic color application ([`946eec4`](https://github.com/georglauterbach/evergruv/commit/946eec4))

## [0.3.1](https://github.com/georglauterbach/evergruv/releases/tag/0.3.1)

- **Changed**
  - git file decorations (colors) have more contrast now ([`7fed322`](https://github.com/georglauterbach/evergruv/commit/7fed322))
- **Added**
  - hover widgets and suggestions now have an orange border ([`7ac5a0a`](https://github.com/georglauterbach/evergruv/commit/7ac5a0a))

## [0.3.0](https://github.com/georglauterbach/evergruv/releases/tag/0.3.0)

- **Changed**
  - reworked the light theme, especially the background colors, to be less yellow (and more white) to be more neutral overall; aligned usage of color in the dark theme with the light theme ([`0a0a063`](https://github.com/georglauterbach/evergruv/commit/0a0a063), [`cbfd480`](https://github.com/georglauterbach/evergruv/commit/cbfd480))

## [0.2.7](https://github.com/georglauterbach/evergruv/releases/tag/0.2.7)

- **Changed**
  - miscellaneous smaller readability and contrast improvements ([`0bfb12f`](https://github.com/georglauterbach/evergruv/commit/0bfb12f))

## [0.2.6](https://github.com/georglauterbach/evergruv/releases/tag/0.2.6)

- **Changed**
  - lowered version requirement from 1.108 to 1.105 ([`b2ee369`](https://github.com/georglauterbach/evergruv/commit/b2ee369))

## [0.2.5](https://github.com/georglauterbach/evergruv/releases/tag/0.2.5)

- **Fixed**
  - updated version tag in `package.json` ([`b188e43`](https://github.com/georglauterbach/evergruv/commit/b188e43))

## [0.2.4](https://github.com/georglauterbach/evergruv/commit/3ca2be9d49225a0d083a53c7ba95fc2544dc7864)

- **Fixed**
  - fixed publishing to OpenVSX ([`fce44fb`](https://github.com/georglauterbach/evergruv/commit/fce44fb))

## [0.2.3](https://github.com/georglauterbach/evergruv/releases/tag/0.2.3)

- **Added**
  - added OpenVSX support ([`71576b3`](https://github.com/georglauterbach/evergruv/commit/71576b3))
  - added a Dependabot definition ([`35ad1ca`](https://github.com/georglauterbach/evergruv/commit/35ad1ca))

## [0.2.2](https://github.com/georglauterbach/evergruv/releases/tag/0.2.2)

- **Changed**
  - improved input field colors ([`7e5be99`](https://github.com/georglauterbach/evergruv/commit/7e5be99))
  - improved scrollbar visibility ([`8e023c6`](https://github.com/georglauterbach/evergruv/commit/8e023c6))
  - removed borders from terminal scroll bar ([`fbd6053`](https://github.com/georglauterbach/evergruv/commit/fbd6053))

## [0.2.1](https://github.com/georglauterbach/evergruv/releases/tag/0.2.1)

- **Changed**
  - links and inline code in markup documents are now different from normal text ([`f448be4`](https://github.com/georglauterbach/evergruv/commit/f448be428792dcb2f4d6db5be59544da1fda71b5) & [`914ad04`](https://github.com/georglauterbach/evergruv/commit/914ad0473c44954950d634db53e49496782c19d2))
  - unified colors for functions across all languages ([`90b6827`](https://github.com/georglauterbach/evergruv/commit/90b6827297cfd82a98c509f66cf69b6a07574e81))
  - refined list (e.g., sidebar) selections ([`0a8e355`](https://github.com/georglauterbach/evergruv/commit/0a8e3553004a1e34fb90a673d2cc6cb006295624))
  - refined text selections ([`01cc99e`](https://github.com/georglauterbach/evergruv/commit/01cc99eecc419fc64b927a1f55b29a991cdcf056))

## [0.2.0](https://github.com/georglauterbach/evergruv/releases/tag/0.2.0)

- **Added**
  - [Semantic Highlighting](https://code.visualstudio.com/api/language-extensions/semantic-highlight-guide) ([#1](https://github.com/georglauterbach/evergruv/pull/1))
- **Changed**
  - [Application of colors](https://code.visualstudio.com/api/language-extensions/semantic-highlight-guide) ([#1](https://github.com/georglauterbach/evergruv/pull/1))
  - Color codes uppercase ([#2](https://github.com/georglauterbach/evergruv/pull/2))

## [0.1.0](https://github.com/georglauterbach/evergruv/releases/tag/0.1.0)

- Initial release
