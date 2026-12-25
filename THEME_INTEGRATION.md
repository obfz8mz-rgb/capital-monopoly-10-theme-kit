# 新地图 / 背景主题接入改造指南

> 面向：直接接手改代码的人 / 另一个 AI。  
> 版本：主仓库 `capital-monopoly-10` 提交 `f100fa1` 快照（2026-12-26，v2 市场版：主题 API 未变，行号已偏移）。  
> 配套：根目录 `README.md`、`capital-monopoly-10-source.zip`、`public/themes/README.md`。

---

## 0. 一张图看懂视觉分层

| 界面 | 画布/载体 | 背景出处 | 是否随 `public/themes/*` 切换 |
| :--- | :--- | :--- | :--- |
| 标题页 | `#title-canvas`（1920×1080 逻辑） | `public/js/title.js` → `draw(ts)`（硬编码渐变/网格/光环/环形棋盘/折线） | **否（独立视觉）**；仅「地图主题」按钮文字随主题更新 |
| 开屏轮播 / 入场登记 | DOM + `public/css/style.css` + Canvas 角色图 | `public/index.html`、`style.css`；规则图 `public/assets/rules/rule-1..3.webp` | 否 |
| 等待大厅 | `#lobby-canvas`（1920×1080 逻辑） | `public/js/lobby.js` → `render()` → `drawBackdrop()`（硬编码明亮休息室） | **否（独立视觉）**；按钮文字随主题更新 |
| 主棋盘（含 4K 录制画布） | `#game-canvas`（逻辑 1920×1080，backing 3840×2160） | `public/themes/board-*.json` → `public/js/game/board.js` → `drawBoardStatic()` → `renderBoardLayer()` | **是**；`?theme=`、`T`、设置、标题/大厅按钮 |
| 主棋盘上的 HUD / 资产榜 / 面板 / 底栏 | 同一 `#game-canvas`，`game.js` 各 render 方法 | 主要读 `this.theme.palette`；部分固定深色值 | 部分（palette 驱动；固定值需自行替换） |
| 决策/选择器/群创建/设置弹窗、泄露卡、终局、高光 | 同一 `#game-canvas`，`overlays.js` | 部分读 `view.theme.palette`；大量固定深色/纸张色 | 部分（固定值需自行替换） |
| 股市/帮派/群聊/手牌面板 | `public/js/game/panels.js`（在 ZIP 内，不在单文件核心清单） | 读 `this.theme.palette` | 基本是 |
| 大会员/AI 陪玩/帮主/规则头像 | `public/assets/characters/*.webp`、`rules/*.webp` | 固定文件；真人头像由用户开场自上传（`/api/avatars`） | 否 |

**结论**：换主棋盘地图/背景主题 → 改主题 JSON + 美术素材（+ 必要时 `board.js`）；换标题页/大厅背景 → 必须改 `title.js` / `lobby.js`；改弹窗/终局/高光的气质 → 改 `overlays.js`（必要时给主题 JSON 加字段）。

---

## 1. 只换主棋盘地图/背景（最常见，不动服务端）

### 1.1 三步新增一套主题

1. **准备素材**：放到 `public/assets/map/`（或任意 `public/` 下路径；JSON 里用根路径 `/...` 引用）：
   - `backdrop`：1920×1080 全屏背景（SVG / PNG / WebP / JPG 均可）；**不要画 28 格和 HUD**，它们由代码绘制并盖在上面。
   - `board`：800×800 棋盘底框，绘于 (480,112)；建议只画外框/角饰/中央环纹，28 格会覆盖其上。
   - `tileTexture`（可选）：叠在格子上、透明度约 12% 的纹理。
   - `icons`（可选）：`swan / windfall_subsidy / windfall_unicorn / windfall_hot / windfall_angel / internet_lao / internet_live / internet_layoff / internet_reversal / gang_short / gang_shield / gang_exempt / gang_intel / company` 对应的图标图；覆盖默认矢量图标。
