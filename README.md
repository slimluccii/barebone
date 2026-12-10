# Barebone

This repository is my collection of examples, templates and conventions I use in my work. I thought it would be nice to keep them in one place, so I can look them up when I need them instead of digging through old projects.

It is a reference, not a starter kit or a package. There is nothing to install and nothing to build. Everything is plain CSS and JSON, as bare as possible.

## What is in here

| Path | What it is |
| --- | --- |
| [`css/reset.css`](css/reset.css) | Corrects browser defaults: border-box sizing, no default margins, sensible media and form defaults. Uses no tokens. |
| [`css/global.css`](css/global.css) | My own defaults per element: typography, the focus outline and a hidden label for links that open in a new tab. May use tokens. |
| [`css/utilities.css`](css/utilities.css) | Standalone classes, such as visually hiding an element. |
| [`design-tokens/`](design-tokens/) | Naming conventions for design tokens, with a `tokens.json` template to copy and fill in. |

Plain vanilla JavaScript examples will follow.

## Usage

Copy what you need into your project and adjust it. The files do not depend on each other. `global.css` reads the `--color-brand-accent` custom property for the focus outline, so define that property or replace it.

## License

[ISC](LICENSE.md)
