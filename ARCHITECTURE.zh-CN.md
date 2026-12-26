# 苍岭天路 · 山道摩托骑行 — 架构设计文档

> 文档版本：1.0  
> 对应代码：`index.html`（约 10,900 行，HTML + 内联 CSS + 单一 IIFE 脚本，内分 01–09 与 99 启动模块）、`favicon.ico`（16 / 32 / 48 / 256 四尺寸 PNG-in-ICO）  
> 语言：简体中文 | [English](./ARCHITECTURE.md)

---

## 1. 概述

### 1.1 项目目标

用纯 HTML、CSS 与原生 JavaScript 实现一个可直接双击 `index.html` 离线运行的**伪 3D 山道摩托骑行游戏**，同时满足以下体验目标：

- **有纵深的伪 3D 山道**：不引入任何 3D 引擎或游戏库，在 Canvas 2D 上实现 OutRun 式伪 3D 投影：165 段可见距离的循环山路、弯道与坡度、路缘 / 边线 / 双黄线、悬崖岩壁、护栏、悬索桥（桥塔 / 主缆 / 吊索 / 灯串 / 欢迎横幅）与路侧装饰。
- **完整可玩的循环**：主菜单（天色 / 难度 / 声音 / 路线图 / 本地排行 / 退出）→ 倒计时 → 骑行（转向、加减速、氮气、避让对向与同向车辆、撞击能量球）→ 积分归零或滞留超时 → 结算（最高积分、分项统计、英雄榜、分享、重开、退出）。
- **白昼与星夜两套完整世界**：天空、太阳 / 月亮、星空、云、远山、路面、地形、精灵、灯光与 HUD 同步渐变过渡（`nightMix` 约 0.55 秒）。
- **全程序化音频**：92 BPM、16 小节原创合成配乐、随速度变化的双缸引擎声、风声与胎噪，以及 12 类实时合成音效；背景音乐贯穿菜单、倒计时、骑行、暂停（压低）与结算。
- **持续追加的玩法**：能量球（仅本侧车道、≥60 km/h 才能撞击、速度越高得分越高、低速消散、每分钟最多 2 颗）、本侧同向慢车与对向来车、滞留超时收车、危险路段冲出即收车、事故翻滚、转向灯 / 刹车灯 / 加速尾焰、路线规划地图、骑行小导航图、战绩分享海报、本地排行榜与退出游戏。
- **稳定不抖动**：逻辑固定 60 Hz 步进、渲染按显示器刷新率插值；弯道横向偏移连续积分；车辆接近、过弯与高速骑行时车辆与路面都保持平滑。
- **零依赖、离线、可验证**：单文件（外加站点图标 `favicon.ico`），经典脚本 + IIFE（不使用受 `file://` CORS 限制的 ES Module）、无第三方库、无 CDN、无外部资源请求；提供 `window.__cangling` 调试接口，开发期用 Node.js 内置 `WebSocket` 直连无头 Edge（DevTools 协议）做端到端验证。

### 1.2 关键约束与设计取舍

| 约束 | 架构决策 |
| --- | --- |
| 双击 HTML 即可运行，不经过构建工具 | 全部 HTML / CSS / JS 内联在单个 `index.html` 中；`<script>` 为经典脚本 + 单一 IIFE，模块之间以注释分区（`/* ---- 0x_*.js ---- */`），共享 IIFE 词法作用域，不存在打包与模块加载步骤 |
| 零第三方依赖、离线可用 | 不引入引擎、音频文件或图片素材。画面、精灵、粒子、星空、远山、云、车辆、摩托与骑手、音乐与音效全部由原生 Canvas 2D / Web Audio API 实时生成；唯一附加文件是站点图标 `favicon.ico` |
| 伪 3D 而非真 3D | 采用经典伪 3D 投影：`scale = CAM_DEPTH / zRel`，路段采样点投影为屏幕上的 `(x, y, w)`，路面用梯形色带绘制，精灵与车辆按 `sampleAtRel` 插值落位；摄像机跟随玩家横向位置（`playerX`）平移，产生真实车道感 |
| 必须支持弯道、坡道与闭环 | 13 个路段片段组成 1708 段闭环赛道（`TRACK_PIECES` → `buildTrack()`），每段 200 世界单位，高度首尾闭合；弯道用平滑 ramp 曲线（`smooth` 起止收束），坡度用 `smooth` 缓入缓出 |
| 赛道长度与场景加倍 | 在最初 854 段的基础上，每一段片段的 `n`（路段数）与 `dy`（纵坡高度）同时 ×2：总长 1708 段 / 341,600 单位 ≈ 3.95 km，海拔落差 1920 → 3840，每段坡度与弯道曲率保持不变（驾驶手感一致）；场景按路段程序化生成，因此自动同比加倍 |
| 每侧车道加宽一半 | 路面横向几何统一 ×1.5：沥青 ±1.395、路缘警示带 1.395–1.5825、白边线 1.272–1.3275、双黄线 ±0.03–0.078；岩壁 1.905 / 2.355、护栏 1.755、桥面 1.6725、主缆 1.875、桥塔 ±1.95、路牌 ±2.58、路灯 1.65 与所有植被 / 石峰 / 轮廓标同步外扩；车辆与摩托尺寸不变 |
| 车辆与画面不能抖动 / 闪烁 | ① 固定步长 + 渲染插值（`snapshotRenderPrev` / `renderWithInterpolation`）；② 弯道横向偏移从“每段重置的初值”改为连续积分（base 段只计入剩余长度）；③ 遮挡裁剪 `maxy` + `drawn[]` 稳定显隐 |
| 能量球规则复杂（频率、车道、速度门槛、得分） | 独立 `boxes` 对象池（2 个）+ `orbLog` 时间戳滚动窗口：任意 60 秒内最多出现 2 颗、最小间隔 25 秒、同一时间 1 颗在场、只在右侧车道 `[0.45, 0.87]` 生成并避让慢车与其他能量球；撞击门槛 `ORB_MIN_SPEED = 60`，得分纯函数 `orbRewardFor(speed)` |
| 符合实际的危险路段 | `FALL_ZONE = { cliff, bridge, steep }`：这些路段冲出道路（`\|playerX\| ≥ 1.65`）直接 `endRun('fall_cliff' / 'fall_bridge')`；森林路段仍保留 −20 与 10 秒返回时限（`offroad_timeout`） |
| 追尾 / 对撞要有事故感 | `startTumble(kind)`：在 `state.tumbleT / tumbleDur` 上描述一次“腾空翻转一整圈 → 落地回弹”的动画，`drawBike` 依据进度计算升空高度、绕车身中部的旋转角与横向漂移，落地时触发尘土 / 火星粒子与轻微震动 |
| 所有声音实时合成 | 单一 `Sound` 单例（IIFE）：`AudioContext` 在首次用户手势时创建并恢复；音乐、音效、引擎各自独立增益总线；无任何音频文件 |
| 可测试、可复现 | 逻辑状态集中在 `state`、`cars`、`sameCars`、`boxes` 等可读对象上，并通过 `window.__cangling` 暴露控制与观测接口；渲染采样可通过 `traceRoad` 开关记录 |

### 1.3 需求追踪矩阵

| 需求 | 主要实现位置 | 验证方式 |
| --- | --- | --- |
| 1. 网页版游戏、无额外依赖、打开 `index.html` 即可运行 | 单文件 `index.html`（内联 CSS + IIFE 脚本） | 无头 Edge 直接打开 `file://` 页面无异常、无外部请求 |
| 2. 白天 / 黑夜模式 | `PAL_RGB_DAY / NIGHT`、`framePalette(nightMix)`、`drawSky`、`drawModeImage`、`updateAttract/step` 中 `nightMix` 过渡、`refreshSettingsUI` | 切换 `setMode('day' | 'night')` 后截图与状态检查 |
| 2. 分数排行记录 | `SETTINGS_KEY / BOARD_KEY`、`loadBoard / saveRecord / trimBoard / renderBoard`、本地排行榜弹窗 | 注入记录、刷新持久化、分页、清空 |
| 3. 直行、拐弯、加速、减速 | `TRACK_PIECES`（curve / dy 片段）、`updatePlaying` 中的转向 / 加速 / 减速 / 离心力 / 回巡航 | 实际操作与 `state.speed / playerX / position` 采样 |
| 4. 路缘 −10、离开道路 −20、对向车相撞 −30 | `PENALTY`、`applyPenalty`、`updatePlaying` 碰撞判定 | 逐项触发并核对分数与计数 |
| 4′. 危险路段离开道路直接结束 | `FALL_ZONE`、`updatePlaying` 路外判定、`renderGameOver` 结束原因文案 | 悬崖栈道 / 云脊大桥 / 鹰嘴陡坡 / 回音崖壁四段触发 |
| 5. 简单 / 中等 / 困难 | `DIFFICULTY`、`initTraffic`、`setDifficulty`、`refreshMapPlan` | 三档车流数量 3/5/7 与 2/3/5、速度参数 |
| 6. 行驶模拟音效 | `Sound.updateEngine`、`Sound.updateEngineAudioFrame`、各 `sfx*` | `soundDebug()` 检查引擎频率 / 增益随速度变化 |
| 7. 全过程背景音 | `Sound.scheduleStep`、`Sound.setBgmState`（menu / play / pause / over） | 调度推进、各界面状态切换 |
| 8. 左右键转弯、上下键加减速、空格加速、Enter 启动 | `onKeyDown / onKeyUp`、`keys`、`startGame / resumeGame` | 键盘事件驱动测试 |
| 9. 陡峭山间小路、桥梁、悬崖、对向来车 | `TRACK_PIECES`、`drawCliffWall / drawGuardrail`、`drawBridgeTower / drawBridgeSection`、`CAR_TYPES` | 截图与分区传送采样 |
| 10. 能量球 +100（起） | `boxes`、`makeOrb / spawnOrbAhead / orbSpawnAllowed / orbRewardFor / collectBox`、`drawBoxItem` | 速率限制、车道、得分公式、低速消散 |
| 11. 初始 100 分，扣完结束 | `state.score = 100`、`applyPenalty` 归零 → `endRun(kind)` | 分数归零进入结算 |
| 12. 真实摩托 + 戴头盔的驾驶员 | `makeBikeCanvas(night)`、`drawBike`（阴影、压弯、颠簸、尾灯、灯光、尾焰、翻滚） | 截图核对 |
| 追加：能量球特效与两次缩小 | `drawBoxItem`（等离子球体、轨道、电弧、光柱、能量阵、四芒星、动态标签），`pxD = 0.12 × s.w` | 截图 |
| 追加：摩托与对向来车缩小一半 | `CAR_TYPES.roadW / halfW`（0.215–0.25 / 0.105–0.125）、`bikeMetrics`（高约屏幕 18.5%） | 截图与碰撞测试 |
| 追加：本侧同向慢车按难度 2/3/5 辆，剐蹭 −20 | `SAME_TYPES`、`sameCars`、`initTraffic`、`moveTraffic`、`applyPenalty('same')` | 三档数量与碰撞测试 |
| 追加：路线规划地图 | `06 · routemap` 全部 | 打开 / 关闭、路段高亮、难度规划 |
| 追加：骑行小导航图 | `08` 中 `initNavMap / drawNavMap / navViewLapZ`、`.hud-navmap` | 路段序号 / 本圈里程随位置更新、移动端无重叠 |
| 追加：分享战绩 | `07 · share`（`drawSharePoster / buildShareText / shareToFriends / copyTextToClipboard / saveSharePoster`） | 海报 Blob、系统分享 mock、复制降级 |
| 追加：本地排行榜展示 | `renderBoardPanel / renderBoardModal / openBoardModal / clearBoardForCurrent` | 汇总、分页、两步清空、本局高亮 |
| 追加：退出游戏（Q）并显示排行 | `09 · exit`（`openExitScreen / renderExitScreen / tryClosePage / handleExitKey`） | 菜单 / 暂停 / 结算三种来源 |
| 追加：能量球 ≥60 km/h + 得分随速度 | `ORB_MIN_SPEED / ORB_BASE_SCORE / orbRewardFor`、`collectBox / vanishOrb`、`drawBoxItem` 动态标签 | 低速消散、不同速度下得分公式 |
| 追加：对向车道 5 秒 / 出界 10 秒收车 | `ONCOMING_LIMIT_SEC / ONCOMING_X / OFFROAD_LIMIT_SEC`、`state.oncomingTime / offroadTime`、`updateHudDom` 倒计时警告 | 计时触发、返回复位、HUD 警告 |
| 追加：刹车灯 / 转向灯 / 加速尾焰 | `drawBike`（`brakeLit`、`state.turnSide / turnStart / turnTimer`、`state.throttle`）、`step` / `updatePlaying` 连续粒子 | 状态与截图 |
| 追加：事故翻滚 | `startTumble`、`applyPenalty`、`step` 翻滚计时、`drawBike` 翻滚变换、`burstSparks('land')` | 时间序列截图与 `tumbleT / tumbleDur` |
| 追加：道路与场景加倍 | `TRACK_PIECES`（n / dy ×2）、动态里程（`ROUTE_KM`、路线图、导航图、海报） | `TOTAL_SEGS = 1708`、`TRACK_LEN = 341600`、地图统计 3.95 km / 66 秒 |
| 追加：抖动 / 闪烁修复 | `snapshotRenderPrev / renderWithInterpolation`、`renderWorld` 连续积分 | 120 Hz 仿真平滑、7231 个边界采样 0 次回跳 |
| 追加：云脊大桥欢迎横幅（每圈一次） | `drawBridgeTower(s, P, alpha, showBanner)` 中横梁间牌匾；`drawBridgeSection` 仅 `bp === b.t1` 传入 `true` | 第一座塔显示、第二座塔不显示 |
| 追加：GitHub 图标、favicon | 主菜单 `.menu-tools` / HUD `.hud-actions` 中 `.github-link`；`<link rel="icon" href="./favicon.ico">` | 链接与图标解码检查 |