2. **复制配置**：`public/themes/board-deepsea.json` → `public/themes/board-<newid>.json`，改：
   - `id`（唯一，与 manifest 的 `id` 一致）、`name`、`subtitle`；
   - `palette`（顶部/面板/文字/强调/涨跌红绿等）；
   - `board.assets.backdrop` / `board` / `tileTexture` / `icons`；
   - `board.tile`（底色/圆角/内缩/顶部色带）、`board.special`（黑天鹅/风口/互联网/帮派/退市）、`board.sector`（tech/realty/finance/consumer/energy 五套色）、`board.token`、`board.labels`。
3. **登记清单**：在 `public/themes/manifest.json` 的 `themes` 追加：
   ```json
   { "id": "my-map", "name": "我的地图", "subtitle": "自定义主题", "file": "/themes/board-my-map.json", "swatch": ["#081226", "#FFB020", "#33E0FF"] }
   ```
   刷新页面即可在标题页/大厅/对局设置/`T` 键切换；或直达 `?theme=my-map`。

### 1.2 最小 JSON 改动示例（只换主棋盘背景图 + 配色）

```jsonc
{
  "id": "my-map",
  "name": "雨夜霓虹",
  "subtitle": "自定义 · 雨夜霓虹 × 琥珀金",
  "palette": { /* 复制 deepsea 的 palette，改 bgTop/bgBottom/gold/cyan 等 */ },
  "board": {
    /* 复制 deepsea.board 的 tile/token/labels/sector/special/boardFrame */
    "assets": {
      "backdrop": "/assets/map/my-map-backdrop.webp",   // 新图 1920×1080
      "board": "/assets/map/my-map-board.webp",         // 新图 800×800
      "tileTexture": "/assets/map/my-map-paper.png",    // 可空
      "icons": {}                                       // 可覆盖特殊格图标
    }
  }
}
```

> 无需重启服务：`public/` 为静态资源，改 JSON/图片后刷新（必要时 `Ctrl+F5`）即可。  
> `public/js/game/board.js` 里 `loadThemeArt(theme)` 会预加载 `board.assets` 下的**所有键**：字符串键 → `loadImage(url)`，`icons` 对象 → 键值对图片；因此你可以先在 JSON 中加自定义素材键（如 `backdropTop`），再到 `board.js` 中读取 `art.backdropTop` 使用。

### 1.3 什么时候必须改 `board.js`

| 需求 | 改哪里（`public/js/game/board.js`，行号为本快照近似值） |
| :--- | :--- |
| 换主题 JSON 里的现成素材/配色 | 不用改代码，只改 JSON/图片 |
| 在背景上叠加新的装饰层/前景层/光效 | `drawBoardStatic(ctx, state, theme, art, time)`（约 103 行）：在背景绘制段后 `ctx.drawImage(art.<新键>, ...)`；需要动画时，不能留在静态缓存，应在 `GameView.render()` 每帧绘制（见 §3） |
| 改 28 格的样式/特殊格底板/文字 | `drawBoardStatic` 内 145 行起的格子循环；或改 `board.tile / sector / special` 字段 |
| 改格子几何/棋盘位置/尺寸 | 改 **`public/js/game/geometry.js` 的 `BOARD`**（和 `shared/config.js` 的 `RING_COORDS / BOARD_CELLS`）；JSON 里的 `board.origin/cellSize` 当前只作配置说明，实际坐标以 `geometry.js` 为准 |
| 改棋子/头像圆环 | `drawToken(ctx, player, x, y, theme, opts)`（约 337 行）、`charImage(owner)`（约 17 行，支持自上传头像） |
| 新增图标/替换图标绘制逻辑 | `iconForCell(cell)`（约 63 行）与 `drawIcon(...)`（`public/js/game/icons.js`，在 ZIP 内） |
| 改变格子悬停/落格高亮 | `drawCellHighlight`（约 375 行）、`game.js` 的 `renderHoverCell`（约 1070 行） |
| 新素材在运行时变化（如切换昼夜、按轮次换图） | 把影响绘制的变量纳入 `boardSignature(state, theme)`（约 51 行）或直接在 `GameView.render()` 中调用 `this.boardSig=''` 强制重建静态层；否则缓存不刷新 |
| 给标题页/大厅用素材加载 | 在对应文件里自行 `new Image()` / `loadImage()`（`public/js/assets.js`，ZIP 内）；`theme.js` 只加载 JSON，不加载标题/大厅背景图 |

