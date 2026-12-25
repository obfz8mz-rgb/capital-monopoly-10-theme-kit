# 《资本大富翁：十人商战》副仓库 · 新地图 / 背景主题接入包

> 主仓库：<https://github.com/obfz8mz-rgb/capital-monopoly-10>  
> 本副仓库快照：主仓库提交 **`f100fa1`**（2026-12-26，v2：240s 交易 / 30 家隐藏量化基金 / 融券做空 / 总净资产 / DeepSeek flash1214 / POV 回放 / 不剧透）  
> 用途：拿到即可修改并接入**新地图美术 / 新背景主题**；两种取用方式——完整源码 ZIP，或按原路径单独提供的核心文件。

---

## 一、这里有什么

```text
capital-monopoly-10-theme-kit/
├─ README.md                          # 本文件
├─ THEME_INTEGRATION.md               # 新地图 / 标题页 / 大厅 / 弹窗背景接入改造指南（先看这个）
├─ capital-monopoly-10-source.zip     # 完整源码快照（不含 node_modules / .git / data）
│
├─ shared/config.js                   # ★ 核心：28 格、公司、板块、角色与规则常量
├─ server/room.js                     # ★ 核心：房间、玩家资料/头像、准备/开局、重连
├─ server/game/engine.js              # ★ 核心：权威游戏引擎（交易、帮派、群聊、事件视图）
├─ server/game/closing.js             # ★ 核心：收盘结算、IPO/中石油、泡沫、黑天鹅、终局
│
├─ public/js/game/game.js             # ★ 核心：主视图渲染顺序、缓存、HUD、面板、终局/高亮入口
├─ public/js/game/board.js            # ★ 核心：主题素材加载、地图/棋盘/格子/棋子绘制（换地图主战场）
├─ public/js/game/overlays.js         # ★ 核心：弹窗、泄露卡、终局、高光特写、设置、Toast
│
├─ public/js/title.js                 # ☆ 附带：标题页 Canvas 背景、开屏轮播、入场登记（含上传头像/姓名）
├─ public/js/lobby.js                 # ☆ 附带：等待大厅 Canvas 背景、地板、角色、道具、投掷
│
├─ public/themes/manifest.json        # ★ 主题清单（新增主题在此注册）
├─ public/themes/board-deepsea.json   # ★ 默认主题配置（复制它做新主题）
├─ public/themes/board-aurora.json    # ☆ 附带：第二套主题示例
└─ public/themes/README.md            # ☆ 附带：地图主题字段说明与替换指南
```

带 ★ 的是你点名的核心文件；带 ☆ 的是按你的补充要求顺带附上的文件（标题页/大厅背景，以及主题示例和字段文档）。**以上文件全部保持主仓库中的原始相对路径**，可以直接整块覆盖/对比主仓库同名文件，也可单独阅读。

### 方式 A：直接用完整源码 ZIP（推荐，立刻可运行）

`capital-monopoly-10-source.zip`（约 1.3MB，解压后约 1.8MB，共 56 个文件）：

- 由主仓库 `git archive` 生成，**不含 `node_modules/`、`.git/`、`data/`（运行时数据）**。
- 包含完整可运行源码：`server/`、`shared/`、`public/`（含全部 JS/CSS/HTML、主题 JSON、`public/assets/` 运行素材）、`package.json`、`package-lock.json`、`.env.example`、`.gitignore`、`README.md`。
- 已包含最新**开场自助上传头像与姓名**功能：`server/avatar.js`、`/api/avatars` 接口、`public/assets/characters`（供 AI 陪玩/回退）、`public/js/game/panels.js`、`public/js/theme.js`、`public/js/assets.js` 等不在上面核心清单里的依赖文件，都在 ZIP 里。

**运行：**

```bash
# 解压后进入目录（ZIP 内顶层目录为 capital-monopoly-10/）
cd capital-monopoly-10
npm install
npm start
# 打开 http://127.0.0.1:3000/?theme=deepsea&skipintro=1
# 第二套内置主题：http://127.0.0.1:3000/?theme=aurora&skipintro=1
```

环境：Node.js ≥ 20、npm；桌面 Chrome / Edge。首次 `npm install` 需要联网。没有 `zi chan/` 原始高清图、没有测试代码/测试数据、没有 `docs/screenshots`（精简仓库本来就不含）；运行素材 `public/assets/` 已齐备。

### 方式 B：只用单文件核心包

如果你已经有主仓库 `f100fa1` 的完整工作目录，只需要：

- 把本仓库根目录下同路径文件拷回你的主仓库（或在主仓库直接编辑）；
- 其中 **换主棋盘地图/背景** 的关键是 `public/themes/manifest.json`、`public/themes/board-*.json`、新美术素材，以及 `public/js/game/board.js`（必要时改 `game.js` / `overlays.js`）；
- **换标题页/大厅背景** 需要改 `public/js/title.js` / `public/js/lobby.js`（这两个页面背景目前不读取 `public/themes/*`，详见改造指南）；
- `shared/config.js` 决定 28 格、公司、板块 key，`server/*` 与主题视觉无关；只有新增格子/板块/规则时才需要动服务端。

---

## 二、接入新地图 / 背景主题：先记住三句话

1. **主棋盘**走「`public/themes/manifest.json` + `public/themes/board-*.json` + `public/assets/map/*`」驱动，绝大多数换皮**不用改服务端、不用改规则**；核心绘制在 `public/js/game/board.js`。
2. **标题页、等待大厅**的 Canvas 背景目前是**各自硬编码**在 `public/js/title.js`（`draw(ts)`）与 `public/js/lobby.js`（`render` → `drawBackdrop`）里的，**不会随地图主题切换**；要换它们或让它们跟随主题，改这两个文件（zip 内含其余 CSS/主题管理器依赖）。
3. 主题切换入口：标题页「地图主题」按钮、大厅「主题」按钮、对局内设置 / 键盘 `T`、URL `?theme=<id>`；`public/js/theme.js` 会自动读取 manifest 并加载所有主题；新增主题只需登记 + 加 JSON/素材。

完整字段、函数入口、改造路径、缓存与验证清单见 **[THEME_INTEGRATION.md](THEME_INTEGRATION.md)**，字段速查另见 [public/themes/README.md](public/themes/README.md)。

---

## 三、本次快照与主仓库的关系

- 本副仓库是主仓库 `f100fa1` 的**只读式接入快照**，不是主仓库的分支；主仓库后续改动不会自动同步到这里。
- 本副仓库额外包含：源码 ZIP、把核心文件放在根目录便于直接查看、以及 `THEME_INTEGRATION.md` 改造指南。
- 最新快照为 **v2 市场版**（交易 240s、30 家场外量化基金、融券做空、总净资产、DeepSeek API、全日志 POV 回放、免死金牌移除）；**主题/背景接入点与接口保持不变**（`board.js`/主题 JSON/素材路径未改），改动集中在市场规则、AI 与回放。详见主仓库提交 `f100fa1`；完整可运行源码以 ZIP 为准。
- 主仓库地址不变：<https://github.com/obfz8mz-rgb/capital-monopoly-10>（公开）。旧 64MB 历史归档是另一个私有仓库，与这里无关。
- 本副仓库不包含测试代码/测试数据、高分辨率原始 AI 源图；不包含 `.env`（仅 `.env.example` 在 ZIP 内）。运行时的 `data/archive/` 与 `data/uploads/avatars/` 会在启动/对局/上传后自动生成，已由 `.gitignore` 忽略。