---

## 2. 总体架构

### 2.1 单文件分层视图

```text
index.html
├── <head>  meta（viewport / theme-color / description）、title、favicon 链接、<style>（约 2200 行 CSS）
├── <body>
│   ├── #app[data-screen]
│   │   ├── canvas#scene  + #vignette + #flash          ← 游戏主画布与全屏叠加层
│   │   ├── #hud（积分卡、事件流、路段胶囊、滞留警告、操作按钮 + GitHub、小导航图、读数、码表）
│   │   ├── #menu（顶部路牌 / 路线图 / 天色 / 声音 / GitHub；标题区；入山通行券：天色、难度、声音、英雄榜、规则、出发）
│   │   ├── #pause / #gameover / #countdown / #zone-banner
│   │   ├── #touch（移动端虚拟按键）
│   │   ├── #route-map（路线规划地图弹层）
│   │   ├── #share-modal（分享战绩弹层）
│   │   ├── #board-modal（本地排行榜弹层）
│   │   └── #exit-screen（已退出游戏 + 本地排行）
│   └── <script>（单一 IIFE，'use strict'）
│       ├── 01_core      工具 / 常量 / 难度 / 赛道生成 / 路牌 / 配色 / 雾表 / 路侧装饰
│       ├── 02_sprites   程序化精灵与摩托车画布
│       ├── 03_audio     Sound：配乐 / 引擎 / 环境 / 音效
│       ├── 04_render    天空、伪 3D 道路、岩壁、护栏、悬索桥、车辆、能量球、摩托、粒子、飘字、render()
│       ├── 05_game      状态 / 存档 / 车流 / 能量球 / 计分 / 界面 / 输入 / 主循环 / 渲染插值 / __cangling
│       ├── 06_routemap  路线规划地图
│       ├── 07_share     分享战绩与海报
│       ├── 08_navboard  小导航图 + 本地排行榜
│       ├── 09_exit      退出游戏
│       └── 99_boot      initRouteMap → initNavMap → initBoardModal → initShareFeature → initExitFeature → initGame
```

所有模块共享同一个 IIFE 作用域：常量与工具在 01 中定义，后续模块直接引用；`window.__cangling` 在 05 中创建，06–09 在初始化时把各自的调试子接口挂到它上面；`99_boot` 在所有顶层声明完成后统一初始化。

### 2.2 每帧运行时序

```text
requestAnimationFrame(frame(now))
  │ rawDt = clamp((now - lastFrameTs) / 1000, 0, 0.1)
  │ simAcc += rawDt
  │ while (simAcc >= FIXED && steps < 6):          ← FIXED = 1/60 s
  │     snapshotRenderPrev()                        ← 保存渲染插值“起点”
  │     step(FIXED)                                 ← 固定步长逻辑
  │         ├ timeAbs += dt；orbClock += dt（menu / countdown / playing）
  │         ├ nightMix 向目标过渡；shake / energyFlash / dangerFlash / crashWobble / tumble 推进
  │         ├ zoneBannerTimer 倒计时
  │         └ switch(screen)：updateAttract / updateCountdown / updatePlaying / gameover 粒子
  │     simAcc -= FIXED
  │ if (steps >= 6) simAcc = 0
  │ viewAlpha = clamp(simAcc / FIXED, 0, 1)         ← 渲染插值比例
  │ if (screen ∈ {playing, countdown, paused}) updateHudDom()
  │     └ DOM 文本与弧线同步、滞留警告显隐与倒计时、drawNavMap()
  │ updateEngineAudioFrame()                        ← Sound.updateEngine(...)
  │ renderWithInterpolation(viewAlpha)              ← 插值 → render() → 恢复
  └ 下一帧
```

`step(dt)` 内各状态的更新顺序（`updatePlaying`）：

1. `runTime += dt`；读取方向键与空格；氮气状态机（耗尽锁定、回充、加速）。
2. 转向与离心力：`steerInput`、`steerVis` 平滑、转向灯计时（`turnSide / turnTimer / turnStart`）、`playerX` 更新并夹在 `±2.325`。
3. 速度：根据 `off / down / boost / up / 无输入` 计算目标速度并夹在 `[minSpeed, boostMax + 0.5]`；越野限速与减速。
4. 前进：`position = mod(position + speed × 24 × dt, TRACK_LEN)`；`distance += speed / 3600 × dt`；天空平移 `pan`。
5. 冷却计时（`edgeCd / offroadCd / carCd / sameCd`）。
6. `moveTraffic(dt)`、`recyclePassedBoxes()`、`updateOrbSpawns()`。
7. 对向车道扣分（越线一次）与滞留计时（`oncomingTime`，满 5 秒 `endRun('wrongway')`）。
8. 道路外部判定：危险路段（`FALL_ZONE`）直接 `endRun('fall_bridge' | 'fall_cliff')`；森林路段 `offroadTime` 满 10 秒 `endRun('offroad_timeout')`。
9. 路缘 −10（向外压上才触发，冷却 0.95s）与离开道路 −20（森林路段，冷却 1.35s）。
10. 对向来车碰撞 −30（纵向 `< 250` 且横向 `< halfW + 0.1`，冷却 1.4s）与本侧慢车碰撞 −20（冷却 1.8s，碰撞后顶开慢车并降速）。
11. 能量球碰撞：横向 `< 0.25` 且纵向 `< 210`；`speed ≥ 60` → `collectBox(box)`，否则 `vanishOrb(box)`。
12. 路段切换（横幅 + 音效）、坡度、档位 D1–D6、压弯姿态 `lean`。
13. 连续粒子：氮气 / 加速尾焰碎屑 / 越野扬尘。

### 2.3 模块职责与依赖

| 模块 | 主要导出（函数 / 对象） | 依赖 | 被谁调用 |
| --- | --- | --- | --- |
| `01_core` | `clamp / lerp / smooth / mod / rand / hash / rrect / shadeHex / fmtTime`、`SEG_LEN…`、`DIFFICULTY`、`TRACK_PIECES`、`SIGN_DEFS`、`segments / pieceRuns / pieceStart / TOTAL_SEGS / TRACK_LEN`、`ZONE_INFO`、`decorateTrack()`、`PAL_RGB_* / framePalette / withA / FOG_TABLE` | 无 | 全部模块 |
| `02_sprites` | `buildSprites(mode)`、`makeBikeCanvas(night)`、`BIKE_W / BIKE_H / BIKE_GROUND`、`CAR_TYPES / SAME_TYPES / SIGN_DEFS` 绘制 | 01 | `initGame()` 调用一次；渲染期 `drawModeImage` 读取 |
| `03_audio` | `Sound`（`unlock / init / setEnabled / setBgmState / updateEngine / sfx* / getDebug / sfx`） | 无 | 05、07、08、09 |
| `04_render` | `resizeCanvas`、`drawSky`、`projectBoundary`、`drawRoadSegment`、`drawCliffWall`、`drawGuardrail`、`drawBridgeTower`、`drawBridgeSection`、`drawRoadItems`、`drawBoxItem`、`drawBike`、`drawParticles`、`drawFloatTexts`、`render` | 01、02、05 的 `state / cars / sameCars / boxes / particles / floatTexts` | `renderWithInterpolation` |
| `05_game` | `state`、`settings`、`board`、`keys`、`els`、`car / sameCars / boxes`、`orbSpawnAllowed / orbRewardFor`、`applyPenalty / collectBox / vanishOrb / startTumble / endRun`、界面切换、`updatePlaying`、`step`、`frame`、`renderWithInterpolation`、`onKeyDown`、`window.__cangling` | 01–04 | 06–09 的交互入口（`retriggerSheet`、`clearKeys`、`backToMenu` 等） |
| `06_routemap` | `PLAN_ZONES / ROUTE_SAMPLES / ROUTE_RANGES / ROUTE_KM`、`zoneOfSegment / sampleIndexForSegment`、`openRouteMap / closeRouteMap / handleRouteMapKey`、`initRouteMap` | 01、05 | 键盘、按钮；08 小导航图复用其数据 |
| `07_share` | `shareState`、`openShareModal / closeShareModal / handleShareKey`、`drawSharePoster`、`shareData / buildShareText / getShareUrl`、`initShareFeature` | 01、05、06（`ROUTE_KM`） | 结算界面「分享成绩」 |
| `08_navboard` | `NAVID / initNavMap / drawNavMap / navViewLapZ`、`boardModal / renderBoardPanel / openBoardModal / handleBoardKey / clearBoardForCurrent / initBoardModal` | 01、05、06 | `updateHudDom` 每帧调用 `drawNavMap`；菜单 / 结算按钮 |
| `09_exit` | `exitState / openExitScreen / closeExitScreen / handleExitKey / tryClosePage / initExitFeature` | 01、05、08（`renderBoardPanel`） | 菜单 / 暂停 / 结算按钮与 `Q` 键 |
| `99_boot` | 依序初始化并启动 `requestAnimationFrame(frame)` | 全部 | 页面加载 |

### 2.4 坐标、单位与时间约定

| 概念 | 约定 |
| --- | --- |
| 纵向 `z / position` | 世界单位；赛道 `TRACK_LEN = TOTAL_SEGS × SEG_LEN = 1708 × 200 = 341,600`；所有位置用 `mod(·, TRACK_LEN)` 取模回环 |
| 横向 `lat / lane / playerX` | 以“半幅路宽（`ROAD_W = 1400` 世界单位）”为 1 个单位：道路中心为 `0`，右（本侧）车道为正、左（对向）车道为负；加宽后沥青 ±1.395、警示带外沿 ±1.5825、可行驶范围夹在 `±2.325` |
| 屏幕投影 | `scale = CAM_DEPTH / zRel`，`CAM_DEPTH = 1 / tan(FOV/2)`（FOV 100° ≈ 0.8391）；`x = W/2 + (centerOff − playerX·ROAD_W)·scale·W/2`，`y = H/2 − (worldY − camY)·scale·H/2`，`w = scale·ROAD_W·W/2` |
| 摄像机 | 位于摩托车后上方：`CAM_HEIGHT = 1500`，`PLAYER_Z = CAM_HEIGHT × CAM_DEPTH ≈ 1258.65`；`camY = playerY + CAM_HEIGHT` |
| 速度 | HUD 显示 km/h；`1 km/h = SPEED_UNITS = 24` 世界单位 / 秒；里程 `distance(km) += speed × dt / 3600` |
| 路线里程 | `ROUTE_KM = TRACK_LEN / 86400 ≈ 3.95 km`（因为 24 单位/秒 = 1 km/h = 1/3600 km/s） |
| 时间 | 逻辑固定步长 `FIXED = 1/60 s`；`timeAbs` 单调累计；`orbClock` 在 menu / countdown / playing 累计（能量球频率按游戏时间计）；暂停时不累计 |
| 朝向 | 右车道（本侧）向右为正 `x`；对向来车 `lane = −0.705`，同向慢车 `lane ∈ [0.555, 0.66]`，能量球 `lane ∈ [0.45, 0.87]` |

### 2.5 启动顺序（`99_boot`）

```js
initRouteMap();     // 06：依据已生成的 segments 构建 PLAN_ZONES / ROUTE_SAMPLES / 事件绑定
initNavMap();       // 08：依据 ROUTE_SAMPLES 计算小导航图归一化几何与画布比例
initBoardModal();   // 08：绑定本地排行榜弹窗
initShareFeature(); // 07：绑定分享面板
initExitFeature();  // 09：绑定退出界面
initGame();         // 05：构建精灵 / 摩托画布 → resizeCanvas → 仪表刻度 → 声音 → 绑定事件 → enterMenu → rAF
```

`initGame()` 中 `enterMenu()` 会调用 `setScreen('menu')`、`refreshSettingsUI()`（渲染菜单英雄榜前 5）、`updateHudDom()`（此时 HUD 隐藏，`drawNavMap()` 因画布宽高为 0 自动跳过）。

---

## 3. 基础工具、赛道数据与配色（`01 · core`）

### 3.1 工具函数

- `$ / $$`：`querySelector / querySelectorAll` 简写；`clamp / lerp / smooth(t)=t²(3−2t) / mod / rand`。
- `hash(n) = frac(sin(n·127.1 + 311.7) × 43758.5453)`：确定性伪随机，用于路侧装饰分布与大量视觉变化。
- `makeCanvas(w, h)`、`hexToRgb / shadeHex(hex, amt)`（amt>0 提亮、<0 压暗）、`makePaletteCss`、`withA(P, key, alpha)`（由 `P._raw` 取 RGB 拼 `rgba`）、`fmtTime(sec)`。

### 3.2 核心常量

