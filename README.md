# dsh-preset-requirement-confirm

[中文](README.md) | [English](README.en.md)

[![npm](https://img.shields.io/npm/v/dsh-preset-requirement-confirm.svg)](https://www.npmjs.com/package/dsh-preset-requirement-confirm)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

一个「先确认、后执行」的 DSH Agent 预设：模型先把需求拆成子需求，用一次问卷逐题确认（选项、多选、手动填写、每题带通俗解释），你提交之后才开始执行。

这个包是一个组合包，包含两半：

- **Agent 预设（host）**：插入一行 `@deepseek-ai/dsh-agent-preset`，预设选择器里出现 **需求确认**。它同时通过 `./tool` 注册 `ask_user_question` 工具，schema 多一个每题可选的 `detail`。
- **浏览器样式（client）**：把每题的说明文本刷成选项释义的灰色（左右 24px 内缩由客户端自带的卡片样式负责）。

> 目标客户端：DSH 桌面端 **0.4.0-rc.2**（1.5.0 起；1.4.0 及更早面向 0.2.x，在 0.4.0 上会因 `engines.dsh` 不满足被运行时拒绝加载：`incompatible-version`）。

**用法**：用这个模式新建会话 → 描述任务 → 回答模型发来的问卷并提交。模型只在提交后执行；需要授权的操作会在审批面板显示模型写的 `justification`。

## 安装

1. 客户端侧边栏 → **插件** → **添加插件**。
2. 填 `dsh-preset-requirement-confirm@1.5.0`（或选择本地源码目录）。
3. **安装** → **立即启用**；若提示「改动在下次启动生效」，重启客户端。
4. 新建会话，在预设选择器里选 **需求确认**。

## 使用

1. 描述一个包含多个方面的任务。
2. 模型调用 `ask_user_question`：每题显示一段说明（`detail`）、若干选项（含 **以上皆可**）以及手动填写入口。
3. 你提交后模型才开始执行。
4. 需要你授权的操作，审批面板会显示模型写的 `justification`。

## 与出厂 `standard` 预设的差异

对齐 **0.4.0-rc.2** 的 `standard` 组合，只做两处改动：

- persona 的 `prefix` 增加四步工作流（拆解 → 问卷 → 等待确认 → 授权说明）；
- 禁用出厂的 `@deepseek-ai/dsh-tool-ask-user` 行，由本包的 `./tool` 注册**同名**工具，schema 多一个可选的 `detail` 字段。

其余行与 `standard` 完全一致（persona、progress-updates、agent-instructions、time-context、bash/pwsh、fs、jobs、schedule、skill、goal、计划模式、压缩、顶层 subagent 三行（`tool-subagent-control.interrupt: false`、`modelSelection` + `modelDiscovery`）、todo、web、tool-cordis、present、tool-document、plugin-manager、plugin-market）。0.4.0 的 `tool-fs` 不再写 `applyPatch`，默认跟随 `edit`，因此本模式与 `standard` 一样提供 `apply_patch`；upstream 已删除的 `workflow-ptc` / `tool-workflow` 行、`delegation` 分组不再出现；`skill-filesystem` 与 `standard` 一样挂载 `@deepseek-ai/dsh-agent-preset/skills` 目录。`tools/validate.mjs` 会直接读取当前客户端的 `standard.patch.yml` 做逐行比对，客户升级导致组合漂移时会报错，而不会静默丢行。

同名注册是刻意的：问卷卡片与工具行靠 `ask_user_question` 这个名字关联，改名会破坏「关闭卡片后从工具行重新打开」等集成。

## 为什么需要浏览器半区

0.2.2 起的问卷卡片（`dsh-client-ui-user-questions`）滚动区结构是：第一个子元素是**题目标题块**，第二个才是每题的 `detail` 说明块，第三个是带 `role` 的选项块（0.4.0-rc.2 仍保持这一结构与顺序）。客户端已给说明块 `margin: 0 24px 8px`，与标题块的 `margin: 5px 24px 0` 内缩一致，因此**对齐已由客户端自带**；说明块仍继承卡片的主文字色。

浏览器半区只补一条规则：

```css
[data-question-scroll] > div:nth-child(2):not([role]) {
  color: var(--dsw-alias-label-tertiary);
}
```

选择器锚定结构而不是 class 名：CSS Module 的 class 名每次构建都会变，而 `data-question-scroll`、子元素顺序、不带 `role` 的说明块、带 `role` 的选项块是稳定的。没有 `detail` 的题目，第二个子元素是选项块（带 `role`），因此规则不会误伤。样式节点挂在插件 fiber 上，禁用或重载时自动移除。

> 注意：1.3.0 的 `> div:first-child:not([role])` 规则不能沿用。0.2.2 起第一个子元素是标题块，旧规则会把标题刷成灰色并再内缩 24px。

## 已知限制

- **选择器依赖卡片结构。** 如果未来客户端去掉 `data-question-scroll` 或调整子元素顺序，样式会静默失效，但不会破坏布局。
- **只影响通用问卷卡片。** 计划评审卡、已作答回放卡不使用 `data-question-scroll`。
- **预设是软约束。** 模型仍可能跳过问卷；需要硬性拦截时请配合沙箱与审批策略。
- **审批说明不是独立折叠区。** 插件通过 persona 要求模型写清楚 `justification`，不修改客户端。

## 兼容性

目标客户端 **0.4.0-rc.2**（`package.json` 的 `engines.dsh` 声明为 `>=0.4.0-rc.2 <0.5.0`；`engines.node` 跟随该版本要求 `^24.22.3 || >=26.13.1`）。全部 JavaScript 都不 import `@deepseek-ai/*`：host 半区只用 `ctx.tools.register()` 与 `ctx.userQuestions.ask()`，client 半区只用浏览器模块加载器与 DOM。

已在 0.4.0-rc.2 上核对：`ask_user_question` 的旧版（`legacy`）请求/结果形状未变、`ctx.tools.register()` 仍接受原始定义（`parameters` JSON Schema + `output { schema, render }`，工具声明 `host: 'independent'`，与出厂的 `ask_user_question` 一致）、`userQuestions` 仍接受并回传 `detail`、`dsh.client` 清单字段（`platform` / `immediately`）与 `window.__ModuleLoader__.load` 包装未变。

## 目录结构

```
dsh-preset-requirement-confirm/
├── package.json         # dsh.bundle.patch（host 补丁）+ dsh.client（浏览器半区）
├── cordis.patch.yml     # 预设声明 + bundle 级行
├── lib/index.js         # bundle 行 host 半区：惰性
├── lib/tool.js          # 预设行：注册带 detail 的 ask_user_question
├── lib/client.js        # 浏览器半区：说明文本配色
└── README.md
```

## 卸载

在 **插件** 里禁用或移除该组合包，然后重启客户端。

## 开发

```powershell
node --check lib/index.js
node --check lib/tool.js
node --check lib/client.js
node tools/validate.mjs   # 读取 app.asar：行名可解析性 + 与当前 standard 逐行比对 + 问卷卡结构锚点
```

`tools/validate.mjs` 默认读取 `F:\DSH-Official\resources\app.asar`；换机器或客户端升级后可用 `--asar <路径>` 指定，或用 `--official <已提取的问卷卡 client.js>` 只跑卡片结构检查。

## 许可

MIT。与 DeepSeek 官方无隶属关系。
