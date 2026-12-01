# Barebone

This repository is my collection of examples, templates and conventions I use in my work. I thought it would be nice to keep them in one place, so I can look them up when I need them instead of digging through old projects.

It is a reference, not a starter kit or a package. There is nothing to install and nothing to build. Everything is plain CSS, JSON and vanilla JavaScript, as bare as possible.

## What is in here

| Path | What it is |
| --- | --- |
| [`css/reset.css`](css/reset.css) | A small reset: border-box sizing, no default margins, sensible media and form defaults, and nicer text wrapping. |
| [`css/global.css`](css/global.css) | Base styles that build on the reset. Work in progress. |
| [`css/a11y.css`](css/a11y.css) | Accessibility helpers. Work in progress. |
| [`design-tokens/`](design-tokens/) | Naming conventions for design tokens, with an example `tokens.json`. Work in progress. |

Plain vanilla JavaScript examples will follow.

## Usage

Copy what you need into your project and adjust it. The files do not depend on each other, apart from `global.css` assuming `reset.css` is loaded first.

## License

[ISC](LICENSE.md)
