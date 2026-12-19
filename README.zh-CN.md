# 动态输入框的占位提示

2026-12-19，本分支修复了简体中文主脚本的一处漏译。页面单独插入搜索框，或稍后把它的 `placeholder` 改回 `Search` 时，占位提示会显示“搜索”。即使用户输入的内容也是 `Search`，输入值仍保留原文。

> [原首页](./README.md)的“GitHub 源【开发版】”安装链接指向上游。如需这项修复，请取本分支的 [main.user.js](./main.user.js)。脚本仍通过 `@require` 使用上游词库。

## 离线复现

在仓库根目录用 Node.js 运行 [输入框回归测试](./test/input-textarea.test.cjs)。测试只用内置模块、合成节点和本地文件，无需安装依赖或浏览器插件。

```sh
node --test test/input-textarea.test.cjs
```

要复现旧行为，在[上游基线 `44e6484`](https://github.com/maboloshi/github-chinese/tree/44e6484e61f5418966c3d0f9627a6bc8916e42d0) 的独立副本中仅替换上述测试文件，运行同一命令。用 Node.js 24.19.0 测试，基线通过 14 项，表中前两种情况失败。本分支 16 项全部通过。

| 合成场景 | 基线占位提示 | 修复后占位提示 |
| --- | --- | --- |
| 单独插入输入框 | Search | 搜索 |
| 只更新占位提示，同一批次收到重复记录 | Search | 搜索 |
| 父容器与输入框同时插入 | 搜索 | 搜索 |
| 输入框自身或祖先命中忽略规则 | Search | Search |

## 原因与范围

`TreeWalker.nextNode()` 从子节点开始。输入框自身作为遍历起点时，它没有子节点，原来的循环就不会调用元素处理函数。现在，主脚本会检查输入框及其祖先的忽略规则，再调用原有的 `handleElementNode`。同批重复记录仍只处理一次。

这项补译只处理带有非空占位提示的 `text`、`search`、`url`、`tel`、`email`、`password` 和 `number` 输入框。评论正文和预格式文本中的输入框会跳过，按钮的提交值不受这项改动影响。

本次只改了简体中文主脚本，未同步其他发行脚本。回归测试模拟了一层 DOM 和词条查询，未在真实 GitHub 页面或浏览器脚本管理器中验证。

另运行了 19 份离线测试，排除了需要联网下载校验规则的 `issue-form-templates.test.cjs`。上游原版通过 116/118 项，本分支通过 122/124 项。两边失败的都是南大镜像的描述翻译按钮测试。

## 项目与许可

本分支基于沙漠之子维护的 [maboloshi/github-chinese](https://github.com/maboloshi/github-chinese)，原项目源自楼教主的 52cik/github-hans。保留原作者署名和 [GPL-3.0 许可](./LICENSE)。[返回项目首页](./README.md)
