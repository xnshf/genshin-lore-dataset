# 更新日志（Changelog）

本文件记录 `genshin-lore-dataset` 公开仓库各版本的确定性数据发布与格式变更。

## [v0.2.0] - 2026-12-25

### 新增（确定性 JSON 数据模块）
- **基础档案**（`角色档案/<角色名>/基础档案.json`）：新增 **119 名角色**的基础档案 JSON，统一核心字段（`name`、`title`、`constellation`、`birthday`、`affiliation`、`region`、`element`、`weapon`、`description`），扩展属性保留在 `extra` 中。
- **语音语料**（`角色档案/<角色名>/语音语料.json`）：新增 **119 名角色**的好感与战斗语音 JSON，共 **8,605 条**语音，按 `group` / `title` / `text` 结构化存储。
- **生日邮件**（`角色档案/<角色名>/生日邮件.json`）：新增 **112 名角色**（含派蒙）的历年生日邮件 JSON，共 **455 封邮件、1,020 条结构化附件**；日期统一为 `YYYY-MM-DD`，每封邮件保留实际发件人字段 `sender`（如雷电将军邮件的 `sender` 为 `"影"`）。

### 文档与发布
- 新增 `CHANGELOG.md` 记录仓库更新历史。
- 更新 `README.md` 目录结构与各 JSON 模块格式说明。
- 发布 `v0.2.0` 归档包（`.7z` 与 `.zip`）。

---

## [v0.1.0] - 2026-12-25

### 首次发布
- **人物故事**（`角色档案/<角色名>/人物故事.json`）：首批上线 **119 名角色**的结构化人物故事 JSON，共 **952 篇**故事，附带轻量分类字段 `kind`（`detail` / `story` / `special` / `power` / `extra`）。
- 建立仓库规范与合规声明：`README.md`（含版权归属、非商用限制与权利人下架渠道）、`LICENSE`、`.gitattributes`（统一 UTF-8 无 BOM 与 `LF` 换行）。
- 发布 `v0.1.0` 归档包（`.7z` 与 `.zip`）。