| 常量 | 值 | 说明 |
| --- | --- | --- |
| `SEG_LEN` | 200 | 每段长度（世界单位） |
| `ROAD_W` | 1400 | 半幅路宽对应的世界单位 |
| `CAM_HEIGHT` / `FOV` / `CAM_DEPTH` | 1500 / 100° / 0.8391 | 摄像机高度、视场角与投影深度 |
| `PLAYER_Z` | 1258.65 | 玩家相对摄像机的前向距离 |
| `DRAW_DIST` | 165 | 可见路段数（33,000 世界单位） |
| `RUMBLE_LEN` | 3 | 路缘警示带 / 地形明暗交替周期（段） |
| `FOG_DENSITY` | 3.35 | 雾因子 `FOG_TABLE[i] = 1 − exp(−(i/DRAW_DIST)² × 3.35)` |
| `FIXED` / `SPEED_UNITS` | 1/60 / 24 | 固定步长；1 km/h = 24 单位/秒 |

### 3.3 难度配置 `DIFFICULTY`

| 字段 | easy | medium（默认） | hard | 含义 |
| --- | --- | --- | --- | --- |
| `traffic` | 3 | 5 | 7 | 对向来车数量 |
| `sameTraffic` | 2 | 3 | 5 | 本侧同向慢车数量 |
| `trafficSpd` | [34, 46] | [42, 56] | [52, 68] | 对向来车速度范围（km/h） |
| `maxSpeed` / `boostMax` | 160 / 186 | 215 / 244 | 265 / 298 | 极速 / 氮气极速（km/h） |
| `accel` / `boostAccel` | 32 / 54 | 38 / 62 | 44 / 70 | 加速 / 氮气加速度（km/h/s） |
| `brake` / `drag` | 68 / 15 | 76 / 17 | 86 / 19 | 减速 / 回落速度 |
| `cruise` / `minSpeed` | 44 / 18 | 46 / 18 | 48 / 18 | 巡航速度 / 最低速度 |
| `steer` | 1.44 | 1.16 | 1.02 | 横向转向速率（车道宽 / 秒） |
| `centrifugal` | 0.16 | 0.25 | 0.33 | 弯道离心力系数 |
| `boostDrain` / `boostRegen` | 24 / 11 | 25 / 10 | 27 / 9 | 氮气消耗 / 回充（每秒） |

### 3.4 赛道生成 `buildTrack()`

`TRACK_PIECES` 定义 13 个连续片段（路段被加倍后的最终值）：

| # | zone | zoneKey | n | curve | dy | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | forest | forest1 | 168 | 0 | +560 | 松林驿道（直道，路牌 `sign_forest1`） |
| 1 | cliff | cliff1 | 152 | +2.0 | +360 | 悬崖栈道：右弯 |
| 2 | cliff | cliff1 | 96 | 0 | −520 | 过渡直道 |
| 3 | cliff | cliff1 | 144 | −2.2 | −1120 | 左弯下坡 |
| 4 | bridge | bridge | 132 | 0 | +440 | 云脊大桥前段（桥塔 / 主缆 / 灯串） |
| 5 | bridge | bridge | 132 | −1.1 | −440 | 云脊大桥后段（略左弯） |
| 6 | steep | steep | 128 | 0 | +3000 | 鹰嘴陡坡：长陡坡 |
| 7 | steep | steep | 108 | +2.3 | +840 | 右弯 |
| 8 | steep | steep | 108 | −2.3 | −720 | 左弯（发卡组合） |
| 9 | steep | steep | 68 | 0 | −1400 | 坡顶后下坡 |
| 10 | cliff | cliff2 | 128 | −2.1 | −600 | 回音崖壁：左弯急弯 |
| 11 | forest | forest2 | 152 | +1.7 | −300 | 下坡林道：右弯 |
| 12 | forest | forest2 | 192 | 0 | −100 | 直道回到起点 |

合计 1708 段，`dy` 累计回到 0（首尾高度闭合：途中最高 +3120、最低 −720）。

生成算法（逐片段）：

```text
ramp = min(max(2, floor(n × 0.28)), 18)                    // 弯道起止收束窗口
对 k = 0..n-1：
    y1 = y + dy × smooth(k / n)                            // 段起点高度
    y2 = y + dy × smooth((k+1) / n)                        // 段终点高度
    curve = piece.curve × smooth(k / ramp) × smooth((n-1-k) / ramp)
    segments.push({ index, piece, zone, zoneKey, curve, y1, y2, bridge: null, bridgePos: 0, sprites: [] })
    y += dy；idx++
pieceRuns.push({ piece, start, end, zone, key, curve })
```

生成后：

- `TOTAL_SEGS = segments.length = 1708`，`TRACK_LEN = TOTAL_SEGS × 200 = 341,600`；
- **桥梁标记**：相邻的 `zone === 'bridge'` 片段（#4、#5）合并为一个桥梁范围 `{ start, end, len: 264, t1: round(264×0.205) = 54, t2: len − t1 = 210 }`，并写入每段的 `bridge` 与 `bridgePos`；两座桥塔分别在 `bridgePos === t1` 与 `t2` 处绘制；
- **悬崖墙收束参数**：同一连续地貌区间内记录 `zoneLen` / `zonePos`，`wallRamp()` 在区间首尾 12 段内由 0.24 渐入 / 渐出到 1.0，避免墙体在路段边界突然出现；
- `ZONE_INFO` 为带名称的 6 个路段键（`forest1 / cliff1 / bridge / steep / cliff2 / forest2`）提供中文名与描述；
- 路侧装饰由 `decorateTrack()` 逐段生成。

### 3.5 路侧装饰 `decorateTrack()`

`add(segIndex, key, lat, h, extra)` 向对应段的 `sprites` 追加精灵定义；`lat` 为横向位置（车道单位，加宽后已 ×1.5），`h` 为世界高度。分布规则：

| 元素 | 条件与位置（加宽后） |
| --- | --- |
| 路牌（`SIGN_DEFS` 8 种） | 各片段前 24–30 段：`sign_forest1`（+2.58）、`sign_cliff1`（+2.58）、`sign_curveL`（−2.58）等 12 块，在每圈起点与终点前也有提示牌 |
| 森林段松树（`pine0–2`） | 每段每侧 48% 概率：`lat = side × (2.325 + hash × 4.35)`，高 1380–2460，随机镜像 |
| 森林段灌木 | 每段每侧 15% 概率：`side × (1.83 + hash × 0.63)` |
| 森林 / 陡坡段轮廓标（`marker`） | 每 10 段两侧各一根：`±1.755`，高 250 |
| 陡坡段松树 / 岩石 / 灌木 | 15% / 22% / 14% 概率：松树 `side × (2.43 + hash × 3.6)`，岩石 `side × (2.04 + hash × 2.55)`，灌木 `side × (1.875 + hash × 0.6)` |
| 悬崖段深谷石峰（`crag`） | 每 5 段 / 每 7 段：`−(3.225 + hash × 2.25)` 与 `−(2.73 + hash × 0.9)`，位于左侧深谷 |
| 悬崖段岩石 / 灌木 | `−(2.445 + hash × 1.65)` / `−(2.01 + hash × 0.45)` |
| 桥灯（`lamp`） | 桥上 `bp % 9 === 4`：左右交替 `side × 1.65`，高 1220 |

### 3.6 配色与昼夜过渡

- `PAL_RGB_DAY / PAL_RGB_NIGHT` 为全部颜色的 RGB 表（天空、太阳 / 月亮、云、三层远山、雾、四种地形底色、沥青 A/B、边线、双黄线、警示带红 / 米白、岩壁四色、护栏、桥体钢色 / 暗色 / 缆索 / 灯笼、车灯、草地、尘土、火花、氮气蓝、烟雾、青色特效、路缘等约 40 项）。
- `framePalette(nightMix)` 每帧返回：`nightMix ≤ 0.002` 直接用日间 CSS 色表；`≥ 0.998` 用夜间色表；中间按 `nightMix` 线性混合 RGB 并重新生成 `rgb(...)` 字符串（`P._raw` 保留混合后的 RGB 供 `withA` 生成半透明色）。
- `nightMix` 在 `step()` 中每步向目标（白昼 0 / 星夜 1）靠近 `dt / 0.55`，实现约 0.55 秒的全场景平滑过渡；同时 `drawModeImage` 用 `nightMix` 交叉淡化日 / 夜两套精灵，夜间再叠加车灯、路灯、灯笼光晕与 `drawHeadlightPool` 车灯光池。

---

## 4. 程序化精灵（`02 · sprites`）

### 4.1 `buildSprites(mode)` 清单

`buildSprites('day')` 与 `buildSprites('night')` 在 `initGame()` 中一次性生成两套离屏 Canvas（`SPRITE_DAY / SPRITE_NIGHT`），夜间版本整体压暗并提亮灯源。

| key | 生成函数 | 说明 |
| --- | --- | --- |
| `pine0 / pine1 / pine2` | `makePineSprite(variant, night)` | 三层三角松树（不同高度 / 色调 / 积雪或夜色） |
| `bush` | `makeBushSprite(night)` | 灌木丛 |
| `rock` | `makeRockSprite(night)` | 多边形岩石（明暗面） |
| `crag` | `makeCragSprite(night)` | 深谷石峰（分层岩体 + 高光） |
| `marker` | `makeMarkerSprite(night)` | 道路轮廓标（立柱 + 反光片） |
| `lamp` | `makeLampSprite(night)` | 桥灯（灯杆 + 灯头 + 夜间光晕） |
| `sign_*`（8 种） | `makeSignSprite(def, night)` | 路牌：绿色 / 琥珀色底板、白色边框与立柱、`SIGN_DEFS` 标题与副标题 |
| `orb` | `makeOrbSprite(night)` | 能量球核心（与 `drawBoxItem` 的等离子里层配合） |
| `car_sedan_cream / car_sedan_amber / car_van / car_truck` | `makeSedanSprite / makeVanSprite / makeTruckSprite`（`makeCarSprite` 统一绘制） | 对向来车车头视角：车顶 / 挡风玻璃 / 车灯 / 格栅 / 车牌；车灯位置写入 `CAR_TYPES.heads` 供夜间光晕使用 |
| `same_sedan / same_van / same_truck` | `makeRearSedanSprite / makeRearVanSprite / makeRearTruckSprite`（`makeSameCarSprite`） | 同向慢车车尾视角：后窗、尾灯、保险杠、车牌；尾灯位置写入 `SAME_TYPES.tails` |

绘制技法：全部为 Canvas 2D 路径 + 线性 / 径向渐变 + 圆角矩形 `rrect`；`makeCanvas` 返回离屏画布；`headGlow` / `shadeHex` 辅助灯晕与明暗。

### 4.2 摩托车与骑手 `makeBikeCanvas(night)`

420×620 像素的正后方视角（接地点 `BIKE_GROUND = 612`），分日 / 夜两套（夜版压暗车身并提高尾灯 / 反光细节对比）：

1. 后轮、挡泥板、双排气筒（银灰金属渐变、排气管口）；
2. 车架与尾部整流罩、红色车身、座垫、后扶手；
3. 两侧边包（帆布、搭扣、缝线）；
4. 车牌「云A·318」（深底白牌 + 边框）与横条尾灯（红橙渐变 + 高光条）；
5. 骑手：双腿与骑行靴在车身两侧、红色 / 深蓝夹克躯干与双臂、手套握住车把、双后视镜与镜杆、白色头盔（红色中线条纹、护目镜反光与通风口）；
6. 在渲染期由 `drawBike` 叠加动态效果：落影、尾灯光晕、尾灯核心高光、刹车灯、转向灯、加速尾焰、氮气尾焰与翻滚变换。

尺寸：`bikeMetrics()` 取 `h = clamp(min(H × 0.185, W × 0.30), 96, 230)`，`k = h / 612`，接地点 `baseY = H × 0.962`，水平居中 `baseX = W / 2`（摄像机始终跟随摩托车）。

---

## 5. 音频系统（`03 · audio`）

### 5.1 音频图

```text
                                 ┌── master (0.9) ── DynamicsCompressor(-16 dB, knee 18, 3:1, 4 ms / 0.22 s) ── destination
                                 │
  musicDry (0.92) ───────────────┼── musicGain (setBgmState × enabled.music) ── master
      ▲                          │        ▲
      │                          │        │ wet (0.42)
  schedulePad / Pluck / Bass /   │   echo: echoIn → delay (STEP_DUR × 1.5) → lowpass 2000 ↔ feedback 0.28 → wet
  schedKick / schedRim / 噪声     │
                                 │
  sfxGain (enabled.sfx ? 1 : 0) ─┴── sfxTone / sfxNoise（所有提示音）
      ▲
      └── 引擎层：osc1(f) + osc2(f/2) + osc3(f×2.02) → lowpass → toneGain
                  wind（带通噪声）→ windGain；road（低通噪声）→ roadGain；whineOsc → whineFilter → whineGain
```

- `init()` 首次调用时创建 `AudioContext`、`master`、压缩器、`musicGain`、`musicDry`、回声总线（`delay 1.5 × STEP_DUR`、`feedback 0.28`、`lowpass 2000 Hz`、`wet 0.42`）、`sfxGain`、2 秒白噪声缓冲 `noiseBuf` 与引擎节点。
- `unlock()` 在用户手势（`keydown` / `pointerdown`）时调用：`ctx.resume()`，同步 `setEnabled`、`setBgmState` 并启动调度器。
- `setEnabled(music, sfxOn)` 只改变总线目标增益（`bgmLevel` 或 0 / `sfxGain` 1 或 0），不中断调度。
- `setBgmState(name)` 设定 `LEVELS = { menu: 0.62, play: 0.58, pause: 0.32, over: 0.56 }`，以 0.25 秒时间常数平滑过渡。