> **缓存机制**：`GameView.render()` 用 `boardSignature(state, theme) + (this.themeArt ? ':art' : ':noart')` 判断是否重建 `layer`（静态棋盘层）。签名包含 theme.id、round、phase、各公司价格/控股/退市、已触发黑天鹅、玩家及头像加载状态。新增会改变静态画面的内容时，记得扩展 `boardSignature` 或在主题切换/素材加载完成的 `.then()` 里重置 `this.boardSig = ''`。

---

## 2. 核心文件职责与改动地图

| 文件 | 在主题/背景接入中的职责 | 什么时候需要动它 |
| :--- | :--- | :--- |
| `shared/config.js` | 定义 28 格（`BOARD_CELLS`）、12 家公司（`COMPANIES`/`IPO_POOL`/`CNPC`）、板块 key（`tech/realty/finance/consumer/energy`）、`CHARACTERS`（现为 AI 陪玩/回退角色）、卡牌、黑天鹅等。**不包含主题配置/美术路径**（`CHARACTERS.image` 除外） | 仅当新增/替换公司、板块、格子、AI 角色/回退图时；纯换皮不需要 |
| `server/room.js` | 房间、真人席位（替换 AI 位）、玩家资料 `name/avatarUrl`、准备/倒计时、大厅/对局状态广播、`lobby:state`、`session:resume` | 主题接入不需要；新增服务端玩家字段/新大厅状态时才动（例如给玩家加“称号”传送到客户端） |
| `server/game/engine.js` | 权威游戏引擎：开盘、掷骰落格、交易、控股、卡牌、帮派、群聊/泄露、`viewFor`（含玩家 `avatarUrl`/`name` 等视图字段） | 主题不需要；新增玩法/新板块规则/新公司数据时才动 |
| `server/game/closing.js` | 收盘：IPO/CNPC 阴跌、泡沫、强平、保护费、狙击、兜底、补贴、K 线、终局 `final.rankings`（含 `avatarUrl`） | 主题不需要；改经济机制/终局展示数据时才动 |
| `public/js/game/board.js` | **换地图主战场**：`loadThemeArt`、`getThemeArt`、`boardSignature`、`drawBoardStatic`、`renderBoardLayer`、`drawToken`、单元格高亮、控股股东头像 | 新增地图绘制层/素材 hook/格子样式/棋子系统；只改 JSON 时可不动 |
| `public/js/game/game.js` | 主视图 `GameView`：进入时初始化主题 & 监听切换（约 168–188 行）；`render()`（约 887 行）定义 1 静态棋盘层 → 2 棋子/波纹 → 3 中央屏 → 4 顶部/角标/泡沫 → 5 资产榜 → 6 右侧面板 → 7 底栏/设置 → 8 泄露卡 → 9 Toast → 10 模态 → 11 终局 → 12 高光 → 13 hover 提示的绘制顺序；HUD 方法 `renderTopBars`（约 1134）、`renderCentralScreen`（1279）、`renderLeaderboard`（1461）、`renderBottomBar`（1572）、右侧面板委托（1691+）；`enter()` 重置 `theme/themeArt/boardSig` 并 `loadThemeArt(theme)` | 想加**主棋盘之外的整屏背景层**、改变 HUD/排行榜/中央屏的图形与配色、改绘制顺序/缓存、让某图层动起来时；**如果只改 board 主题 JSON 则一般不用动**（除非 palette 不足） |
| `public/js/game/overlays.js` | 所有弹窗/遮罩/卡面/终局/高光：`drawModalBackdrop`（约 29 行，固定深色 `rgba(2,6,16,alpha)`）、`_renderToasts`（68）、`_renderLeakCard`（105，米黄纸张/红章固定色）、`_renderModal`（219）及 `_renderDecisionModal`（226）/`_renderPickerModal`（290）/`_renderGroupCreateModal`（364）/`_renderSystemModal`（428）、`_renderFinalOverlay`（474，深色渐变/金色固定）、`_renderHighlightOverlay`（608，色调用 `toneColor`） | 换主题后弹窗/泄露卡/终局/高光观感不协调，或想给高光换背景/装饰时。弹窗大量用 `view.theme.palette`，但遮罩、纸张、终局渐变等为固定色，需逐处替换或改成读 `theme.palette`/新增字段 |
| `public/js/title.js` | 标题页 `TitleScreen`：Canvas 背景 `loop(ts)`（约 646）→ `draw(ts)`（约 652 起，渐变/网格/光晕/环形棋盘/跃升折线/粒子）；开屏轮播（`openCarousel` 约 412；规则图来自 `RULE_IMAGES`）；入场登记（上传头像/姓名、随机取名、节奏、加入房间） | **标题页背景/动画换肤**：改 `draw(ts)` 内的背景绘制（见 §4）。另：标题/入场 DOM 样式在 `public/css/style.css`（ZIP 内） |
| `public/js/lobby.js` | 等待大厅 `LobbyView`：`render(ts,dt)`（约 477）→ `drawBackdrop(c,time,loading)`（约 541，墙/地板/网格/装饰）→ `drawReadyZone` / `drawProp` / `drawPlayer` / `drawEmote` / `drawProjectile` / `drawBursts` / `drawAim`；名单 DOM、输入/投掷/倒计时等 | **大厅背景/地面换肤**：改 `drawBackdrop`（`render()` 第一帧调用；含 loading 状态）；若新背景是深色，记得同时调整姓名条、提示文字等对比度。大厅 DOM HUD 样式在 `style.css`（ZIP 内） |
| `public/themes/manifest.json` | 主题清单：`default` + `themes[{id,name,subtitle,file,swatch}]`；`public/js/theme.js` 读取它并加载每个 `file`；标题/大厅/对局切换器读取 `themeList()` | 新增/删除主题、改默认主题、改显示名/色卡 |
| `public/themes/board-deepsea.json` | 默认主题完整字段示例；复制为新主题的模板；结构：`palette` + `board{tile,token,labels,sector,special,boardFrame,particles,assets}` | 新建主题时复制；一般不用直接改 deepsea（它是默认主题） |
| `public/themes/board-aurora.json` | 第二套主题：深色霓虹风示例（说明不是只能做深海军蓝+金） | 可作第二种风格的参考；或直接改它 |
| `public/themes/README.md` | 地图主题字段、素材、图标键、新增主题步骤 | 给美术/前端看；改字段后可同步更新 |

