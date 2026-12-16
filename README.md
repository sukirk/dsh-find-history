# dsh-find-history

**中文** | [English](README.en.md)

在 DSH Web 侧栏的「工作区」标题行添加一个搜索图标。点击后，搜索框在这一行展开，侧栏切换到搜索页；按你输入过的内容搜索所有工作区的会话，找回并打开忘记的对话。

插件版本与适配的 DSH 版本保持一致：`0.3.0` 适配 DSH `0.3.x`。

<p align="center">
  <img src="https://img.shields.io/badge/version-0.3.0-blue" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="license">
  <img src="https://img.shields.io/badge/DSH-0.3.0-7c3aed" alt="DSH">
  <img src="https://img.shields.io/badge/dependencies-0-brightgreen" alt="dependencies">
</p>

<p align="center">
  <img src="docs/panel.png" alt="搜索页结果：关键词高亮，每行显示会话标题、命中片段、工作区与时间" width="360">
</p>
<p align="center"><sub>搜索结果：关键词高亮，每行显示会话标题、命中片段、工作区和时间。</sub></p>

## 与自带搜索的分工

DSH 侧栏已有一个搜索图标，它按会话标题匹配；本插件检索的是消息正文。

| | 侧栏自带搜索 | 本插件 |
| --- | --- | --- |
| 检索对象 | 会话标题 | 消息正文：你输入的内容，可选每轮回答 |
| 适用场景 | 记得会话叫什么 | 记得某句话，但忘了它在哪个会话 |

## 优点

- **毫秒级返回**：索引在本地内存中扫描，无需等待外部服务。
- **安装后即可用**：纯 JavaScript，零依赖，无构建步骤，后台自动建立约 3MB 的本地索引。
- **只索引真实输入**：默认只收录你输入的内容，也可勾选「输出」同时检索每轮最终回答。
- **查询语义简单**：整段输入按字面量处理，`Aa`、`ab`、`.*` 只控制大小写、整词和正则；中文无需分词，直接子串匹配。
- **结果便于定位**：关键词高亮、悬停预览、点击跳转并定位到首个命中。
- **本地优先**：只读取本地会话日志，不访问外部网络。

## 安装

安装完成后刷新页面，侧栏「插件」页会出现「查找历史」，可随时停用。

**从 GitHub 源码安装**

```bash
dsh plugin --profile web add github:sukirk/dsh-find-history
```

**交由 AI 助手安装**

> 根据 `sukirk/dsh-find-history` 仓库中的 `INSTALL_GUIDE.md` 安装并验证该插件。

包为纯 JavaScript，无构建步骤，git 安装无需授权 `allowBuilds`。

## 用法

点击「工作区」标题行的放大镜图标（位于自带搜索图标左侧），输入关键词即可。`Esc` 或右侧 `×` 清空并收起，回到会话列表。

| 操作 | 说明 |
| --- | --- |
| 检索范围 | 默认只搜索你的输入；勾选「输出」后同时搜索每轮最终回答 |
| 空格、引号、`!` | 都是普通字符，不拆分关键词，也不作为查询语法 |
| `Aa` | 区分大小写 |
| `ab` | 整词匹配：只在查询首尾校验 ASCII 词边界，空格仍是字面量；中文按连续子串匹配，不启用近似放宽 |
| `.*` | JavaScript 正则，`^` 和 `$` 按行锚定；非法或高风险表达式会给出提示 |
| 排序 | 按时间（默认）或按相关度 |
| 筛选与分组 | 按工作区筛选，按会话分组查看命中位置 |
| 近似匹配 | 没有精确结果时按重叠字对或词的覆盖率放宽匹配（阈值 60%），并在界面标明；整词和正则不参与 |
| 键盘 | `↑` `↓` 选择结果，`Enter` 打开，`Esc` 关闭；提交过的搜索词保留最近 10 条 |
| 点击结果 | 打开会话并定位到首个命中；归档会话会先解除归档 |

<p align="center">
  <img src="docs/preview-hover.png" alt="悬停结果行时预览命中原文，关键词高亮" width="300">
</p>
<p align="center"><sub>悬停结果行可预览命中原文，命中处高亮。</sub></p>

## 隐私与数据

- 只读取会话日志，只写入 `~/.dsh/cache/find-history/` 下的本地索引。
- 索引保存你输入过的文本和可选的每轮最终回答，不复制会话日志原文；删除缓存目录即可清空。
- 不访问外部网络。检索通过本地同源路由 `/dsh-find-history/search` 完成。
- 归档会话不会被索引。

彻底卸载：

```bash
dsh plugin --profile web remove dsh-find-history && rm -rf ~/.dsh/cache/find-history
```

## 兼容性与限制

- 适配 DSH `0.3.x`（在 `0.3.0-rc.1` 上测试），需要 Node.js ≥ 22。目前仅在 Linux 上测试。
- 侧栏标题行没有公开插槽，入口图标通过注入 DOM 实现。若图标未出现：先刷新页面，再确认侧栏「插件」页里的「查找历史」处于启用状态。DSH 侧栏结构变化时可能需要适配。
- 高亮依赖浏览器的 CSS Custom Highlight API（Chromium 105+）；不支持时仍可滚动定位。
- 输出检索只包含每轮最终回答，不包含过程消息和工具调用。

## 开发与测试

```bash
npm test                                  # node --test
node --check index.mjs scan.mjs store.mjs backfill.mjs client.js
node scripts/bench-search.mjs             # 合成检索基准
```

更新日志见 [CHANGELOG.md](CHANGELOG.md)，开发说明见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

[MIT](LICENSE)