### 5.2 配乐调度

- **参数**：`BPM = 92`，`STEPS = 8`（每小节 8 个八分音符），`BARS = 16`，`STEP_DUR = (60 / BPM) / 2 ≈ 0.326 s`。
- **调度器**：`setInterval(scheduler, 42 ms)`；每次把 `nextStepTime < currentTime + 0.2` 的步全部排程（单次最多 8 步），避免计时抖动导致节拍不稳。
- **曲式**：16 小节 A + B：`BGM_PROG = [D, D, Bm, Bm, G, G, A, A, D, F#m, G, A, Bm, G, A, A]`；`CHORDS` 给出各和弦的根音 MIDI 与 Pad 音列；`BGM_MELODY` 为每小节 8 个位置的拨弦旋律（D 大调五声音阶 D E F# A B，0 为休止）。
- **每步 `scheduleStep`**：
  - `s === 0`：`schedulePad(pad, 整小节)`；切分贝斯 `scheduleBass`（s = 0 / 2 / 4 / 6，奇数小节 s = 7 加高八度）；
  - 旋律位置有音符时 `schedulePluck(midi, t, 长短交替, 0.1, 回声)`；B 段（bar ≥ 8）在旋律空隙（s = 1 / 5 / 7）补一拍分解和弦拨弦；
  - 底鼓 `schedKick`（s = 0 / 4）、军鼓式 `schedRim`（s = 2 / 6）、每步轻踩镲噪声（`highpass 6200 Hz`，奇数步略响）。
- **音色**：
  - `schedulePad`：每个和弦音 = 三角波（detune −5）0.032 + 锯齿波（detune +6）0.013，经 `lowpass 940 Hz`，0.55 秒缓起、小节结束前衰减；
  - `schedulePluck`：三角波主音 + 锯齿波（detune +5）经 `2300 → 720 Hz` 包络低通（0.32 混合），8 ms 起音后指数衰减，并送入回声总线；
  - `scheduleBass`：三角波 + 0.75 倍正弦经 `lowpass 540 Hz`；
  - `schedKick`：正弦 120→44 Hz 下扫 + 0.22 秒指数衰减；`schedRim`：带通噪声（1750 Hz，85 ms）+ 三角波 185 Hz 短音（模拟边击 / 军鼓）；踩镲：每步 40 ms 高通噪声（6200 Hz）。

### 5.3 引擎与环境声 `updateEngine(inp)`

```text
sp = clamp(speedPct, 0, 1.32)；thr = countdown ? 0.14 : throttle；boost = 0/1；off = 0/1
f      = 33 + sp×96 + thr×16 + boost×28 + off×(±4.5 抖动)
osc1 = f；osc2 = f × 0.5；osc3 = f × 2.02
lowpass = 260 + sp×1150 + thr×430 + boost×560；Q = off ? 2.7 : 1.6
toneGain = countdown ? 0.052 : (0.07 + sp×0.075 + thr×0.036 + boost×0.038) × (braking ? 0.76 : 1)
windGain = countdown ? 0 : 0.01 + 0.075·sp² + 0.04·boost；windFilter = 470 + sp×800
roadGain = countdown ? 0 : 0.018·sp + off×0.085
whineFreq = 380 + sp×620 + boost×180；whineGain = boost
```

所有参数以 `setTargetAtTime`（时间常数 0.045–0.1 s）平滑变化；`active === false`（菜单 / 暂停 / 结算）时总增益归零。`updateEngineAudioFrame()` 每帧把 `state` 映射为 `{ active, countdown, speedPct, throttle, boosting, braking, offroad, time }` 调用 `updateEngine`。

### 5.4 音效配方表（`Sound.sfx`）

| 方法 | 触发 | 合成层次 |
| --- | --- | --- |
| `click` | 所有按钮 | 三角 760→540 Hz，55 ms |
| `countdown(final)` | 倒计时每步 | 三角 + 正弦（倒数 523 / 784 Hz）；出发 880 / 1318 Hz 且时长更长 |
| `edge` | 撞路缘 | 带通噪声 1700→600 Hz + 方波 165→62 Hz（lowpass 900） |
| `offroad` | 离开道路（森林） | 低通噪声 720→180 Hz + 正弦 96→42 Hz |
| `oncoming` | 驶入对向车道 | 两轮喇叭双音（锯齿 466 + 方波 349 Hz，经 1500 / 1100 低通）+ 带通噪声 |
| `same` | 剐蹭同向车 | 带通刮擦 2400→700 Hz + 低通噪声 500→140 + 三角 190→70 + 方波 720→260 |
| `crash` | 撞对向来车 | 低通爆裂噪声 2600→260 + 带通高频 + 锯齿 150→36 + 三角 620→180 |
| `pickup` | 撞击能量球 | 五声音阶四连音（MIDI 86 / 90 / 93 / 98，各由三角 + 高八度正弦组成，55 ms 递进） |
| `boost` | 开始氮气 | 带通噪声 420→2400 + 锯齿 130→300 |
| `zone` | 切换路段 | 三角 659.25 / 987.77 Hz 双音 |
| `vanish` | 能量球低速消散 | 正弦 720→230 + 三角 480→180 + 带通噪声 1800→480 |
| `gameover(reason, record)` | 进入结算 | 六个下行三角音符（78→66）；刷新纪录时追加上行四音（74→86） |

底层函数：`sfxTone(type, f0, f1, dur, vol, delay, cutoff)`（振荡器 + 起音 6 ms + 指数衰减 + 可选低通）与 `sfxNoise(type, f0, f1, dur, q, vol, delay, attack)`（循环噪声缓冲 + 可扫频滤波 + 包络），仅在 `ctx.state === 'running' && enabled.sfx` 时发声。

---

## 6. 渲染管线（`04 · render`）

### 6.1 画布与分辨率

`resizeCanvas()`：`W = max(320, innerWidth)`、`H = max(320, innerHeight)`、`DPR = min(devicePixelRatio, 2)`；若 `W × H × DPR² > 4,600,000` 则把 DPR 压到 ≤ 1.5；画布像素尺寸为 `W·DPR × H·DPR`，通过 `ctx.setTransform(DPR, 0, 0, DPR, 0, 0)` 让全部绘制以 CSS 像素为坐标。

### 6.2 天空 `drawSky(P)`

自远到近：天空三段渐变（`skyTop → skyMid → skyLow`）→ 星空（夜间 150 颗星，`STARS` 含位置 / 大小 / 闪烁相位）→ 月亮 / 太阳（径向光晕 + 圆盘 + 光环）→ 云（`drawClouds` 两层：`CLOUDS_BACK` / `CLOUDS_MID`，径向渐变团块，随 `state.pan` 平移、随 `nightMix` 压暗）→ 远山（`drawRidge` 三层：基础 y、振幅、颜色、平移系数、频率、相位、雪顶开关；山脊用正弦叠加的折线路径，雪顶为条件 #if 三角块）→ 飞鸟 `drawBirds(P, alpha)`（白天少量 V 形鸟影）。

### 6.3 伪 3D 投影与道路分段

```js
function projectBoundary(zRel, worldY, centerOff, camY) {
  const scale = CAM_DEPTH / zRel;
  return {
    x: W / 2 + (centerOff - state.playerX * ROAD_W) * scale * W / 2,
    y: H / 2 - (worldY - camY) * scale * H / 2,
    w: scale * ROAD_W * W / 2,
  };
}
```

`renderWorld(P)` 每帧：

1. 取 `posMod = mod(state.position, TRACK_LEN)`、`baseIdx`、`basePercent`；由玩家所在段 `pIdx` 求 `playerY` 与 `camY = playerY + CAM_HEIGHT`；`drawSky(P)`；
2. `samples.fill(null); drawn.fill(false);`
3. 从 `n = 0` 到 `DRAW_DIST − 1` 依次投影每段（见 6.4），写入 `samples[n] = p1`、`samples[n + 1] = p2`；
4. 跳过条件：`!p1.valid || !p2.valid`（近端在摄像机前 ≤ 4 单位）、`p1.z <= CAM_DEPTH`、`p2.y >= p1.y − 0.02`（背面 / 过小）、`p2.y >= maxy`（被更近处山丘遮挡）；否则 `drawRoadSegment(seg, p1, p2, n, P)`、`maxy = p2.y`、`drawn[n] = true`；
5. `drawDecor(P, baseIdx)`（由远到近绘制路侧景物 / 岩壁 / 护栏 / 悬索桥 / 桥塔）；
6. `drawFireflies(P)`（夜间）、`drawHeadlightPool(P)`（夜间车灯光池）、`drawSpeedLines(P)`、`drawRoadItems(P, posMod)`（车辆与能量球，由远到近）。

`band(p1, p2, a, b, color)` 绘制两条边为 `lat = a / b` 的梯形；`drawRoadSegment` 的色带（加宽后）：

| 区域 | lat 范围 | 颜色 |
| --- | --- | --- |
| 地形底色（整行铺满） | 全屏 | `terrainKeys(zone)` 按森林 / 悬崖 / 桥梁 / 陡坡取两色交替（`alt = floor(index / RUMBLE_LEN) & 1`） |
| 路缘警示带 | ±[1.395, 1.5825] | `rumbleA`（朱红）/ `rumbleB`（米白）交替 |
| 沥青路面 | ±1.395 | `roadA / roadB` 交替 |
| 白色边线 | ±[1.272, 1.3275] | `roadEdge` |
| 中央双黄线 | ±[0.03, 0.078] | `roadYellow` |
| 远方雾气 | 整行 | `P.fog`，α = `FOG_TABLE[n] × 0.94` |

### 6.4 弯道横向偏移的连续积分

旧写法在每次跨过路段边界时会让前方所有边界横向跳变 `(2n−1)·curve`，造成弯道上路面与车辆“一闪一闪”。现行实现把相机所在的 base 段只计入前方剩余比例 `d = 1 − basePercent`，后续每段 `d = 1`：

```text
x  = 0   // 当前段近端道路中心线相对摄像机朝向的横向偏移
dx = 0   // 当前累计斜率（每前进一整段所增加的偏移）
for n = 0 .. DRAW_DIST-1:
    d      = (n === 0) ? (1 - basePercent) : 1
    c      = seg.curve
    xEnd   = x + dx × d + 0.5 × c × d²       // 梯形积分到本段远端
    dxEnd  = dx + c × d
    p1 = projectBoundary(z1, seg.y1, x,    camY)
    p2 = projectBoundary(z2, seg.y2, xEnd, camY)
    x  = xEnd；dx = dxEnd
```

当 `basePercent → 1` 时 `d → 0`，`xEnd → 0`、`dxEnd → 0`，与下一段 `basePercent = 0` 的初值严格衔接，因此所有远端边界的屏幕位置随时间连续；在无限远处等价于二次积分 `0.5·c·n²`，与原弯道观感一致（实测 7231 个边界采样 0 次回跳）。

### 6.5 悬崖岩壁与护栏

- `drawCliffWall(seg, s1, s2, P, alpha, n)`：墙面自 `baseLat = 1.905` 向上收拢到 `topLat = 2.355`；高度 `wallHeightAt(index) = clamp(880 + 360·sin(k×0.19+1.2) + 260·sin(k×0.057+0.4) + 150·sin(k×0.43), 420, 1850) × ramp`（`wallRamp` 在悬崖区间首尾 12 段渐变收束）；绘制主墙面（`wallA / wallB` 交替）、顶部亮层、中下部暗面、顶缘受光描边、两道岩层分界线（f = 0.4 / 0.62）与竖向裂隙 / 明暗折面（哈希决定）。
- `drawGuardrail(seg, s1, s2, P, alpha, side, n)`：`lat = side × 1.755`；每 3 段一根立柱（带反光条），护栏梁分上下沿双色条带。
- 仅 `zone === 'cliff'` 绘制岩壁（右侧）与左侧护栏；悬崖区的深谷石峰 / 岩石 / 灌木已在 `decorateTrack` 中按路段放置。

### 6.6 悬索桥

- `cableHeightAt(b, p)`：缆索高度曲线——塔顶处 2700 → 主跨中点下垂到 1120 再回升（边跨由锚点 560 平滑上升到塔顶 2700），塔位 `t1 = 54`、`t2 = 210`。
- `drawBridgeSection(seg, s1, s2, P, alpha, n)`（仅 `zone === 'bridge'`）：
  - 桥面两侧（`lat = ±1.6725`）：桥面厚度、上下两道钢梁、立柱（每 2 段）、高光描边；
  - 两侧主缆（`lat = ±1.875`）：按 `cableHeightAt` 连成粗线 + 高光线；每 3 段绘制一根吊索；每 6 段绘制一个灯串光点（`lighter` 混合，夜间更亮）；
  - `bp === b.t1 || bp === b.t2` 时调用 `drawBridgeTower(s1, P, alpha, bp === b.t1)`。