> **不在单文件核心清单、但在 ZIP 里且改主题时会用到**：`public/js/theme.js`（主题加载/切换/监听）、`public/js/assets.js`（图片加载、`avatarSrc`、`drawAvatar`）、`public/js/game/draw.js`（文字/圆角/K线等绘图工具）、`public/js/game/geometry.js`（`BOARD`、`PANEL`、`LEFT_PANEL`、`ACTION_BAR`、`cellRect/tokenPos`）、`public/js/game/icons.js`（矢量图标库）、`public/js/game/panels.js`（右侧四面板）、`public/index.html`、`public/css/style.css`、`public/assets/map/*`、`public/assets/characters/*`。需要改面板/标题 DOM/CSS 时从 ZIP 取。

---

## 3. `game.js`：加全屏背景/新图层的正确入口

`GameView.render(ts)`（约 887 行）每次重绘：

```js
const sig = boardSignature(this.state, theme) + (this.themeArt ? ':art' : ':noart');
if (sig !== this._lastBoardSig || this.boardSig !== sig) {
  renderBoardLayer(this.layerCtx, this.state, theme, this.themeArt); // 静态层：背景+棋盘+28格+标签
}
c.drawImage(this.layer, 0, 0, 1920, 1080);
// 之后依次：renderRipples / renderTokens / renderHoverCell / renderCentralScreen /
// renderTopBars / renderLeaderboard / renderRightPanel|CollapsedRail / renderBottomBar /
// renderSystemButton / renderLeakCard / renderToasts / renderModal / renderFinalOverlay /
// renderHighlightOverlay / renderHoverTooltip
```

