# Awesome Codex Themes [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/acvnace/awesome-codex-themes/pulls)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-blue.svg)](LICENSE)

> A curated list of themes, skins, galleries, and theming tools for OpenAI Codex.

Codex has more than one theming surface. This list keeps them separate so you can tell what a project changes before you install it:

- **🎛️ App** — Uses the desktop app's Appearance controls or a shareable `codex-theme-v1:` import string.
- **⌨️ CLI** — Uses a TextMate `.tmTheme` file for terminal syntax highlighting. It does not reskin the whole TUI.
- **🎨 Skin** — Uses an unofficial runtime, usually local Chrome DevTools Protocol (CDP) injection, for backgrounds, translucent panels, motion, or deeper UI changes.

> [!CAUTION]
> App import strings are data, while skins and installers can execute local code. Review third-party source, permissions, platform support, and restore instructions before running anything. Inclusion is not a security audit or endorsement.

## Contents

- [Official Resources](#official-resources)
- [Galleries](#galleries)
- [Codex App Themes](#codex-app-themes)
- [Codex CLI Themes](#codex-cli-themes)
- [Skins and Deep Customization](#skins-and-deep-customization)
- [Builders and Tooling](#builders-and-tooling)
- [Guides and Discussions](#guides-and-discussions)
- [Related](#related)

## Official Resources

- [Codex App Settings](https://developers.openai.com/codex/app/settings) - Official reference for base themes, accent, background, foreground, UI fonts, code fonts, and theme sharing.
- [Codex CLI Customization](https://learn.chatgpt.com/docs/cli-customization) - Official guide to the `/theme` picker and custom `.tmTheme` files in `$CODEX_HOME/themes`.
- [Codex Configuration Reference](https://developers.openai.com/codex/config-reference) - Official reference for the `tui.theme` syntax-highlighting setting.
- [OpenAI Codex](https://github.com/openai/codex) - Official open-source Codex CLI repository.
- [TUI Theme Picker Source](https://github.com/openai/codex/blob/main/codex-rs/tui/src/theme_picker.rs) - Implementation of bundled and custom theme discovery, live preview, cancel restore, and persistence.

## Galleries

- [CodeDrobe](https://codedrobe.app/) - Cross-platform library of data-only Codex skins with a local desktop manager and one-click restore.
- [Codex Skin Gallery](https://codex-theme-gallery.howardhua.chatgpt.site/) - Verified skin pack gallery with public-safe previews, downloadable packs, copyable agent install prompts, restore guidance, and open-source pack releases.
- [Codex Theme](https://codextheme.org/) - Copy-ready light, dark, classic editor, and accessibility themes in both App and CLI formats.
- [Codex Themes Gallery](https://codex.instantlandingpages.xyz/) - Searchable gallery and editor with more than 1,000 generated App themes and one-click export; [source](https://github.com/samuxbuilds/codex-themes).
- [CodexThemes](https://codexthemes.ai/) - Curated gallery of downloadable Codex themes and whole-workspace skin references.
- [DexThemes](https://www.dexthemes.com/) - Open-source gallery, live previewer, builder, and community catalog with more than 100 App themes; [source](https://github.com/daeshawnballard/dexthemes).

## Codex App Themes

### Collections

- [Codex Themes](https://github.com/shaw-baobao/codex-themes) - Maintained light and dark collection with generated previews, paste-ready imports, a JSON Schema, and validation scripts. English and Chinese.
- [Cosmic Codex Themes](https://github.com/CosmicCoderDev/codex-themes) - Small bilingual collection containing Muse, Nebula, and Hacker light/dark share strings.
- [Fadetouched](https://github.com/Arishawke/fadetouched-theme/tree/main/ports/codex) - Earthy dark teal-green Codex port within a consistent multi-editor theme system.
- [Lagoon Colors](https://github.com/FabianBeiner/lagoon-colors) - OKLab-designed Midnight Lagoon and Morning Lagoon imports with WCAG-oriented contrast.
- [Meowtheme](https://github.com/meownoid/meowtheme) - Multi-target color-scheme generator with ready-made light and dark Codex Desktop outputs.
- [Utility Materials](https://github.com/alexh/umi-codex-theme) - Dark and light industrial palettes with paste-ready imports and Monaspace typography.

### Individual Themes

- [Anthropic Codex Theme](https://github.com/miniLV/Anthropic-codex-theme) - Warm Claude Desktop-inspired light and dark themes with generated share strings and validation.
- [Claude Theme](https://github.com/mundizzle/claude-theme) - Anthropic-inspired light and dark palettes shared across Codex, VS Code, Ghostty, and Zed.
- [Cobalt Gold](https://github.com/chainshieldai/codex-cobalt-gold-theme) - Cobalt2-inspired App theme with optional, reversible runtime Markdown styling.
- [Everforest Night](https://github.com/jarith/everforest-night-codex-app) - Warm, readable Everforest-inspired light and dark App imports.
- [Midnight Purple 2077](https://github.com/ziyue67/midnight-purple-2077-codex-theme) - High-contrast dark purple theme optimized for white chat text and Chinese UI fonts.
- [SovietWave](https://github.com/victorcrbt/sovietwave) - Retro-futurist SovietWave and Zhukov variants with matching Codex, VS Code, and Warp ports.

## Codex CLI Themes

- [Codex Terminal Themes](https://github.com/Nick2bad4u/codex-terminal-themes) - More than 200 TextMate themes with a searchable gallery, npm installer, interactive picker, metadata manifest, and diagnostics.
- [Codex Themes CLI](https://github.com/ychampion/codex-themes) - Cross-platform manager that validates, previews, installs, and rolls back `.tmTheme` files while exporting matching terminal palettes.

Custom CLI themes live in `$CODEX_HOME/themes` and appear in `/theme`. A minimal manual setup looks like this:

```text
$CODEX_HOME/themes/my-theme.tmTheme
```

```toml
[tui]
theme = "my-theme"
```

## Skins and Deep Customization

These projects go beyond the official App color and font controls. Most launch Codex with a loopback CDP port and inject a reversible runtime layer; check each project's security model because implementations differ.

### Runtime Skins

- [CodeDrobe Skills](https://github.com/CodeDrobe/skills) - Agent skills and a cross-platform runtime for creating, applying, verifying, packaging, and restoring data-only themes.
- [Codex Autoskin](https://github.com/Finderchangchang/codex-autoskin) - Agent-native macOS and Windows engine that extracts a palette from one image, writes an inspectable theme, and verifies the result.
- [Codex Dream Skin](https://github.com/Fei-Away/Codex-Dream-Skin) - macOS and Windows project for image-led full-window skins, saved themes, native controls, and one-click restore.
- [Codex Styler](https://github.com/xuhuanstudio/codex-styler) - Local-first macOS and Windows theme editor with data-only packages, semantic surfaces, motion, and independently selectable companions.
- [Codex Theme Studio](https://github.com/JasonSTong/codex-theme-studio) - Local-first visual editor and hot-reload manager for macOS with modular layout controls and constrained theme data.
- [HeiGe Codex Skin Studio](https://github.com/HeiGeAi/heige-codex-skin-studio) - Bilingual macOS and Windows switcher with built-in themes, image color extraction, in-app selection, and restore controls.
- [Taffy Codex Theme Studio](https://github.com/fishcold789/Taffy-Codex-Theme-Studio) - Windows-focused studio with replaceable imagery, 20 palettes, light/dark modes, acrylic, and liquid-glass styles.
- [ThemeScape Studio](https://github.com/2698686982-debug/Codex-Theme-Scape-Studio) - macOS dynamic theme editor with 20 layouts, environmental effects, local image upload, automatic color extraction, and restore.

### App Modification Frameworks

- [Codex++](https://github.com/b-nnett/codex-plusplus) - Large cross-platform tweak framework with extra settings, a native bridge, and a tweak SDK. It patches the local installation, so review its backup and restore flow carefully.

### Historical

- [jstxn/codex-themes](https://github.com/jstxn/codex-themes) - Early macOS launcher with 16 bundled themes and an in-app picker; deprecated after official App theming shipped, but useful as a compact implementation reference.

## Builders and Tooling

- [Codex Theme Builder](https://github.com/Kronosnxs/codex-theme-builder) - Single-file web app for editing light and dark App variants and exporting `codex-theme-v1:` strings.
- [Codex Themes Toolkit](https://github.com/lafllamme/codex-themes) - TypeScript pipeline that converts terminal palettes such as `.itermcolors` into Codex-compatible presets; [gallery](https://codex-theme.pages.dev/).
- [Tinte](https://github.com/Railly/tinte) - Agent-native design-system compiler and previewer with a Codex provider for multi-app theme generation.

## Guides and Discussions

- [Codex App Theming and Customisation](https://codex.danielvaughan.com/2026/03/30/codex-app-theming-customisation/) - Detailed walkthrough of App appearance settings, partner themes, share strings, and the distinction from CLI theming.
- [DexThemes Launch Discussion](https://www.reddit.com/r/codex/comments/1rz1pkb/i_built_dexthemes_a_free_codex_theme_gallery_and/) - Community launch thread that captures the first wave of gallery, builder, sharing, and import feedback.
- [Semantic TUI Colors](https://github.com/openai/codex/issues/21130) - Open request to extend CLI theming beyond code syntax into semantic interface colors.

## Related

- [Codex Theme Collection for VS Code](https://github.com/BXCQ/Codex-Theme-Collection) - Ports official Codex UI palettes to VS Code.

## Contributing

Found a great theme or built one yourself? Read the [contribution guidelines](CONTRIBUTING.md) before opening a pull request.

This list is intentionally curated rather than exhaustive. Projects should be usable, documented, relevant to a clearly named Codex surface, and meaningfully different from existing entries.

## Footnotes

Awesome Codex Themes is an independent community project and is not affiliated with or endorsed by OpenAI. OpenAI and Codex are trademarks of OpenAI, L.L.C.