- `drawBridgeTower(s, P, alpha, showBanner)`：
  - `topY = baseY − 2900·px`；两根塔柱位于 `leftX / rightX = s.x ∓ 1.95·s.w`，柱宽 `pw = max(2.4, s.w × 0.085)`，柱面渐变 + 受光条 + 柱顶帽石；
  - 两道横梁：`beams = [1560, 2360]`，厚度 `thick = max(2, 138·px)`，钢色 → 暗色 → 底部阴影渐变 + 顶部高光线；
  - **欢迎横幅**（仅 `showBanner === true`，即第一座桥塔）：位于上横梁下沿 `2360 − 69` 与下横梁上沿 `1560 + 69` 之间的空档；`gapH = 662·px`，`gapH ≥ 9` 且与屏幕相交时绘制：深松绿渐变牌面 `#1C5A4B → #0D332B` + 金色描边 `rgba(242,177,52,.95)` + 两端金色圆钉；两行文字「欢迎访问飞狐的部落格」（`#FFE9A8`）与「https://lucumt.info」（`#FFD166`），字号同时受牌面高度（0.46 / 0.3 倍）与两根塔柱间净宽（84%）约束并整体缩放，带轻微文字阴影；第二座桥塔不挂横幅，确保每圈经过云脊大桥只出现一次；
  - 下横梁中央灯笼：吊线、径向光晕（`lighter`，夜色更亮）、灯笼体与灯芯。

### 6.7 路侧精灵、环境光与速度线

- `drawSegSprite(sp, n, fade)` → `drawModeImage(key, x, y, pxW, pxH, fade, ax, ay, flip)`：`pxH = sp.h × s.scale × H / 2`；`drawModeImage` 按 `nightMix` 交叉绘制日 / 夜两套精灵，`flip` 时水平镜像。
- `drawDecor(P, baseIdx)`：`n` 从远到近；悬崖段先画岩壁 → 非路牌精灵 → 路牌 → 左侧护栏；桥梁段画桥体（含塔）；其余段先非路牌 → 路牌。近处精灵按 `n` 顺序覆盖远处。
- `drawFireflies(P)`：夜深时以 `lighter` 绘制 16 只缓慢游走 / 闪烁的萤火虫。
- `drawHeadlightPool(P)`：夜间在屏幕下方叠一层椭圆形车灯光池。
- `drawSpeedLines(P)`：速度超过极速约 52% 或氮气时，以 `hash` 生成的放射状速度线（屏幕空间），按 `state.speed` / `boosting` 控制强度。

### 6.8 车辆与能量球

- `sampleAtRel(rel)`：把相对距离 `rel` 换算为采样序号 `n = floor(rel / SEG_LEN)` 与比例 `t`，在 `samples[n] / samples[n + 1]` 间线性插值 `x / y / w / scale`；若两侧都未被标记 `drawn` 则返回 `null`。
- `drawRoadItems(P, posMod)`：收集三类物件——对向来车（`rel ∈ [620, DRAW_DIST × SEG_LEN)`）、同向慢车（`rel ∈ [600, …)`）、激活的能量球（`rel ≥ PLAYER_Z − 70`），按 `rel` 由远到近排序后逐个采样绘制；开启 `traceRoad` 时把每项写入 `window.__cangling.lastRoadItems`。
- `drawCarItem(car, s, P)`：以 `x = s.x + lane·s.w` 绘制车头精灵，`pxW = roadW × 2 × s.w`；夜间叠加两只前照灯径向光晕（`def.heads`）。
- `drawSameCarItem(v, s, P)`：绘制车尾精灵，夜间 / 傍晚叠加尾灯红色光晕（`def.tails`）。
- `drawBoxItem(box, s, P)`：能量球完整视觉（`pxD = 0.12·s.w`）：
  1. 光柱（外柱渐变 + 亮芯脉冲）与 6 颗螺旋上升的能量微粒；
  2. 地面能量阵（径向柔光 + 旋转虚线环 + 向外扩散脉冲环）；
  3. 球体柔光与 `orb` 精灵（等离子里层）、两条倾斜环绕轨道与运行光点、随机电弧、四芒星闪；
  4. 悬浮得分标签：胶囊 + 指尖 + 能量菱形 + 动态文字 `+得分`（`orbRewardFor(当前车速)`）；车速不足 60 km/h 时标签变暗、描边与菱形转为琥珀色，上方显示「车速 ≥ 60 km/h 才能撞击」；菜单演示中按 60 km/h 显示 +100。

### 6.9 摩托车与骑手 `drawBike(P)`

```text
bm = bikeMetrics()（k = h / 612，baseY = H × 0.962，baseX = W / 2）
bob    = sin(t×13.5)×0.7 + sin(t×23.1)×0.35（骑行）；菜单慢速；越野时叠加 sin(t×39)×2.4
wobble = 越野时 sin(t×27)×0.022 + sin(t×13)×0.013
crash  = crashWobble × sin(t×36)
lean   = state.lean + wobble + crash
翻滚：tumbleOn = tumbleT > 0 && tumbleDur > 0
       tp = tumbleT / tumbleDur
       tp < 0.82：a = tp / 0.82；lift = sin(π·a)·tumbleH·k；spin = −tumbleDir·2π·a；drift = tumbleDir·sin(π·a)·46·k
       tp ≥ 0.82：b = (tp−0.82)/0.18；lift = sin(π·b)·tumbleH·0.2·k（落地回弹小跳）；spin = 0
```

绘制顺序：

1. **地面阴影**：椭圆随 `lean` 偏移，腾空时按 `liftNorm` 缩小并变淡；
2. `translate(bx + drift, by − lift)` → `rotate(lean)` → 若有 `spin` 则围绕车身中部 `cy = −150·k` 旋转（`translate(0, cy) → rotate(spin) → translate(0, −cy)`）；
3. **尾灯光晕**（刹车时半径 138→176k、α 增大）；
4. **车体精灵**：按 `nightMix` 交叉绘制 `BIKE_DAY / BIKE_NIGHT`；
5. **尾灯核心高光**（刹车时更亮更大）；
6. **刹车灯**（`brakeLit = state.braking && screen === 'playing'`）：额外径向光晕、整条尾灯 `lighter` 染色、高亮灯芯条；
7. **转向灯**（`state.turnSide !== 0 && screen === 'playing'`）：相位 `ph = mod((t − turnStart) × 2.7, 1)`，`ph < 0.56` 为亮；亮时绘制琥珀光晕、对应半条尾灯染色、灯体 `#FFD35A` + 白热灯芯，暗时保留半透明灯体；灯位 `lx = side × 21·k`、`ly = (429 − 612)·k`；
8. **氮气尾焰**（空格冲刺）：每侧排气口（`ex = ±67·k`、`ey = (577 − 612)·k`）外焰橙红 + 内焰蓝白 + 热核光晕，闪烁由 `sin(t×43)` 调制；
9. **加速尾焰**（`!boosting && throttle > 0 && screen === 'playing'`）：较小但清晰的橙黄外焰 + 蓝白内焰 + 热核光晕（`len = (48 + 30f)·k·flick`），与 `updatePlaying` 中持续喷出的火星 / 淡烟粒子配合。

`lean` 的平滑来自 `updatePlaying` 的 `leanTarget = steerVis × 0.24 + curve × 0.032`（一阶低通 `dt × 8`）与 `updateAttract` 的演示摆动。

### 6.10 粒子与飘字

- `particles` 为对象池数组（上限约 280），字段 `x, y, vx, vy, grav, drag, life, max, size, color, shape, alpha, rot, vr, grow`；`drawParticles(P)` 支持 `ring`（扩散 / 收缩环）与 `circle / rect`；颜色按 `P[color]` 取当前帧调色板（`spark, boost, roadEdge, smoke, dust, tealFX, rumbleA, …`）。
- `burstSparks(kind)` 预设：`crash`（对撞火花 + 烟）、`edge`（路缘火星）、`offroad`（尘土）、`same`（剐蹭火花 + 烟）、`energy`（多层冲击环 + 青蓝 / 金色粒子 + 上升光点）、`vanish`（淡青扩散环 + 冷色碎光 + 淡烟）、`land`（翻滚落地尘土 + 火星）、`boost`（氮气尾焰碎屑）。
- `floatTexts`：`addFloat(delta, label, tone)`（大号分值 + 小字说明，连续触发错位）、`addNotice(label)`（纯提示飘字，无分值）；`drawFloatTexts()` 绘制描边文字并向上升起淡出。
- `addFeed(delta, label, tone)`：左上事件流 DOM 标签（最多 4 条，2.35 秒后淡出）。

### 6.11 总渲染入口

`render()`：`framePalette(state.nightMix)` → 取 `state.shake` 生成随机平移抖动（仅在 `shake > 0.1`）→ `renderWorld(P)` → 能量闪光（`energyFlash`）→ `drawBike(P)` → `drawParticles(P)` → `drawFloatTexts()` → 对向车道红色边缘警示（`dangerFlash`）。

### 6.12 渲染插值 `renderWithInterpolation(alpha)`

```text
if (!rInterp.valid || alpha >= 0.999) { render(); return; }
保存 state 的渲染相关字段（position, playerX, speed, timeAbs, lean, steerVis, pan, energyFlash, dangerFlash, shake, crashWobble）
mix(prev, cur, limit) = |cur − prev| > limit ? cur : lerp(prev, cur, alpha)   // 传送 / 复位时不插值
state.position = 跨回环修正后的 lerp(rInterp.position, cur, alpha)（|Δ| > 4000 则用 cur）
其余字段按各自上限调用 mix()
对 cars / sameCars / boxes 的每个对象：若引用未变且 |Δz| ≤ 1500，则临时把 o.z 设为 lerp(prevZ, curZ, alpha) 并记录恢复
render()
恢复所有临时修改的 state 与 z
```

`snapshotRenderPrev()` 在每次 `step(FIXED)` 之前调用并保存上述“步进前”值，因此当一帧内跑了多步时 `rInterp` 是最后一步之前的状态，`alpha = simAcc / FIXED` 恰好表示“最后一步之后又流逝了多少比例的时间”。在 60 / 120 / 144 Hz 屏幕上，渲染位置每帧按真实时间匀速前进；车辆重投放（`|Δz| > 1500`）与开局传送（`|Δ位置| > 4000`）自动跳帧不插值。`viewAlpha` 同时被小导航图 `drawNavMap` 复用，使位置指针与主画面完全同步。

---

## 7. 游戏逻辑（`05 · game`）

### 7.1 全局状态 `state`

| 分组 | 字段 | 说明 |
| --- | --- | --- |
| 流程 | `screen, prevScreen, difficulty, finishReason` | 当前界面与结束原因（`edge / offroad / oncoming / same / car / wrongway / offroad_timeout / fall_bridge / fall_cliff`） |
| 位置 / 运动 | `position, playerX, speed, throttle, braking, boosting, boostLocked, offroad, boost, lean, steerVis` | `position` 为赛道进度；`boost` 为氮气余量（0–100） |
| 灯光 | `turnSide, turnTimer, turnStart` | 转向灯：当前侧（−1 / 1）、剩余补闪时间（松开后 0.42 秒）、起始时刻 |
| 反馈 | `shake, crashWobble, energyFlash, dangerFlash` | 屏幕震动、碰撞晃动、能量闪光、逆行红边 |
| 翻滚 | `tumbleT, tumbleDur, tumbleDir, tumbleH` | 事故翻滚进度 / 时长 / 方向 / 腾空高度 |
| 计时 | `timeAbs, runTime, orbClock, pan` | 全局时间、本局用时、能量球时钟、天空平移 |
| 计分 | `score, peak, distance` | 当前分、本局最高分（用于排行榜）、里程 km |
| 惩罚 | `edgeCd, offroadCd, carCd, sameCd, oncomingArmed, oncomingTime, offroadTime` | 各类冷却与超时计时 |
| 统计 | `counts { edge, offroad, oncoming, same, car, box }` | 结算与排行榜记录用 |
| 其他 | `zoneKey, zoneName, zoneDesc, slope, gear, newRecord, recordRank, lastRecordId, exhaustAcc, dustAcc, zoneBannerTimer, nightMix` | 路段信息、档位、排行结果与特效累计量 |

另有模块级对象：`cars`（对向来车）、`sameCars`（同向慢车）、`boxes`（能量球对象池）、`particles`、`floatTexts`。

### 7.2 状态机与界面切换

```text
menu ──Enter/开始──▶ countdown ──2.6s──▶ playing
playing ──Esc/P/失焦/隐藏──▶ paused ──Enter/Esc/P/继续──▶ playing
paused ──重新出发──▶ countdown；paused ──主菜单──▶ menu
playing ──积分归零 / 滞留超时 / 冲出道路──▶ gameover ──Enter/再跑一趟──▶ countdown；──Esc/主菜单──▶ menu
```