- **新“主棋盘背景图”** → 放 `board.assets.backdrop`，`drawBoardStatic` 会画在 1920×1080 最底层，并叠加深色渐变暗角以保证 HUD 可读（`drawBoardStatic` 约 117–132 行）。若新背景很亮，请改这些暗角 alpha 或让主题 schema 控制。
- **额外动态背景层（雨、雪、粒子、水印）** → 在 `render()` 中 `c.drawImage(this.layer...)` 之后、`renderTokens` 之前每帧绘制；不要塞进静态层，否则不会动。需要缓存计时/状态可加在 `GameView` 的 `resetRuntime`/`enter`。
- **全屏覆盖渐变/花纹** → 同样在 `render()` 中适当位置绘制；注意高光/终局/模态在最后，仍是全屏覆盖，避免在它们之上再叠东西导致文字被盖。
- **HUD 颜色**：`renderTopBars/renderCentralScreen/renderLeaderboard/renderBottomBar/renderRightPanel` 大多 `const P = this.theme.palette`，优先通过 JSON `palette` 适配；仍有固定 hex/深色底（如面板内卡片、阴影），需在相应函数替换。
- **主题切换**：`enter()` 订阅 `onThemeChange`（约 179 行）：重设 `this.theme`、`this.themeArt`、`this.boardSig=''`、`loadThemeArt(theme)`。若你在 `GameView` 加了自定义图片/背景状态，在这里一起 reload 并重置 `boardSig`。
- **列表/面板**：`renderLeaderboard` 的头像通过 `getImage(avatarSrc(p))`，支持真人自上传头像；若更换布局，注意排行榜宽 300（x=24,y=88）、面板在 x=1440,y=88,w=456,h=952、底栏 y=940；改动 `geometry.js` 时同步这些常量与热点。

---

## 4. 标题页背景（`public/js/title.js`）

位置：`draw(ts)` 约 **652 行**起，`loop(ts)` 约 646 行。

- 当前硬编码背景序列（典型改造点）：
  - 全屏渐变 `#060E1C → #0A1427 → #0D1B33`（659–664 行）；
  - 64px 网格线（665–673）；
  - 三个径向光晕（675–690，金/青/紫）；
  - 右侧抽象环形棋盘 + 28 节点 + 跃升折线/柱状 + 菱形（692–约 760）；
  - 漂浮粒子（约 760–775）；
  - 左侧暗角与底部暗角（约 777–790），保证左侧主标题文案可读。
- **换标题背景的推荐做法（最小侵入）**：
  1. 在 `TitleScreen` 构造时预加载新背景图：`this.bgImg = new Image(); this.bgImg.src = '/assets/title/my-title-bg.webp';`（或使用 `public/js/assets.js` 的 `loadImage`，需从 ZIP 取 `assets.js` 一起用）。
  2. 在 `draw(ts)` 开头渐变 fillRect 之后，`if (this.bgImg?.complete && this.bgImg.naturalWidth) c.drawImage(this.bgImg, 0, 0, W, H)`；然后按需保留/去掉原网格/光晕/环形几何/粒子几段。
  3. 新背景若偏亮/复杂，保留下方左侧暗角（`lg` 渐变与 `vg` 径向暗角），并可调大 alpha 保证标题/副标题/按钮可读。
  4. 改完刷新页面；标题背景**不需要服务端改动**。若同时改标题排版/按钮样式，编辑 `public/index.html` 与 `public/css/style.css`（ZIP 内）。
- **入场登记浮层**（上传头像+姓名）由 DOM + Canvas 生成的首字头像/本地预览组成；背景视觉由 `public/css/style.css` 的 `.char-card`、`.avatar-*` 控制（ZIP 内）。若标题背景整体换风格，建议同步改 `.char-card` 底色/边框，避免弹层还是旧深海军蓝。
- **轮播规则图**：`public/js/assets.js` 的 `RULE_IMAGES` 指向 `/assets/rules/rule-1..3.webp`；要换 3 张开场图直接替换这三个文件（推荐 1920×1080）。本轮播/规则的文字罩层/进度条在 `style.css`、`title.js` 的 `openCarousel` 等。

### 让标题背景跟随“地图主题”自动切换（可选进阶）

目前标题页不读取 `board-*.json`。若想与所选主题联动：

