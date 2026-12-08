# WinuxCmd PR #2036：Ctx/Io 规范 API 的 I18N 审核

审核日期：2026-12-08。

- WinuxCmd 基线：`1a7bf8ccd`（合并主线后），原 PR：`4d5d7e869`。
- I18N 基线：`61c32a2`，已查看主线最近的 catalog 重建记录；未覆盖其他工作树的翻译工作。
- 分别在基线和修复后的完整源码树执行 `scripts/i18n_batch.py extract`：均为 **3630** 个键，键集合与英文 fallback 全部相同；新增、删除、改文案均为 **0**。
- 本次只调整调用路径、宿主元数据注入和 panic 时 C 输出缓冲区的所有权；原有错误消息、命令帮助和翻译键不变。技术文档同步 ABI3 的 12 参数签名，并说明 Rust 调用者保留已写出的字节、C ABI 则保持 panic 时输出槽不变。
- 因 catalog 内容无变化，本次不修改 `catalogs/`，也不人为发布新的语言包版本。

## 已存在的 catalog 差异（本 PR 没有引入）

对 I18N 主线的 `catalogs/zh-CN/catalog.json` 执行完整 `scripts/i18n_batch.py validate` 仍非零：缺少 29 个键，多出历史键，并有 `command.look.synopsis`、`command.stdbuf.error.invalid_mode`、`command.stdbuf.synopsis` 三处 placeholder 不一致。由于 WinuxCmd 基线与本 PR 的英文提取结果完全相等，基线验证同样失败；不能把这个已存在的跨批次同步问题说成此架构 PR 新增的翻译回归，也不能报告 catalog 全量验证通过。

缺少键主要属于 chroot、logger、look、stdbuf、comm、dircolors、ln 和 main.update 的已合并变更。本次不删除不熟悉的历史翻译或以批量重建掩盖其他分支的待合入工作；维护者需在既有翻译同步任务中处理这些差异，并在改动 `catalogs/` 时提升 `VERSION`。