- `setScreen(name)`：切换 `#menu / #hud / #countdown / #pause / #gameover` 的 `hidden` 类并写入 `#app.dataset.screen`；离开骑行类界面时隐藏路段横幅。
- `enterMenu()`：重置 `state`（位置、玩家、速度、分数、计数、冷却、转向灯、翻滚、能量球时钟等）、`initTraffic()`、`initBoxes()`、清空事件流与横幅、`setScreen('menu')`、`Sound.setBgmState('menu')`。
- `startGame()`：先关闭分享 / 排行榜 / 退出弹层，重置状态（`position = 0`、`playerX = 0.72`、`speed = 0`、`score = 100`…），`initTraffic()`、`initBoxes()`，`setScreen('countdown')`，`countdown = 2.6`，`Sound.setBgmState('play')`。
- `beginRiding()`：`setScreen('playing')`，显示起始路段横幅与倒计时结束提示。
- `pauseGame()` / `resumeGame()`：冻结 / 恢复，`Sound.setBgmState('pause')` / `'play'`，暂停时清空按键并渲染暂停面板数据。
- `backToMenu()`：关闭弹层、`enterMenu()`、刷新设置 UI。
- `endRun(reason)`：仅允许从 `playing` 进入；记录 `finishReason`，清空油门 / 刹车 / 按键与晃动，`saveRecord()` 写入排行榜，`setScreen('gameover')`、`renderGameOver()`、`Sound.setBgmState('over')`、`Sound.sfxGameOver(reason, newRecord)`。

### 7.3 输入

- `keys = { ArrowLeft, ArrowRight, ArrowUp, ArrowDown, Space }` 记录按住状态；`onKeyDown` 先 `preventDefault` 处理方向键 / 空格 / Enter，再 `Sound.unlock()`，写入 `keys[code]`。
- 弹层拦截顺序（在写入 `keys` 后立即判断，命中则直接返回）：

```text
handleExitKey(e)        → 退出界面：Esc/Enter 返回主菜单；← → 切换排行难度；其它键吞掉
handleBoardKey(e)       → 本地排行榜：Esc 关闭；← → 切换难度分页；其它键吞掉
handleShareKey(e)       → 分享面板：Esc 关闭；其它键吞掉
handleRouteMapKey(e)    → 路线规划地图：Esc / M 关闭；Enter 出发；← → 切换路段；其它键吞掉
```

- 然后 `if (e.repeat) return;`：`M` → 菜单 / 暂停打开路线图，骑行中先暂停再打开；`Q` → 菜单 / 暂停 / 结算打开退出界面；`Enter` → 菜单 / 结算开始、暂停恢复；`Esc` / `P` → 骑行 / 倒计时暂停、暂停恢复、结算 `Esc` 返回主菜单。
- `onKeyUp` 复位 `keys`；`clearKeys()` 清空所有按键与触屏按钮的 `active` 状态；`window.blur` 与 `visibilitychange`（隐藏时若在骑行 / 倒计时则自动暂停）。
- 触屏：`#touch button[data-vkey]` 通过 `pointerdown / pointerup / pointercancel / lostpointercapture` 直接写 `keys[vkey]`。

### 7.4 交通系统

- `initTraffic()`：
  - **对向来车** `cars`：数量 = `d.traffic`（3 / 5 / 7）；初始位置在当前前方 42–(42 + min(142, n×22) + 9) 段随机分布；类型按 `CAR_TYPES` 轮换（奶油轿车 / 琥珀轿车 / 面包车 / 货车）；速度在 `d.trafficSpd` 内随机；`lane = −0.705`；`halfW` 取 `CAR_TYPES[type].halfW`；
  - **同向慢车** `sameCars`：数量 = `d.sameTraffic`（2 / 3 / 5）；初始段位：简单 `[142, 438]`、中等 `[112, 320, 530]`、困难 `[96, 236, 382, 528, 672]`（加随机偏移）；类型按 `SAME_TYPES` 轮换（轿车 / 面包车 / 货车车尾）；速度 36–46 / 31–40 / 25–33 km/h；`lane = 0.555 + rand × 0.105`。
- `moveTraffic(dt)`：
  - 对向车：`z = mod(z − speed × 24 × dt, TRACK_LEN)`；当 `rel = mod(z − position, TRACK_LEN) > TRACK_LEN − 4500`（已驶到玩家身后并越过）时重新投放到前方 `(DRAW_DIST + 6 + rand × 58)` 段，重设速度并做 4 次避让检查（与其他对向车距离 `< 1500` 则再前移 `+2200`）；
  - 同向慢车：`z = mod(z + speed × 24 × dt, TRACK_LEN)`；被玩家超过并落到身后（`rel > TRACK_LEN − 4500`）后投放到前方 `(DRAW_DIST + 12 + rand × 55)` 段，随机新车道并避让其他慢车（`< 1900` 则 `+2600`）。

### 7.5 能量球系统

**常量**：

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `ORB_LANE_MIN / ORB_LANE_MAX` | 0.45 / 0.87 | 能量球只在本侧车道内出现（右侧车道内部；车道加宽后中心约 0.70） |
| `ORB_MAX_PER_MIN` | 2 | 任意 60 秒游戏时间窗口内最多出现 2 颗 |
| `ORB_MIN_GAP` | 25 秒 | 两次出现的最小间隔 |
| `ORB_MIN_SPEED` | 60 km/h | 低于此速度无法撞击（直接消散） |
| `ORB_BASE_SCORE` | 100 | 60 km/h 撞击的基础分 |

**对象池与节奏**：

- `boxes` 固定 2 个对象（`{ z, lane, seed, serial, active }`）：`initBoxes()` 把第 1 个放在开局前方 22 段、车道 0.705 并设为激活，把 `orbClock` 时刻记入 `orbLog`；第 2 个保持非激活并预置在 420 段外。
- `orbSpawnAllowed(now)`：先弹出 `orbLog` 中 `≤ now − 60` 的旧记录；若剩余 `≥ 2` 返回 false；若距最后一条不足 25 秒返回 false；否则 true。
- `spawnOrbAhead(box)`：放在 `(DRAW_DIST + 6 + rand × 12)` 段外的雾中，随机车道 `orbLane()`，`orbLog.push(now)`，`resolveBoxConflict` 若与其他球（`< 1100`）或同向慢车（`< 1900`）过近则 `+2800` 段避让。
- `updateOrbSpawns()`：只尝试补充第一个非激活球，允许时生成（同一时间只有 1 颗在场）。
- `retireOrb(box)`：置为非激活并立即尝试补充（仍受 `orbSpawnAllowed` 约束）；`recyclePassedBoxes()` 把被甩在身后超过 `TRACK_LEN − 3200` 的激活球退场。
- `orbClock` 在 `step()` 中仅当 `screen ∈ {menu, countdown, playing}` 时累计，因此频率限制按“游戏时间”计算且主菜单演示不会提前消耗配额。

**得分与消散**：

- `orbRewardFor(speed) = 100 + max(0, round(speed − 60))`：60 km/h 起 +100，每快 1 km/h 多 1 分（简单极速 160 → +200；中等氮气 244 → +284；困难氮气 298 → +338）。
- 碰撞条件（`updatePlaying`）：纵向 `|dz| < 210` 且横向 `|playerX − box.lane| < 0.25`；
  - `speed ≥ ORB_MIN_SPEED` → `collectBox(box)`：加分、更新 `peak`、`counts.box += 1`、震动 4.5、`energyFlash = 0.85`、`Sound.sfxPickup()`、`burstSparks('energy')`、事件流与飘字 `+reward 撞击能量球`、分数弹跳动画、`retireOrb(box)`；
  - `speed < ORB_MIN_SPEED` → `vanishOrb(box)`：`burstSparks('vanish')`、`addNotice('车速不足 60 km/h · 能量球消散')`、`Sound.sfxVanish()`、`retireOrb(box)`（不加分、不计入 `counts.box`）。

### 7.6 计分、惩罚与超时

`PENALTY` 表：

| kind | delta | label | cd（秒） | shake | 特殊效果 |
| --- | --- | --- | --- | --- | --- |
| `edge` | −10 | 撞到路缘 | 0.95 | 7 | 速度 ×0.94；路缘火花；`sfxEdge` |
| `offroad` | −20 | 离开道路 | 1.35 | 10 | 速度 ×0.85；尘土；`sfxOffroad` |
| `oncoming` | −20 | 驶入对向车道 | 0 | 9 | 速度 ×0.96；`dangerFlash = 0.8`；喇叭双音 `sfxOncoming` |
| `same` | −20 | 剐蹭同向车辆 | 1.8 | 11 | `crashWobble = 0.13`；速度 ×0.4；`dangerFlash = 0.55`；火花 + 烟 `burstSparks('same')`；`sfxSame`；**`startTumble('same')`** |
| `car` | −30 | 迎面相撞 | 1.4 | 18 | `crashWobble = 0.2`；速度 ×0.34；`burstSparks('crash')`；`sfxCrash`；**`startTumble('car')`** |

`applyPenalty(kind)`：扣分（下限 0）→ `counts[kind] += 1` → `shake` → 分项特效 + 翻滚触发 → 事件流 / 飘字 / 分数抖动 → 若 `score ≤ 0` 则 `endRun(kind)`。

**滞留与坠落**（`updatePlaying`）：

- 对向车道：`playerX > 0.09` 重新武装 `oncomingArmed`；`playerX < −0.09` 且已武装时触发一次 `oncoming` 扣分。`playerX < −0.09` 持续累计 `oncomingTime`，达到 `ONCOMING_LIMIT_SEC = 5` → `endRun('wrongway')`（HUD 显示「逆行 x.x 秒后收车」）；回到右侧时清零。
- 道路外部（`|playerX| ≥ 1.65`）：
  - `FALL_ZONE = { cliff, bridge, steep }`（悬崖栈道、回音崖壁、云脊大桥、鹰嘴陡坡）→ 立即 `endRun(pSeg.zone === 'bridge' ? 'fall_bridge' : 'fall_cliff')`；
  - 森林路段（松林驿道、下坡林道）→ 累计 `offroadTime`，达到 `OFFROAD_LIMIT_SEC = 10` → `endRun('offroad_timeout')`（HUD 显示「出界 x.x 秒后收车」）；回到路面清零。
- `updateHudDom()` 每帧比较两个剩余时间，显示更紧迫的一项：`.hud-wrongway.show`，`offroad` 模式使用琥珀色主题，更新徽标文字（逆行 / 出界）、说明与 `#wrongway-left` 倒计时（一位小数）。
- 结束界面标题（`renderGameOver`）按 `finishReason` 显示：`wrongway → 对向车道滞留 5 秒 · 强制收车`、`offroad_timeout → 离开道路 10 秒未返回 · 强制收车`、`fall_bridge → 冲出桥面 · 坠入云脊峡谷`、`fall_cliff → 冲出悬崖 · 坠入深谷`、其它 → `积分耗尽 · 行程结束`。

**事故翻滚 `startTumble(kind)`**：

```text
strong  = kind === 'car'
tumbleT = 0.0001；tumbleDur = strong ? 1.15 : 0.95；tumbleH = strong ? 200 : 150
tumbleDir = 碰撞前转向方向（left → −1，right → +1），无转向时随机 ±1
```

- `step()` 中独立于界面推进 `tumbleT`：跨过 `0.82 × tumbleDur` 时触发 `burstSparks('land')` 与 `shake ≥ 3.5`（落地尘土 / 火星），到达 `tumbleDur` 时复位为 0。由于该逻辑在 `step()` 顶部而非 `updatePlaying` 内，即使该次碰撞把积分打到 0、界面切到 `gameover`，翻滚仍会在结算面板后方播完。
- `drawBike` 依据 `tp = tumbleT / tumbleDur` 计算升空高度、整圈旋转（`−tumbleDir × 2π × a`，落地时恰好回到正立）、横向漂移与落地回弹小跳；影子随之缩小变淡；所有车灯 / 尾焰随车体一起旋转。

### 7.7 能量球之外的主循环与 HUD

- `updateCountdown(dt)`：2.6 秒倒计时按 0.65 秒分步显示「3、2、1、出发!」并播放对应音效；副标题提示能量球规则；结束调用 `beginRiding()`。
- `updateAttract(dt)`：主菜单演示——固定 54 km/h、在 `0.72 ± 0.075` 车道间缓慢摆动、推进位置与车流 / 能量球、循环路段信息。
- `updateHudDom()`：速度数字与弧形 `stroke-dashoffset`、氮气弧形、`#speedo.boosting`、里程、坡度、路段名与坡度胶囊、档位、氮气数值、滞留警告、`drawNavMap()`。
- `updateEngineAudioFrame()`：组装引擎声输入并调用 `Sound.updateEngine`。
- `frame(now)`：见 2.2。

### 7.8 存档与排行榜

- `SETTINGS_KEY = 'cangling.settings.v1'`：`settings = { difficulty, mode, music, sfx }`（`loadSettings / saveSettings`，读取时逐项校验）。
- `BOARD_KEY = 'cangling.board.v1'`：`board` 数组；`loadBoard()` 逐条校验难度与分数并归一化为 `{ id, score, finalScore, distance, time, boxes, edge, offroad, oncoming, same, car, difficulty, mode, date }`；`sortBoard` 按 `score ↓ → distance ↓ → time ↑ → date ↑` 排序；`trimBoard` 每档最多保留 20 条。
- `saveRecord()`：以本局 `peak / distance / runTime / counts / difficulty / mode / Date.now()` 生成记录 → 入榜 → 裁剪 → 计算同难度名次写入 `state.recordRank`、`state.newRecord = (rank === 0)`、`state.lastRecordId` → 写回 `localStorage`。
- `renderBoard(el, highlightId, difficulty)`：菜单前 5 名（名次、分数、里程与天色），空榜提示「暂无记录 · 首趟出发即可登榜」；`renderGameOver` 额外显示本局名次（新纪录 / 英雄榜第 N 名 / 本局未入榜）。