1. 在主题 JSON 增加独立段（例如 `title: { bgImage, accent, ... }`），不要和 `board` 混在一起；
2. `TitleScreen` 已 `import { currentTheme, onThemeChange } from './theme.js'` 并在构造里订阅 `onThemeChange`（目前只更新按钮文字）；把回调扩展为更新 `this.theme = theme`、重新加载 `theme.title.bgImage`、重置背景动画；
3. `draw(ts)` 里用 `this.theme.title.xxx` 或 `currentTheme()` 取色/取图；未配置 `title` 段时回退旧渐变，保证 `board-aurora.json` 等旧主题不崩。
4. 切换主题后 `theme.setTheme` 会立刻通知所有监听者；不必刷新页面。

---

## 5. 等待大厅背景（`public/js/lobby.js`）

位置：`render(ts,dt)` 约 **477 行**；背景在 `drawBackdrop(c, time, loading)` 约 **541 行**起。

- 当前是**明亮“证券交易所休息室”**风格（与深色标题/主棋盘形成冷暖对比）：
  - 顶部深色墙面 `#0D1B30 → #12243C`，约 18% 高度处切到浅色地板 `#DCE9F3 → #E8F1F7 → #D3E2ED`（543–550 行）；
  - 墙面顶部装饰色条、左侧 `TRADING FLOOR · A 区`、网格地板、同心圆/斜线装饰、四角括号、底部地面属性等（551 行后）；
  - `drawReadyZone`（约 663）画中央准备确认区；`drawProp`（722）道具；`drawPlayer`（757）头像/名字/光圈；`drawEmote`（853）、`drawProjectile`（887）、`drawBursts`（928）、`drawAim`（950）等。
- **换大厅背景的推荐做法**：
  1. 在 `LobbyView` 进入/构造时预加载背景图（`/assets/lobby/...` 1920×1080；也可直接用 `loadImage` from `assets.js`）。
  2. 在 `drawBackdrop(c, time, loading)` 最前面 `c.clearRect(0,0,1920,1080);` 后画新背景 `drawImage`，再决定保留哪些原有叠加（网格/地板线/装饰）；随后 `render()` 会继续画准备区/道具/玩家。
  3. 若换成深色背景：把准备区文字/“已准备”计数、玩家名条、提示卡片（`drawReadyZone`、`drawPlayer` 中名称条 `fillRound(..., 'rgba(15,28,48,0.82)')` 等）、底部 HUD 的文字颜色改亮；反之亦然。大厅 DOM HUD 在 `style.css`（ZIP 内）。
  4. 原布局按 1920×1080 逻辑设计，人物在中心环附近活动（`CENTER = {x:960,y:585}`，`server/room.js` 顶部）；**只换背景图**时保持中心区较空旷即可，不需要动坐标。
- **让大厅背景跟随主题**：与标题页同理——`LobbyView` 已有 `onThemeChange(() => this.syncThemeLabel())` 订阅（约 65 行）；可在回调里更新 `this.theme`/重载背景图；在 `drawBackdrop` 里读取 `currentTheme()` 的自定义段并回退旧明快风格。
- 注意 `drawBackdrop(c, time, loading)` 的 `loading=true` 分支（`this.state` 为空时）也要画同一套背景，否则刚进大厅/切换瞬间会闪旧背景。

---

## 6. 弹窗 / 泄露卡 / 终局 / 高光（`public/js/game/overlays.js`）

- `drawModalBackdrop(c, alpha)` 约 29 行：固定 `rgba(2,6,16,alpha)` 遮罩。若主题是浅色/明亮风，改这里（可读 `this.theme.palette` 时需传入/改成方法）。
- 决策/选择器/群创建/设置弹窗：`_renderDecisionModal`(226)、`_renderPickerModal`(290)、`_renderGroupCreateModal`(364)、`_renderSystemModal`(428)。多数颜色读 `P = this.theme.palette`，但蒙层/阴影/部分 `rgba(8,16,34,0.9x)` 面板底色为固定值，按新主题逐一替换或抽成主题字段。
- 泄露卡 `_renderLeakCard`(105)：米黄纸张 + 红色「绝密泄露」印章 + 暗色金按钮，是为“纸质截屏”刻意设计；若主题要统一霓虹/漫画风，可在这里重画纸张/印章；如需主题化，给 JSON 加 `leakPaper` 等字段并在此读取。
- 终局 `_renderFinalOverlay`(474)：全屏深色渐变、金色冠军环、深色榜单卡片、按钮；若主棋盘换亮色主题，可在此调亮/加主题背景图（如 `this.theme?.final?.bg`）。
- 高光 `_renderHighlightOverlay`(608)：各事件 `tone` 颜色来自 `toneColor`/theme；卡片主体为深色。换主题时确认高光文字可读。
- **只需记住**：这些都在主对局 Canvas 的最上层（见 §3 顺序），绘制在 `board` 静态层之上，不会影响 `board.js` 缓存；修改后刷新即可。

