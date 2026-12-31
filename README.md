[简体中文](README.md) | [English](README-en.md)

# Miru Documentation

## Contributing 贡献

这个站点使用的是 [starlight](https://starlight.astro.build/). 站点内容使用 MDX 编写，文件都在根目录中. 如果只有一些简单的修改，你可以直接在 GitHub 网页端进行修改并新建一个 Pull Request.

在本地开发中，本项目使用 [Node.js](https://nodejs.org/)（22.12 或更高版本）作为运行时，并使用 [pnpm](https://pnpm.io/) 管理依赖：

```bash
pnpm install
pnpm dev
pnpm build
pnpm preview
```

也可以通过 `pnpm astro <命令>` 直接运行 Astro 命令行工具。

**请注意！请务必在修改后使用 `build` 和 `preview` 查看构建产物是否正常输出！**

## Working on the content 修改文字

- 关于支持的 Markdown 扩展和在 Markdown 内部使用 React 语法的能力，请参阅 starlight 和 astro 文档
- 有关编写和维护文档内容的规则和建议，请参阅编写指南。

## Guide 编写指南

**<u>编写内容的时候需要注意的事情</u>**：

1. 中文与英文之间请保留一个空格，如`测试 test 测试`
