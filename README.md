# 原神参考资料数据集（非官方）

一份面向阅读、检索与 AI Agent / RAG 接入的《原神》公开中文文本参考数据集，整理自正式服已公开的社区 Wiki 文本，省去重复爬取与基础清洗成本。

> 本仓库采取**渐进式发布**：仅收录经过核验、格式统一的确定性数据模块，后续逐步补充其余已校对内容。版本变更详见 [CHANGELOG.md](CHANGELOG.md)。

## 当前已收录内容

```text
.
├── README.md
├── CHANGELOG.md
├── LICENSE
├── 角色档案/
│   ├── 传说任务索引.json    # 51 份已核验角色传说任务 / 纳塔部族纪闻总索引
│   └── <角色名>/
│       ├── 基础档案.json    # 119 名角色的核心属性与简介
│       ├── 人物故事.json    # 119 名角色的完整人物故事（952 篇）
│       ├── 语音语料.json    # 119 名角色的好感与战斗语音（8,605 条）
│       ├── 生日邮件.json    # 112 名角色的历年生日邮件与附件（455 封）
│       └── 传说任务/*.md    # 48 名角色的 51 份传说任务 / 部族纪闻（带 YAML Frontmatter）
└── 剧情库/
    ├── 魔神任务/
    │   ├── index.json       # 47 篇已核验魔神任务的元数据与时间线总索引
    │   └── <章节>/*.md      # 带 YAML Frontmatter 的完整魔神任务剧情 Markdown
    └── 版本活动/
        ├── index.json       # 42 篇已核验版本活动的元数据与时间线总索引
        └── <大版本>/*.md    # 带 YAML Frontmatter 的活动剧情正文 + 配套角色与梗概
```

## 数据格式说明

本项目采用 **JSON + Markdown 混合格式**，兼顾程序解析与人类/Agent 阅读：

- **结构化条目（JSON）**：统一使用 UTF-8（无 BOM）、`LF` 换行、2 空格缩进。
  - `基础档案.json`：包含 `character`、`category`、核心字段（`name` / `title` / `constellation` / `birthday` / `affiliation` / `region` / `element` / `weapon` / `description`）及可选 `extra`。
  - `人物故事.json`：包含 `stories` 数组，每项含 `order`、`kind`（`detail` / `story` / `special` / `power` / `extra`）、`title`、`content`。
  - `语音语料.json`：包含 `voices` 数组，每项含 `order`、`group`、`title`、`text`。
  - `生日邮件.json`：包含 `birthday`（`MM-DD`）与 `mails` 数组，每封邮件含 `year`、`date`（`YYYY-MM-DD`）、`sender`、`title`、`content`、`attachments`（`name` + `count`）。
- **长叙事与分支对话（Markdown + YAML Frontmatter）**：
  - `剧情库/魔神任务/<章节>/*.md`：顶部统一提供 YAML Frontmatter（`timeline_order`、`chapter`、`act`、`title`、`region`、`version`、`quest_count`、`characters`、`key_npcs`），配套 `剧情库/魔神任务/index.json`。
  - `剧情库/版本活动/<大版本>/*.md`：顶部统一提供 YAML Frontmatter（`timeline_order`、`version`、`series`、`title`、`quest_count`、`summary_file`、`characters`、`key_npcs`），配套 `剧情库/版本活动/index.json` 与 `——角色与梗概.md` 渐进摘要。
  - `角色档案/<角色名>/传说任务/*.md`：顶部统一提供 YAML Frontmatter（`quest_subtype`、`character`、`region`、`chapter`、`act`、`title`、`quest_count`、`characters`、`key_npcs`），配套 `角色档案/传说任务索引.json`；纳塔角色对应部族纪闻已标注 `quest_subtype: tribal_chronicle`。
  - 世界观资料及其他角色模块将在后续版本分批上线。

## 打包下载

每个版本均在 [GitHub Releases](https://github.com/xnshf/genshin-lore-dataset/releases) 提供 `.7z` 与 `.zip` 两种格式的完整确定性数据压缩包，可直接下载使用。

---

## 版权与免责声明（Copyright & Disclaimer）

1. **非官方声明**  
   本项目为非官方粉丝/爱好者自发整理的开源数据仓库，与上海米哈游网络科技股份有限公司（miHoYo / HoYoverse）及其关联公司**无任何隶属、赞助或官方合作关系**。

2. **内容版权归属**  
   本仓库中所有《原神》游戏角色设定、人物故事、语音文本、任务对话及世界观设定等原始内容的著作权及相关知识产权，均归**米哈游（miHoYo / HoYoverse）**所有。

3. **数据来源说明**  
   本仓库文本均整理自互联网公开的社区资料库（包括但不限于 BiliGame 原神 Wiki、米游社 Wiki 等），仅收录**正式服已公开内容**，不收录任何未公开/测试服泄露信息，也不包含游戏原始客户端文件、音频、立绘等二进制资源。相关社区 Wiki 编辑成果请同时遵守原站点授权协议（如 CC BY-NC-SA 4.0）。

4. **使用限制（仅限非商业用途）**  
   本仓库内容**仅限个人学习、学术研究、技术测试（如 RAG / 文本检索）及非商业同人参考使用**，**严禁用于任何商业用途**。使用本数据集产生的任何后果由使用者自行承担，请严格遵守《原神》同人创作指引及相关法律法规。

5. **权利人删除渠道（Takedown Notice）**  
   如版权方或相关权利人认为本仓库中的任何内容侵犯了您的合法权益，请通过本仓库 **GitHub Issues** 或联系账号维护者告知，我们将在收到通知并核实后**第一时间配合删除或下架相关内容**。