---

## 7. 如果新地图要改“格子/公司/板块”而不仅是美术

仅当改变玩法结构时才需要；纯换皮**勿动**以下文件：

- `shared/config.js`：`BOARD_CELLS` / `RING_COORDS` / `COMPANIES` / `IPO_POOL` / `CNPC` / `SECTORS`；`public/js/game/geometry.js` 的 `BOARD`、`PANEL`、`LEFT_PANEL`、`ACTION_BAR`、`cellRect`、`tokenPos`。改格子数/位置后，主题 JSON 的 `board.sector` 需覆盖新板块 key；`board.js` 需同步布局/图标。
- `server/game/engine.js`、`closing.js`、`server/room.js`：交易、控股、IPO、黑天鹅、保护费、终局等状态机依赖 `shared/config.js`。若只改视觉，不应修改它们；若新增板块/格子/规则，必须同步改服务端并重新验证对局逻辑。
- 服务端改动需要重启 `npm start`；静态主题/图片/CSS 不需要重启。
- 当前开局真人由 `server/room.js` 自动分配空席（内部 `charId` = 配色/内置 AI 模板），头像/姓名由真人自上传（`avatarUrl`/`name`）；若你新增主题页要求额外玩家资料字段，参考 `public/js/title.js` 上传流程与 `server/avatar.js`（ZIP 内）。

---

## 8. 改造验证清单（建议每次换主题都跑）

1. `npm start`；打开 `http://127.0.0.1:3000/?theme=<id>&skipintro=1`：
   - 标题页（若改了标题背景）：背景、标题、副标题、按钮对比度正常；开屏轮播/入场登记（上传头像与姓名）仍可正常完成。
   - 进入等待大厅（若改了大厅背景）：`loading` 瞬间不闪旧背景；角色/名字/准备区/道具/投掷可读；3 人以上联机头像正常显示。
   - 准备开局 → 主棋盘：背景图铺满 1920×1080；棋盘 800×800 位于 (480,112)；28 格无重叠；K 线/资产榜/右侧面板/底栏文字对比度正常；`T` 键/设置切换主题不残留旧背景。
   - 触发决策弹窗、选择器、泄露卡、终局、高光（可用修改后的 `overlays.js` 颜色检查）。
2. 控制台无 404（新图路径写错会在这里暴露）；无 `Uncaught` 错误。
3. 把窗口调整到 1600×900 与全屏 1920×1080 分别看一遍；4K 画布逻辑与 2D 缩放一致，无需单独改尺寸。
4. 若给 `board.assets` 新增键：确认 `loadThemeArt` 预加载成功（Network 200）；如需每帧动画，确保不是只画在静态缓存里。
5. 若新增主题字段但旧主题没有该字段：代码必须 `??` 回退到旧行为（否则切回 `deepsea/aurora` 会崩）。
6. 改完导出/提交前，如只改主题：通常只需更新 `public/themes/*.json`、`public/assets/map/*`、必要时 `board.js/title.js/lobby.js/overlays.js`，服务端与规则文件无需变动。
7. 主仓库的验证工具（测试/E2E）在精简版主仓库里已按要求移除；本副仓库也不含测试数据。若你需要回归，可从主仓库历史或自行写临时脚本验证（不要在仓库长期保留测试数据）。

---

## 9. 常见陷阱

