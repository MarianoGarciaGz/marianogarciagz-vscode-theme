# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

marianogarciagz Theme is a VS Code color theme extension. It provides a single dark theme ("marianogarciagz Theme") with a colorful palette on a dark blue-gray background (`#2b3449`).

## Architecture

- `package.json` — Extension manifest. Declares the theme and its path.
- `themes/marianogarciagz-color-theme.json` — The sole theme definition file. Contains:
  - `colors`: Workbench/UI colors (editor, sidebar, titlebar, menus)
  - `tokenColors`: TextMate token scopes with foreground colors and font styles, including nested JSON key coloring (levels 0–8) and markdown-specific rules
- `.vscode/launch.json` — Press F5 to launch an Extension Development Host window for testing

## Development

- **Preview changes**: Press F5 in VS Code to open a development host with the theme loaded. Changes to the theme JSON are applied automatically.
- **Inspect tokens**: Use `Developer: Inspect Editor Tokens and Scopes` (Ctrl+Shift+P) to see which scopes apply to a token.
- **Package**: `vsce package` produces a `.vsix` file for distribution.

## Color Palette Reference

Key base colors used in the theme:
- Background: `#2b3449` / Highlight: `#202d41`
- Keywords: `#d060ff` / Functions: `#50A0FF` / Strings: `#7aee2a`
- Constants/params: `#ff9020` / Tags/errors: `#ff5060` / Classes: `#FFef3f`
- Comments: `#8394bd` (italic)
