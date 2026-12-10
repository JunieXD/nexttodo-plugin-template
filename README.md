# NextTodo 插件模板

[English](README.en.md)

用 TypeScript 和 Vite 写 [NextTodo](https://github.com/JunieXD/NextTodo) 插件的起点。它本身就是一个插件“今天截止”：一页列出今天截止和已经过期的事项。

这个文件会打进插件包，显示在 NextTodo 的插件详情里，写好插件后换成你的插件的介绍。

## 开始

1. 在 GitHub 上点 “Use this template” 建自己的仓库，克隆下来。
2. 改 `plugin.json`：名字、介绍、作者、分类、权限和页面。在 VS Code 里打开时有字段的提示和校验。
3. `npm install`，再 `npm run build`，打出 `dist/plugin.zip`。
4. 在 NextTodo 的“设置 → 插件 → 添加插件 → 从文件安装”里选它，就能看到效果。改了代码重新打包、再从文件安装一次。

页面在 `index.html` 和 `src/` 里。界面用 NextTodo 放进页面的组件（`<nt-button>`、`<nt-row>`、`<nt-task>` 等）和 `--nt-` 开头的主题变量，跟着 NextTodo 的主题、深浅色和字号变。

## 发布

1. 改 `plugin.json` 的 `version`，提交。
2. 打标签并推送，标签的说明就是更新说明：`git tag -a v1.0.1 -m "修好了……"`，`git push origin v1.0.1`。
3. GitHub Actions 检查后发 Release，附上 `plugin.zip`。别人在“添加插件”里贴仓库地址就能安装，之后每天自动更新。
4. 想进社区列表，给 [nexttodo-plugins](https://github.com/JunieXD/nexttodo-plugins) 提 PR。

## 命令

| 命令 | 做什么 |
|---|---|
| `npm run build` | 检查类型，打出 `dist/plugin.zip` |
| `npm run check` | 检查插件包；加上 `-- --strict` 时不合开发规范也算不过，社区列表就这样查 |
