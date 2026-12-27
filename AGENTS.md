# Evergruv - Agent Guide

This project defines a color scheme based on Everforest Light & Gruvbox Material Dark. The color palette and its application has been altered.

This repository defines the colors and provides a VS Code extension. Other projects, like [hermes](https://github.com/georglauterbach/hermes), implement the color scheme for other tools.

The VS Code themes are templated; the templates can be found in [`templates/`](./templates). The theme files are generated with [`generate.sh`](./generate.sh), which reads the palette from [`theme.yaml`](./theme.yaml). When you make changes, update the templates or the palette and generate the new theme.

## Repository Layout

|Path|Purpose|
|:-|:-|
|`.github/`|GitHub-related content like CI/CD, issues, etc.|
|`CHANGELOG.md`|Keep a Changelog history|
|`cspell.config.yaml`|Spell-check configuration|
|`README.md`|Project description|
|`assets/`|contains "advertisement" material|
|`generate.sh`|generates `themes/` from `templates/` and `theme.yaml`|
|`templates/`|contains the templates used by `generate.sh`|
|`theme.yaml`|the color palette|
|`themes/`|contains an actual theme definition for VS Code|
