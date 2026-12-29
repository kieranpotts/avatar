# Avatar

Source and distributable files for Kieran Potts' online profile icon.

## Tech stack

- SVG files.

- `.png` and `.webp` files, exported from the SVG source.

## Project structure

- **`src/avatar-2026-master.svg`** — The master source file.

- **`dist/`** — Exported images, organized by color persona (`blue`, `cyan`,
  `green`, `magenta`, `orange`, `pink`, `purple`, `red`, `teal`, `yellow`).

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
