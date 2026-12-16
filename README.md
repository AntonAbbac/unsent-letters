<h1 align="center">
Unsent Letters
<br>
Frozen Typewriter
</h1>

<div align="center">

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

An icy, low-glare theme for Obsidian, made for long writing sessions.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

<br>

<a href="https://obsidian.md" target="_blank">
<img src="https://img.shields.io/badge/Obsidian-theme-%23483699.svg?style=for-the-badge&logo=obsidian&logoColor=white" />
</a>
<a href="https://github.com/AntonAbbac/unsent-letters/releases">
<img src="https://img.shields.io/github/v/release/AntonAbbac/unsent-letters?style=for-the-badge&color=5B7C99" />
</a>
<a href="https://github.com/AntonAbbac/unsent-letters/blob/main/LICENSE">
<img src="https://img.shields.io/badge/License-MIT-98971A?style=for-the-badge"/>
</a>

<br><br>

<img src="./Screenshots/Main.png" width="760px" />

</div>

## What is this

Unsent Letters is a theme for [Obsidian](https://obsidian.md) built for drafting, not for first impressions. The defaults are tuned for reading and writing after hours of use: a measured line length, a line height that isn't loose, text contrast well above WCAG AAA but short of glare, and a few aids that keep your eyes on the line you're writing.

It has four color presets (each with a dark and a light variant), typewriter-style headings, focus tools and an interface you can change entirely from the Style Settings plugin, without touching CSS.

| Dark                                  | Light                                   |
| ------------------------------------- | --------------------------------------- |
| ![Dark](.github/Screenshots/Dark.png) | ![Light](.github/Screenshots/Light.png) |

## Features

### Writing

- **Focus mode:** inactive lines dim while the active line stays at full opacity. A slight blur is available but off by default, since blurred text makes the eye refocus.
- **Breathing cursor:** a smooth opacity fade instead of the hard blink.
- **Typewriter scrolling:** extra vertical padding keeps the active line centered in the pane, like a typewriter carriage. Works with Obsidian's own typewriter scroll setting.
- **Paper grain:** a barely visible noise layer over the editor.
- **Zen mode:** hides the tab bar, ribbon and status bar.
- **Readable layout:** about 70 characters per line by default (680px at 17px), with configurable width, line height and letter spacing.

### Drafting

- **Dialogue highlighting:** text inside `<q>` elements gets a configurable warm tint.
- **Draft comments:** `%% comment %%` has its own color and background, so notes to yourself stay apart from the manuscript.

### Icons

A typewriter and a snowflake, drawn for this theme as 24px line icons.

- **Callouts:** `> [!typewriter]` (aliases `draft`, `manuscript`) and `> [!snowflake]` (aliases `frost`, `winter`)
- **Horizontal rules:** `---` renders as a scene break with a snowflake in the middle
- **Note titles:** a small typewriter before the inline title. You can switch it to the snowflake or turn it off
- **Word count:** a typewriter in the status bar pill

### Interface

- Styled callouts (every built-in type), tags, tables, code blocks, blockquotes, checkboxes, buttons, modals and the quick switcher
- A single-accent file explorer with consistent hover and active states
- Alternative styles for callouts (tinted box, left bar, outline) and links (border underline, text underline, none)

## Color presets

Pick one in **Style Settings → Color presets**. Every preset follows Obsidian's Appearance setting.

| Preset                          | Dark                                              | Light                                                                  |
| ------------------------------- | ------------------------------------------------- | ---------------------------------------------------------------------- |
| **Frozen Typewriter** (default) | Arctic blue-black surfaces with ice-blue accents. | Warm cream surfaces with pink, gold and wine accents ("Killer Queen"). |
| **Strawberry**                  | Soft pink on a warm berry-charcoal base.          | Pink-tinted paper with a strawberry accent.                            |
| **Purple-haze**                 | Vivid violet on deep purple surfaces.             | Lavender paper with an intense purple accent.                          |
| **Blackout**                    | Near-black and silver greys, muted status colors. | Light grey paper with graphite ink.                                    |

A preset replaces the whole palette and wins over any color you saved in Style Settings. If you want to tune colors by hand, use the Frozen Typewriter preset: the color pickers only apply to it, and they always show its defaults.

## Install

1. Download `theme.css` and `manifest.json` from the [latest release](https://github.com/AntonAbbac/unsent-letters/releases/latest).
2. Create a folder called `unsent-letters` in `<your vault>/.obsidian/themes/` and put both files in it.
3. In Obsidian, go to **Settings → Appearance → Themes** and select **unsent-letters**.
4. Optional: install [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) from Community plugins. You need it to switch presets or change any default.

Requires Obsidian 1.6.0 or newer.

## Customization

Everything lives in Style Settings, in collapsible sections:

| Section              | What's in it                                                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Color presets**    | The four presets above                                                                                                         |
| **Colors**           | Surfaces, accent, frost tint, text, links, borders, status colors, headings, code syntax, shadows. Separate for light and dark |
| **Typography**       | Prose, monospace, UI and heading fonts; size, weight, line height, letter spacing, alignment, hyphenation                      |
| **Headings**         | Size, weight and letter spacing per level; text transform; H1 underline                                                        |
| **Layout & motion**  | Content width, padding, border radii, scrollbar width, transition speed and easing                                             |
| **Writing aids**     | Focus dim and blur, cursor, typewriter padding, paper grain, dialogue and comment colors                                       |
| **Content elements** | Links, blockquotes, code, callouts, tags, tables and tasks                                                                     |
| **Interface**        | Tabs, file explorer, status bar, buttons and modals                                                                            |
| **Icons**            | Note title icon (typewriter, snowflake or none); toggles for the snowflake rule and the word count icon                        |
| **Features**         | Toggles for focus dimming, breathing cursor, paper grain, pane frame, hover effects, status bar and ribbon                     |

Defaults, if you want to know where you're starting from:

| Setting        | Value                   |
| -------------- | ----------------------- |
| Font size      | 17px (16px below 768px) |
| Line height    | 1.7                     |
| Letter spacing | 0.01em                  |
| Content width  | 680px                   |
| Focus blur     | 0px                     |
| Paper grain    | 0.015 opacity           |
| Easing         | `ease-out`              |

## Accessibility and performance

- Body text sits at roughly 10.5–12.5:1 contrast in every preset (WCAG AAA asks for 7:1). Muted text is at least 6:1, faint text at least 4.2:1, and headings, links and callout colors at least 4.8:1.
- No pure black or white. Dark surfaces are deep but not void, light surfaces are tinted paper.
- Selected text keeps the normal text color so it stays readable.
- `prefers-reduced-motion` is respected: transitions and the breathing cursor are turned off.
- Below 768px the base font gets smaller and content goes full width.
- No `@import`, no network requests and no bundled fonts. Headings prefer Courier Prime and code prefers IBM Plex Mono, falling back to Courier New and the system monospace. Any font you name in the settings has to be installed on your machine.

## Used in

[Frostwriter](https://github.com/AntonAbbac/Frostwriter), my Obsidian vault for writing and journaling, ships with this theme.

## Versions

Releases are automated with [release-please](https://github.com/googleapis/release-please) from conventional commits. Tags have no `v` prefix, and each release has `theme.css` and `manifest.json` attached.

## Support

If the theme is useful to you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/AntonAbbac).

## License

MIT. See [LICENSE](./LICENSE).