### 7.9 调试接口 `window.__cangling`

- 只读 getter：`state, settings, board, cars, sameCars, boxes, keys, spriteReady`。
- 常量与纯函数：`TRACK_LEN, TOTAL_SEGS, PLAYER_Z, SEG_LEN, ORB_MIN_SPEED, ORB_BASE_SCORE, orbRewardFor, ONCOMING_LIMIT_SEC, OFFROAD_LIMIT_SEC, ONCOMING_X`。
- 控制：`startGame, pauseGame, resumeGame, backToMenu, setMode, setDifficulty, applyPenalty, collectBox`（谨慎使用）。
- 观测：`soundDebug(), orbInfo()`；`advanceOrbClock(sec)`（推进能量球时钟并尝试补充，用于速率限制验证）。
- 子接口：`map.{open, close, state, zones}`（06）、`share.{open, close, state, getShareUrl, buildText, getPosterBlob}`（07）、`boardUI.{open, close, state, render}` 与 `navmap.{geometry, sampleForLap, viewLapZ}`（08）、`exitUI.{open, close, state, tryClose}`（09）。
- `traceRoad` 开关：为 true 时 `drawRoadItems` 记录 `lastRoadItems`、`renderWorld` 记录 `lastSamples`（采样点 x / y / z、`drawn[]`、`baseIdx`、`basePercent`）。

---

## 8. 路线规划地图（`06 · routemap`）

### 8.1 数据构建

- `PLAN_ZONE_DEFS`：6 个路段的展示配置（`key, name, short, color, markerIdx, label, tip`），颜色：松林驿道 `#2F8A66`、悬崖栈道 `#E0802F`、云脊大桥 `#2E86C8`、鹰嘴陡坡 `#D8472B`、回音崖壁 `#C96A2B`、下坡林道 `#2F8A66`。
- `MAP_CTRL`：30 个控制点（800×400 设计坐标）构成的闭环；`MAP_SPANS` 把控制点映射为 6 段：`[0,4) [4,11) [11,15) [15,20) [20,25) [25,30)`。
- `buildPlanData()`：
  - 统计每段 `seg.zoneKey` 出现次数 → `PLAN_ZONES[i] = { …def, zone: i, segs, segStart, km: ROUTE_KM × segs / TOTAL_SEGS }`（赛道加倍后各段 `segs` 与 `km` 自动翻倍：168 / 392 / 264 / 412 / 128 / 344 段，0.39 / 0.91 / 0.61 / 0.95 / 0.30 / 0.80 km）；
  - 对 6 个 span 逐控制区间按 `MAP_STEPS = 22` 做 Catmull-Rom 插值生成 `ROUTE_SAMPLES`（每点带 `zone`），记录每段的采样区间 `ROUTE_RANGES[z] = { start, end }`，并把起点补到末尾形成闭环。
- `zoneOfSegment(segIdx)`：按 `PLAN_ZONES[i].segStart..+segs` 定位路段序号；`sampleIndexForSegment(segIdx)`：按路段内比例映射到对应的路线采样点序号（暂停来源的「当前位置」标记使用）。

### 8.2 绘制（`drawRouteMap`）

- 画布按 `devicePixelRatio` 自适应尺寸，以 `scale = min(cw / 800, ch / 400)` 居中变换到 800×400 设计坐标；`mapView = { scale, offX, offY, cw, ch }`。
- 图层顺序：纸底 `#EFE6D0` → `drawMapBackground`（等高线、松林、山峰「松风岭」「云脊峰」、草原色块）→ `drawMapRiver`（云脊峡谷与河流波纹、斜排文字）→ `drawMapRoute`（路线投影暗影、米白描边、分段主色描边、当前高亮路段外发光、细高光、行驶方向箭头）→ `drawMapMarkers`（路段编号圆点、路段名称、起点 / 终点、暂停来源的「当前位置」黄点与标签、指北针）。
- `drawElevation()`：按 `segments[i].y1 / y2` 绘制海拔面积图 + 六段彩色坡度折线 + 路段分界刻度 + 最低点「云脊大桥 · 最低点」与最高点「鹰嘴陡坡 · 最高点」标注。

### 8.3 交互与规划面板

- `buildMapZoneList()` 生成右侧「沿途路段」按钮列表；鼠标移动 / 点击画布通过 `pointerToMapZone` 找到最近路线采样点（阈值 21 px）并高亮对应路段；右侧列表悬停 / 点击同样更新 `mapState.hover / selected` 并调用 `updateMapSelectionUI()` 刷新提示文字。
- `refreshMapPlan()`：依据 `settings.difficulty` 计算 **单圈里程** `ROUTE_KM.toFixed(2)`（3.95 km）、**满速预计单圈时间** `TRACK_LEN / (maxSpeed × 24)`（中等 66 秒）、极速 / 氮气极速、对向来车、本侧同向车、能量球频率；菜单来源可切换规划难度（分段按钮），暂停来源锁定为本局难度并显示「本局难度：…（已锁定）」；菜单来源按 `Enter` 走 `startGame()`。
- `openRouteMap(origin)` / `closeRouteMap()`：显示 / 隐藏 `#route-map` 弹层，`retriggerSheet` 重播入场动画，`handleRouteMapKey` 在弹层打开时拦截键盘（`Esc` / `M` 关闭，`Enter` 出发，`←` `→` 切换路段，其他键吞掉防止穿透到底层游戏）。

---

## 9. 分享战绩（`07 · share`）

### 9.1 数据与文案

- `shareData()`：从 `state` 汇总 `{ score: peak, diffName, diffKey, night, modeName, distanceText, avg（runTime > 0.2 时 distance / (runTime / 3600) 取整）, timeText: fmtTime(runTime), boxes, newRecord, rank: recordRank, dateText }`。
- `getShareUrl()`：若页面来自非本机 `http(s)` 站点，使用 `origin + pathname（去掉 index.html）`；本地 `file://` / localhost 回退为 `SHARE_FALLBACK_URL = 'https://motorcycle.lucumt.info/'`。
- `buildShareText(data, url)`：四行文案——成绩与是否刷新纪录、难度 / 天色 / 里程 / 平均时速 / 能量球次数、固定宣传语「穿越松林驿道、悬崖栈道、云脊大桥与鹰嘴陡坡，云在轮下，路在崖边。」、游戏链接。

### 9.2 战绩海报 `drawSharePoster(data)`（720×1000）

| 区域 | 内容 |
| --- | --- |
| 天空与天体 | 白昼 / 星夜两套天空渐变；夜间 80 颗星；太阳 / 月亮位于 (606, 150)（半径 42 / 46）带光晕与月面暗斑；两朵云 |
| 远山 | 三层正弦叠加山脊剪影（色调随昼夜变化）+ 远雾渐变 + 近景松树剪影 |
| 山道 | 浅色边线 + 朱红路肩 + 深色路面的透视公路，延伸至画布底部 |
| 顶部 | 左上半透明胶囊「G318 苍岭风景道 · 山道摩托骑行」；右上「白昼 / 星夜」胶囊；大标题「苍岭天路」（楷体回退栈，深色投影）；朱红「摩旅」印章（旋转 0.07 rad，双字竖排）；「云在轮下，路在崖边。」 |
| 纸质战绩单 | 圆角米白卡片 + 虚线内框 + 投影：标签「本局最高积分」；超大号积分（数字多时自动缩小，≥ 78px）；右上「新纪录」朱红印章或「英雄榜第 N 名」胶囊；左下日期「分享于 YYYY.MM.DD」；右下「天色」「难度 · 中等」胶囊；分隔虚线；四项数据（行驶里程 km、平均时速 km/h、撞击能量球 次、骑行用时）；「路线足迹 · 单圈 3.95 km」（动态 `ROUTE_KM`）；六段彩色曲线与节点；路段名序列 |
| 底部 | 渐变压暗；「来苍岭天路，和我跑一趟山道」；金色描边链接胶囊（去协议、去尾斜杠）+「打开即玩 · 无需下载」；页脚「G318 苍岭风景道 · 分享于 YYYY.MM.DD」 |

### 9.3 分享流程

- `openShareModal()`：若路线图打开则忽略；收集数据、构建文案、绘制海报、启动 `refreshSharePosterBlob()`（`canvas.toBlob` 异步生成 PNG Blob 存入 `shareState.posterBlob`）、更新摘要徽章与系统能力提示、显示 `#share-modal`、聚焦主按钮。
- `shareToFriends()`：`navigator.share` 可用时——若 `File` 与 `navigator.canShare` 支持 `{ files: [posterPNG] }`，则分享 `{ title, text, files }`（链接已含在文案中），否则分享 `{ title, text, url }`；用户取消（`AbortError`）静默返回；其它失败或不支持时自动 `copyTextToClipboard` 回退并提示。
- `copyTextToClipboard(text)`：优先 `navigator.clipboard.writeText`（需安全上下文），失败时用隐藏 `textarea` + `document.execCommand('copy')` 降级。
- `saveSharePoster()`：等待 `ensureSharePosterBlob()`，以 `URL.createObjectURL(blob)` + `<a download="cangling-tianlu-score-{score}.png">` 触发下载并延时回收 URL。
- 所有操作通过 `showShareToast(msg)` 在面板内显示轻提示；点击分享文案框自动全选；`handleShareKey` 在面板打开时拦截 `Esc`（关闭）与其他按键（`Tab` 放行以保持焦点可达）；点击遮罩关闭。

---

## 10. 骑行小导航图与本地排行榜（`08 · navboard`）

### 10.1 骑行小导航图

- **几何**：`initNavMap()` 统计 `ROUTE_SAMPLES` 的包围盒（`minX/maxX/minY/maxY`），以 `NAV_W = 200` 设计宽度、`PAD = 9` 等比缩放为 `NAVID.pts`，`NAVID.h = ceil(spanY × k + 2 × PAD)`，并把 `#navmap-canvas` 的 `aspect-ratio` 设为 `w / h`；同时把 `.navmap-lap` 文本更新为 `环线 ${ROUTE_KM.toFixed(2)} km`。
- **位置映射**：`navViewLapZ()` 用与主画面相同的插值（`rInterp + viewAlpha`）计算本圈进度 `lapZ = mod(pos + PLAYER_Z, TRACK_LEN)` → `navSegmentAt(lapZ / SEG_LEN)` 得到 `{ zi, z, f }`（路段序号、路段定义、浮点采样序号 `f = range.start + local × (count − 1)`）。
- **绘制 `drawNavMap()`**（每帧由 `updateHudDom` 调用，画布尺寸按 CSS 像素 × DPR 自适应）：
  1. 全环线暗色衬底；
  2. 已骑路段（`0 → curF`）淡米色；前方路段按各路段主色高亮（从当前路段起逐段描出 `max(range.start, curF) → range.end − 1`）；
  3. 起点 / 终点红白圆点；
  4. 当前位置：方向光锥（26 设计单位的琥珀色扇形渐变）、脉冲圈（`sin(timeAbs × 5.4)`）、白色圆底 + 朱红导航箭头（按路线切线方向旋转）；
  5. 顶部 DOM：路段色点、路段名、序号 `n/6`；底部：本圈已骑里程 `km`（随 `lapZ` 实时刷新，保留两位小数）。
- **样式**：深色半透明卡片（夜间自动切为夜蓝底）、`pointer-events: none`；桌面位于 HUD 右上角操作按钮下方（`top = clamp(...) + 52px`，宽 178px）；手机端宽 124px、位于 `top: 102px`，隐藏「环线总长」文字；与分数卡、路段胶囊、操作按钮、码表、触控按钮均无重叠。

### 10.2 本地排行榜面板

- `renderBoardPanel(panel, diff, highlightId)`：通用渲染核心，`panel = { summary, tabs, note, list }`。
  - 汇总：`本地记录 N 条 / 最高积分 / 累计里程 km / 累计能量球 次`；
  - 分页按钮 `data-diff=easy|medium|hard` 的 `active` 与 `aria-pressed` 状态；
  - 列表行：奖牌（前三名金 / 银 / 铜圆章）或两位数序号、最高积分、`本局` 标签（`id === highlightId` 时整行 `.current` 高亮）、里程、用时、能量球次数、天色胶囊、完成时间（`formatRecordDate` 输出 `YYYY-MM-DD HH:mm`，无效时间为 `—`）；空榜时显示引导文案。
- `renderBoardModal()` 在通用渲染基础上维护「清空该难度记录」按钮可用性；`clearBoardForCurrent()` 为两步确认（第一次点击进入 `confirm` 状态并启动 3.5 秒复位定时器，第二次点击过滤 `board`、写回 `localStorage`、刷新弹窗与菜单 / 结算前五榜）。
- 弹窗交互：`openBoardModal(diff, highlightId)`（若分享面板打开则先关闭）、`closeBoardModal`、`handleBoardKey`（`Esc` 关闭、`←` `→` 切换难度分页、其他键吞掉）、点击遮罩关闭；`setBoardTab(diff)`。

---

## 11. 退出游戏（`09 · exit`）

