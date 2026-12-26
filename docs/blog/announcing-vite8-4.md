---
title: Vite 8.4 已发布！
author:
  name: Vite 团队
date: 2026-11-26
sidebar: false
head:
  - - meta
    - property: og:type
      content: website
  - - meta
    - property: og:title
      content: Vite 8.4 已发布
  - - meta
    - property: og:image
      content: https://vite.dev/og-image-announcing-vite8-4.webp
  - - meta
    - property: og:url
      content: https://vite.dev/blog/announcing-vite8-4
  - - meta
    - property: og:description
      content: Vite 8.4 版本发布公告

  - - meta
    - name: twitter:card
      content: summary_large_image
---

# Vite 8.4 已发布！

_2026 年 11 月 26 日_

![Vite 8.4 发布公告封面图](/og-image-announcing-vite8-4.webp)

快速链接：

- [文档](/)
- 其他语言：[简体中文](https://cn.vite.dev/)、[日本語](https://ja.vite.dev/)、[Español](https://es.vite.dev/)、[한국어](https://ko.vite.dev/)、[Deutsch](https://de.vite.dev/)
- [GitHub 更新日志](https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md)

通过 [vite.new](https://vite.new) 在线体验 Vite 8.4，或运行 `pnpm create vite`，使用你偏好的框架在本地搭建 Vite 应用。更多信息请参见[入门指南](/guide/)。

欢迎加入 [1,300 多位 Vite 核心贡献者](https://github.com/vitejs/vite/graphs/contributors)的行列，帮助我们改进 Vite、依赖项，以及生态系统中的插件和项目。详情请参见[贡献指南](https://github.com/vitejs/vite/blob/main/CONTRIBUTING.md)。你可以从[整理议题](https://github.com/vitejs/vite/issues)、[审查 PR](https://github.com/vitejs/vite/pulls) 或根据待解决的议题提交测试 PR 入手，也可以在[讨论区](https://github.com/vitejs/vite/discussions)或 Vite Land 的[帮助论坛](https://discord.com/channels/804011606160703521/1019670660856942652)中为他人提供支持。如有疑问，请加入我们的 [Discord 社区](https://chat.vite.dev)，到 [#contributing 频道](https://discord.com/channels/804011606160703521/804439875226173480)与我们交流。

关注 [Bluesky](https://bsky.app/profile/vite.dev) 或 [X](https://twitter.com/vite_js)，与其他基于 Vite 构建项目的开发者保持联系，获取最新动态。

## 新功能 {#features}

### 基于允许列表的文件服务检查 {#allow-list-based-file-serve-check}

[`server.fs`](/config/server-options#server-fs-strict) 文件访问检查是一项安全功能，在攻击者能访问开发服务器的情况下，它可以阻止服务器提供某些文件。此功能最早在 Vite 2.7 中引入，多年来持续改进。此前的检查基于阻止列表，需要你和 Vite 列出敏感文件。由于 Vite 支持隐式入口点，这在当时是合理的做法。

阻止列表方式存在缺陷，攻击者可利用文件系统和 HTTP 解析的细节绕过检查。过去我们一直修补这种方式以减少对生态系统的破坏，但随着攻击数量增加，Vite 8.4 引入了更严格的允许列表检查。新增 `server.fs.strict: 'extended'`，将检查扩展到插件加载的模块，Vite 现在也会把引用的模块加入允许列表，不仅包括 `import`，还包括 CSS 中的 `url()` 等方式。

将 `server.fs.strict: 'extended'` 与 `server.fs.allow: []` 结合后，你可以选择使用基于允许列表的方式。这只允许入口点引用的文件，包括传递引用。我们计划在下一个主版本中默认切换到这种方式。

如果插件生成的模块通过 `import` 以外的方式引用资源，可以调用 [`this.environment.addSafeModule`](/guide/api-environment-plugins#registering-safe-modules)，这样用户就无需将该模块添加到 `server.fs.allow`。

### 重新获取动态导入 {#refetching-dynamic-imports}

今年 7 月，[HTML 规范更新了相关规定](https://github.com/whatwg/html/pull/10327)，允许浏览器在动态导入获取模块失败时重试。Chrome 156+、Firefox 155+ 和 Safari Technology Preview 252 已实现这一行为。Vite 8.4 改进了动态导入的预加载辅助函数，在重新执行动态导入时会重新获取动态代码块的 CSS。

```js
export const onClick = async () => {
  // Before: this import threw an error
  //         if the fetch failed even for the second click
  //
  // After: the import succeeds if the fetch on the second
  //        click succeeds even after the first fetch failed
  //        (if the browser supports)
  const SuccessComponent = await import('./Success.ts')
  render(SuccessComponent)
}
```

### CSS `url()` 中的子路径导入 {#subpath-imports-in-css-url}

Vite 支持[子路径导入](https://nodejs.org/docs/latest-v26.x/api/packages.html#subpath-imports)已有一段时间，但由于与哈希 URL 冲突，此前 CSS 的 `url()` 一直不支持该功能。

现在 Vite 会尝试将其解析为子路径导入，解析失败时再回退到原始哈希 URL。

现在我们建议优先使用子路径导入，而不是 [`resolve.alias`](/config/shared-options#resolve-alias) 或 [tsconfig 路径](/config/shared-options#resolve-tsconfigpaths)，因为 Node.js 和 TypeScript 都支持它。

### 重复 CLI 进程检测 {#duplicate-cli-process-detection}

Vite 现在能检测重复的 CLI 进程。如果开发服务器已经在运行，而你又使用相似选项为同一项目启动开发服务器，Vite 会显示错误消息并退出，避免重复运行同一项目：

```
Found another Vite dev process for this project at http://localhost:5173/ (PID 12345).
Pass --bypass-lock to bypass this check.
```

### Wasm 源码阶段导入 {#wasm-source-phase-import}

Vite 现已支持 Wasm 的[源码阶段导入](https://github.com/tc39/proposal-source-phase-imports)。你可以通过这种方式导入 Wasm 文件并获取 `WebAssembly.Module` 值：

```ts
import source mod from './mod.wasm'

const instance = await WebAssembly.instantiate(mod, {
  './imports.js': { someFunc: () => {} },
})
```

TypeScript 7.1 将支持此功能，目前处于[测试阶段](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/)。TypeScript 7.1 稳定后，我们建议使用它替代 [Vite 专用的 `.wasm?init` 功能](/guide/features#manual-initialization)。

更多详情请参见[指南](/guide/features#esm-integration)。

### 高度实验性的 SSR 打包开发模式 {#highly-experimental-bundled-dev-mode-for-ssr}

现在提供高度实验性的 SSR 打包开发模式支持。这是为元框架提供打包开发模式支持的基础，我们会继续完善它。

## 其他变更 {#other-changes}

其他功能和错误修复请参见[更新日志](https://github.com/vitejs/vite/blob/v8.4.0/packages/vite/CHANGELOG.md)。

## 致谢 {#acknowledgments}

Vite 8.4 离不开社区贡献者、维护者、生态系统成员的支持，以及 [Vite 团队](/team)的努力。Vite 由 [VoidZero](https://voidzero.dev) 打造，并与 [Bolt](https://bolt.new/) 和 [Nuxt Labs](https://nuxtlabs.com/)合作。感谢 [Vite GitHub Sponsors](https://github.com/sponsors/vitejs) 和 [Vite Open Collective](https://opencollective.com/vite) 的赞助商。