- **把标题/大厅背景直接写进 `board-*.json` 以为会自动生效**：不会；目前只有主棋盘读主题 JSON。必须改 `title.js`/`lobby.js`，或按 §4/§5 的进阶方案接入 `currentTheme()`。
- **只改 JSON 不改 `boardSignature`**：加动态素材/轮次状态时静态棋盘可能不刷新缓存；显式 `this.boardSig=''` 或扩展签名。
- **改了 `geometry.js` 的 BOARD 但没更新主题素材坐标**：`backdrop` 是整屏 1920×1080，`board` 按 `BOARD.x/y/size` 绘于新位置；格子按 `RING_COORDS` + `cellRect` 绘制；二者必须一起改。
- **新素材仍引用 `/assets/map/deepsea-*.svg`**：确保新 JSON 的 `assets` 指向新文件；否则只是换配色没换图。
- **浅色主题套用固定深色弹窗**：`overlays.js` 的遮罩/终局/部分面板底色是硬编码；请一起调整，或保留深色弹窗作为对比设计。
- **`T` 键/URL 主题不生效**：`theme.js` 只加载 `manifest.themes` 里登记的 id；`file` 路径需为 `/themes/board-xxx.json`；JSON 的 `id` 必须等于 manifest 的 `id`（`theme.js` 以 manifest id 为键，`loadThemeArt` 用 theme.id 缓存）。
- **素材缓存**：`theme.js` 与 `board.js` 的图片/主题请求使用 `cache:'no-cache'`/Image 缓存；替换同名图片后如未生效，Ctrl+F5 清浏览器缓存。
- **章节依赖**：`board.js` 依赖 `geometry.js`、`draw.js`、`icons.js`、`public/js/assets.js`；`game.js` 依赖上述 + `panels.js`、`overlays.js`、`theme.js`、`net.js`；单文件背包若只拷 `board.js` 到非快照版本主仓库，注意确认 `loadThemeArt`/`boardSignature` 等接口版本一致（本包对齐主仓库 `f100fa1`，最稳妥直接用 ZIP）。

---

## 10. 快速改造索引（按目标找文件）

| 你想改什么 | 先改这里 |
| :--- | :--- |
| 主棋盘整体配色/格子/特殊格/板块色 | `public/themes/board-<id>.json`（`palette` / `board.sector` / `board.special` / `board.tile`） |
| 主棋盘背景图/棋盘底框/格子纹理/特殊格图标图片 | `public/themes/board-<id>.json` 的 `board.assets.*` + 素材文件 |
| 新增/切换地图主题 | `public/themes/board-<new>.json` + `public/themes/manifest.json` |
| 主棋盘上新增美术层/前景/动效/棋子造型 | `public/js/game/board.js`（+ 必要时 `game.js render()` 与 `boardSignature`） |
| 右侧面板/资产榜/中央屏/底栏颜色 | 先调 JSON `palette`；固定色再改 `game.js` 对应 render 方法（`panels.js` 在 ZIP 内） |
| 弹窗/选择器/泄露卡/终局/高光风格 | `public/js/game/overlays.js`（+ JSON palette / 新字段） |
| 标题页背景/动画/粒子/几何装饰 | `public/js/title.js` 的 `draw(ts)`；排版颜色在 `style.css`（ZIP） |
| 等待大厅背景/地板/墙壁/准备区配色 | `public/js/lobby.js` 的 `drawBackdrop()` / `drawReadyZone()` 等；HUD 在 `style.css`（ZIP） |
| 新任免/规则/新板块/新公司 | `shared/config.js` + `server/game/engine.js`/`closing.js`（+ `geometry.js`、`board.js`、`panels.js`）——纯换皮勿动 |
| 头像/姓名/上传接口 | `server/avatar.js`、`server/room.js`、`public/js/title.js`、`public/js/assets.js`（详见主仓库 README） |

---

*本指南随副仓库快照 `f100fa1`（v2 市场版）生成；`engine.js`/`game.js`/`overlays.js` 在 v2 有较大改动，**本指南中的行号为旧近似位置，请一律以函数名（如 `renderBubbleGauge`、`drawBoardStatic`、`loadThemeArt`、`renderHoverTooltip`）或 ZIP 内文件为准**；主题 JSON、素材覆盖键与接入 API 未变。*