- **入口**：主菜单底部 `#menu-exit-btn`、暂停菜单 `#pause-exit-btn`、结算界面 `#over-exit-btn`，以及 `onKeyDown` 中的 `KeyQ`（仅 `menu / paused / gameover` 三个界面）。
- **`openExitScreen(from)`**：
  - 骑行 / 倒计时中调用会先 `pauseGame()`；关闭已打开的排行榜 / 分享弹层；
  - 归一化来源：`gameover → 'gameover'`，`menu → 'menu'`，其余（暂停）→ `'pause'`；难度取菜单当前选择（`settings.difficulty`）或本局难度（`state.difficulty`）；
  - 重置提示文案、`renderExitScreen()`、显示 `#exit-screen`、清空按键、`Sound.sfxClick()`、`Sound.setBgmState('menu')`、聚焦当前难度分页。
- **`renderExitScreen()`**：复用 `renderBoardPanel` 渲染「目前的本地排行」（结算来源高亮本局记录 `state.lastRecordId`）；引言按来源区分：
  - `pause`：`本次骑行到此收车：最高积分 X 分 · 已行驶 Y km（中途退出不计入排行）。下面是这台设备上目前的本地排行：`
  - `gameover`：`本局最高积分 X 分，成绩已保存在本机。下面是这台设备上目前的本地排行：`
  - `menu`：`引擎熄火，山风先替你记着这一程。下面是这台设备上目前的本地排行：`
- **`tryClosePage()`**：「关闭页面」按钮调用一次 `window.close()`；140ms 后若页面仍在（脚本未被允许关闭非脚本打开的标签页），把提示文案切换为红色加粗的「浏览器没有允许网页自动关闭标签页：请直接关闭此标签页（Ctrl / ⌘ + W），或点「返回主菜单」继续留在游戏。」。
- **`exitReturnToMenu()`**：「返回主菜单」按钮、`Esc` / `Enter` 或点击遮罩：关闭退出界面并播放点击音；若来源不是菜单（或当前不在菜单），调用 `backToMenu()` 回到主菜单并重置对局；来源为菜单时只关闭弹层。
- `handleExitKey`：`Esc` / `Enter` 返回主菜单；`←` `→` 切换排行难度分页；其他按键吞掉（`Tab` 放行）。`handleExitKey` 在 `onKeyDown` 中优先级最高（先于排行榜 / 分享 / 地图）。
- 退出界面不改变游戏状态机：从暂停退出返回主菜单会放弃本局（不写排行榜）；从结算退出回到主菜单保留已写入的记录。

---

## 12. 界面层（HTML + CSS）

### 12.1 页面结构分区

| 分区 | 关键元素 | 说明 |
| --- | --- | --- |
| 画布层 | `canvas#scene`、`#vignette`（暗角）、`#flash`（全屏闪光） | 画布尺寸随窗口变化，叠加层纯 CSS |
| HUD `#hud` | `.hud-score`（分数卡）、`#event-feed`、`.hud-zone`（路段名 + 坡度）、`.hud-wrongway`（滞留警告）、`.hud-actions`（地图 / 昼夜 / 声音 / 暂停 / GitHub）、`.hud-navmap`（小导航图）、`.hud-readouts`（里程 / 坡度）、`.speedo`（弧形速度表、氮气环、档位、`空格 氮气` 标签） | `pointer-events: none`，仅按钮组 `auto` |
| 主菜单 `#menu` | `.menu-top`（G318 路牌、`路线图 · 提前规划`、白昼 / 星夜、声音、GitHub）、`.menu-hero`（标题 + `摩旅` 印章 + 通行券面板）、`.menu-bottom`（操作说明 + `Q 退出游戏`） | 通行券包含天色分段、三档难度卡、声音开关、山道英雄榜（前 5 + `本地排行 ›`）、规则摘要（`pass-note`）、出发按钮 |
| 弹层 | `#countdown`、`#zone-banner`、`#pause`、`#gameover`、`#route-map`、`#share-modal`、`#board-modal`、`#exit-screen` | 均为 `.overlay`，`hidden` 类切换显示；`retriggerSheet` 重播 `sheet` 入场动画 |
| 触屏 | `#touch`：左转 / 右转、加速 / 减速、氮气 | 仅在触屏 / 窄屏显示 |

### 12.2 CSS 变量、主题与组件

- `:root` 设计变量：`--paper #F3ECD9`、`--paper-hi #FBF7EC`、`--ink #152622`、`--ink-2 #40514A`、`--ink-3 #6E7B73`、`--vermilion #E4572E`、`--amber #F2B134`、`--pine #1D4B42`、`--hud-panel / --hud-text`、`--font-body / --font-num` 等。
- 昼夜主题：`body[data-mode="night"]` 下 HUD 面板、路段胶囊、小导航图、速度表底色、码表描边等选择器统一切换为夜蓝半透明。
- 关键动效：分数弹跳 / 抖动（`scoreUp / scoreDown`）、事件流滑入（`feedIn`）、路段横幅滑入、弹层 `sheet` 入场、分数卡切角 `clip-path`、滞留警告脉冲描边（`wwPulse`）、分数卡与按钮悬浮。
- 组件：分段按钮 `.segmented / .seg-btn`、难度卡 `.diff-btn`、胶囊 `.map-pill`、图标按钮 `.icon-btn(.paper)`、圆角 `kbd` 键帽、切角纸张面板 `.sheet`（含 `::before` 纸纹与右上切角）、奖牌 `.br-medal`、天色胶囊 `.br-chip`、分享海报预览、常用按钮 `.btn-primary / .btn-ghost / .btn-text`。

### 12.3 响应式断点

| 媒体查询 | 主要调整 |
| --- | --- |
| `max-height: 800px` 且 `min-width: 761px` | 压缩主菜单与通行券纵向间距 |
| `max-width: 1100px` 且 `min-width: 761px` | 通行券变窄、隐藏积分卡规则小字 |
| `max-width: 900px` 且 `min-width: 761px` | 隐藏引导文案与页脚说明；路段胶囊居中方式调整；路线图标签缩短 |
| `max-width: 760px` | 手机竖屏：主菜单纵向滚动；HUD 收紧（隐藏读数与氮气标签）；操作按钮 36px；小导航图 124px 宽并下移到按钮下方；滞留警告移到左下角触控键上方；码表 122px 并上移让出触控区；`#touch` 显示 58px 触控键；弹层全宽并可滚动；排行榜行隐藏用时 / 能量球列；分享面板海报与文案纵向排列；路线图纵向堆叠 |
| `max-width: 380px` | 进一步缩小路段胶囊、码表与触控按钮 |
| `prefers-reduced-motion: reduce` | 动画与过渡时长压缩至 0.01ms |

### 12.4 键盘分发优先级

```text
onKeyDown(e)
  ├ preventDefault（方向 / 空格 / Enter）→ Sound.unlock() → keys[code] = true
  ├ handleExitKey(e)             （退出界面打开时）
  ├ handleBoardKey(e)            （本地排行榜打开时）
  ├ handleShareKey(e)            （分享面板打开时）
  ├ handleRouteMapKey(e)         （路线图打开时）
  ├ e.repeat → return
  ├ KeyM → 菜单 / 暂停 / 骑行（先暂停）打开路线图
  ├ KeyQ → 菜单 / 暂停 / 结算打开退出界面
  └ Enter / Escape / KeyP → 开始 / 恢复 / 暂停 / 返回主菜单
```

多个弹层互斥：`openExitScreen` 会先关闭排行榜 / 分享；`openBoardModal` 会先关闭分享；路线图通过 `mapState.open` 独立判断并在打开时先暂停。

### 12.5 站点图标

`favicon.ico` 由 Canvas 程序化绘制后打包为 PNG-in-ICO（16、32、48、256 四个条目）：圆角方形徽标内为青蓝天空与暖阳、两层青山、红棕路肩 + 米白边线 + 双黄线的透视公路与戴白色头盔的走红车身小骑手，外圈深墨绿描边；16 / 32 使用加粗简化版（更粗的标线、更大的太阳与骑手、更少的山脊折点）保证小尺寸清晰。`<head>` 中以 `<link rel="icon" type="image/x-icon" href="./favicon.ico">` 与 `<link rel="shortcut icon" href="./favicon.ico">` 引用。

---

## 13. 测试策略与验收

游戏自身不需要 Node.js；开发期通过 **Node.js 22+ 内置 `WebSocket`** 连接本机无头 Edge（DevTools 协议：`Runtime.evaluate`、`Input.dispatchKeyEvent`、`Page.captureScreenshot`、`Page.addScriptToEvaluateOnNewDocument`、`Emulation.setDeviceMetricsOverride`）驱动并验收，测试脚本不进入仓库。

| 组 | 覆盖内容 | 判定方式 |
| --- | --- | --- |
| 加载与离线 | `file://` 直接打开无异常、零外部请求、初始菜单、`window.__cangling` 与子接口就绪 | 页面异常 / 控制台错误收集为空 |
| 导航与难度 | 三档难度车流数量（对向 3 / 5 / 7，同向 2 / 3 / 5）、车道位置（对向 −0.705、同向 0.555–0.66、能量球 [0.45, 0.87]） | 读取 `cars / sameCars / boxes` |
| 驾驶与惩罚 | 加速 / 减速 / 氮气；路缘 −10、离开道路 −20（森林）、对向车道 −20（每次进入一次并重新武装）、同向车 −20、对向来车 −30 | 分数、`counts` 增量 |
| 危险路段与超时 | 悬崖栈道 / 云脊大桥 / 鹰嘴陡坡 / 回音崖壁冲出道路立即 `fall_cliff / fall_bridge`；森林出界警告倒计时后 `offroad_timeout`；对向车道 5 秒 `wrongway` 及返回清零；结算标题文案 | `finishReason`、`#over-kicker`、HUD 警告状态 |
| 事故翻滚 | 追尾 / 对撞后 `tumbleT > 0 && tumbleDur ≈ 0.95 / 1.15`，时间序列截图显示腾空旋转、落地回正与尘土，结束后复位为 0 | `state` 采样 + 时间序列截图 |
| 能量球 | 低于 60 km/h 碰到消散（`counts.box = 0`、不加分）；≥60 km/h 撞击得分 `100 + round(speed − 60)`；60 秒内最多 2 颗、最小间隔 25 秒、生成避让、只在本侧车道 | `orbInfo() / advanceOrbClock()` + 实际碰撞采样 |
| 赛道加倍 | `TOTAL_SEGS = 1708`、`TRACK_LEN = 341600`、`ROUTE_KM ≈ 3.95`、六段路段数翻倍；路线图统计 3.95 km / 66 秒；导航图、海报里程动态更新；各区段传送截图正常 | 常量读取、路线图 DOM、截图 |
| 视觉细节 | 转向灯状态（按下 → 对应侧；松开约 0.42 秒后复位）、刹车灯、加速尾焰、氮气尾焰、云脊大桥第一座桥塔横幅（第二座塔无横幅） | 状态读取 + 局部放大截图 |
| 渲染稳定性 | 120 Hz 伪时钟下渲染位置逐帧匀速；弯道横向偏移跨段连续（7231 个采样 0 次回跳）；路段显隐无二次翻转 | `traceRoad` 采样数据分析 |
| 路线图 | `M` 打开 / 关闭、路段高亮、难度规划刷新、暂停来源显示「当前位置」 | DOM 与 `map.state` |
| 分享 | 海报 PNG Blob（约 0.38–0.4 MB、`720×1000`）、模拟 `navigator.share` 收到含 `files` 的负载、无 Web Share 时降级为复制文案、复制文案 / 链接 Toast、`Esc` 关闭 | mock + 状态读取 |
| 排行与退出 | 空榜 / 注入记录 / 跨刷新持久化、分页切换、两步清空、退出界面（菜单 / 暂停 / 结算）文案与「本局」高亮、`tryClosePage` 提示 | DOM 与 `board / exitUI.state` |
| 布局 | 1440×900、1280×720、手机 390×844（含 HUD 元素矩形无重叠、无横向溢出） | 截图 + `getBoundingClientRect` 计算 |

---

## 14. 已知约束与后续演进方向

### 14.1 现状约束

- 所有图形与音频都由主线程每帧实时绘制 / 合成；在低端移动设备或软件光栅化环境下帧率会下降（渲染插值保证慢帧仍平滑，但步进上限 6 步 / 帧会在极低帧率下略微放慢游戏时间）。
- 伪 3D 渲染只能表达横向偏移与坡度，无法真正表达车体俯仰；事故翻滚以屏幕平面内的整圈翻转来呈现。
- 追踪「当前位置」、排行榜、设置均保存在本机 `localStorage`，不跨设备同步；`file://` 下部分浏览器禁用 `localStorage` 时自动降级为不持久化。
- 窗口关闭只能通过 `window.close()` 尝试，普通标签页会被浏览器拦截，因此退出界面提供手动关闭提示。
- 系统分享依赖 `navigator.share`（桌面 Chrome / Edge / Safari 与移动浏览器支持度不一），不支持时自动降级为复制文案。

### 14.2 演进方向

- 将单文件拆分为与源码一一对应的开发文件 + 零依赖合并脚本（类似同级 `shooting` 项目的 `src/` + `tools/build.mjs`）。
- 引入可提交的零依赖端到端测试文件（`tests/`），覆盖第 13 节的验证项。
- 增加更多路段类型（隧道、发卡观景台）与动态天气（雨 / 雾），并让坡道对车速产生真实的加减速影响。
- 支持手柄输入与震动反馈；为视障用户补充 Web Audio 提示音的可选开关。
