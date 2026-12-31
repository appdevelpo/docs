[简体中文](README.md) | [English](README-en.md)

# Miru Documentation

## Contribution

This site is built with [starlight](https://starlight.astro.build/). The content of the site is written in MDX and the files are located in the root directory. If you only have minor changes, you can directly make modifications on the GitHub web interface and create a new pull request.

For local development, this project runs on [Node.js](https://nodejs.org/) (22.12 or newer) and uses [pnpm](https://pnpm.io/) to manage dependencies:

```bash
pnpm install
pnpm dev
pnpm build
pnpm preview
```

You can also run the Astro CLI directly via `pnpm astro <command>`.

**Please note! After making modifications, make sure to use `build` and `preview` to check if the build output is correct!**

## Modifying Text

- For information about supported Markdown extensions and the ability to use React syntax within Markdown, please refer to the starlight and astro documentation.
- For rules and recommendations on writing and maintaining documentation content, please refer to the writing guide.

## Writing Guide

**<u>Things to consider when writing content</u>**:

1. Leave a space between Chinese and English, such as `测试 test 测试`.
