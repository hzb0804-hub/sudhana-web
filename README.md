# 善才童子参访记（独立网站版 · 存档层原型）

塞尔达式俯视角像素游戏：操纵善才童子在六道世界行走，依《华严经·入法界品》
五十三参次第参访善知识，领受法门与咒语，净化烦恼、助人了愿，终至普贤行愿。

本项目是 Muse 空间《善才童子参访记》导出 HTML 的独立部署版，**零依赖 Node**
（只用原生 `http`），一个 `server.js` 只供静态页，端口读 `process.env.PORT`。
与空间版的差别只在**存档层**（外加两处用户定的美术修正：人物去描边、建筑
屋顶连贯化），玩法、剧情文本、其余美术一字未动。

> 当前定位是「存档层原型」：底本取自空间版 2026-12-29 的导出文件。空间版
> 内容定稿后，重新导出最终版 HTML 替换 `public/index.html`，再按下方
> 《存档层改动清单》把存档层重贴一遍即可。

## 存档（本版的核心改动）

- **直接存档**：笔记本「存档」页的三个帖位存进浏览器 `localStorage`
  （键 `sudhana-slot-1/2/3`），关页重开仍在。
- **自动存档**：参访完成、支线完成、拾取物品、昼夜更替时自动把当前状态
  写进自动档（键 `sudhana-auto`，防抖 800ms；关页/切后台时再补存一次）。
  开始画面检测到自动档时显示「继续行程」（点即读回续玩）与「重新开始」
  （两步确认才舍弃旧档）。
- **备份保留**：原导出存档文件／存档码导入导出原样保留，作备份与换设备之用。
- **容错**：`localStorage` 不可用（隐私模式等）或数据损坏时静默降级回
  页内暂存帖位，并给玩家一句提示，绝不报错卡死。

## 存档层改动清单（换底本时按此重贴）

底本函数全部复用，只在其外围增改。键名：`sudhana-slot-1`、`sudhana-slot-2`、
`sudhana-slot-3`、`sudhana-auto`（常量 `LS_SLOT_KEYS`、`LS_AUTO_KEY`）。

1. **存档节头部**（原 `var saveSlots = [null, null, null];` 处）：新增
   `lsOK`/`lsWarned` 状态与 `lsFail()`、`lsRead(key)`、`lsWrite(key, d)`、
   `lsClear(key)` 四个封装（内部走 `parseSaveText` 校验、异常一律吞掉并
   经 `lsFail` 降级提示一次）；`saveSlots` 改为从三个 slot 键初始化；
   新增 `persistSlot(i)`（按 `saveSlots[i]` 有无写/删对应键）。
2. **自动存档**（同处新增）：`autoSaveNow()`（`gameStarted` 时把
   `collectSave()` 写自动档）、`queueAutoSave()`（800ms 防抖）、
   `autoSaveTimer`、`lastPickupSig` 两个变量。
3. **`renderSavePage()`**：三处帖位变更（覆盖存入、删帖、空帖存入）在改
   `saveSlots[i]` 后各加一行 `persistSlot(i);`；空帖说明与「存档帖」说明
   改为直接存档口径（`lsOK` 为假时仍用旧文案）。
4. **开始画面**：`#startBtn` 后加 `#continueBtn`、`#restartBtn`、
   `#autoInfo` 三个元素（默认隐藏）；开始卡里存档说明句改为直接存档口径；
   `#startBtn` 监听之后新增一段初始化——`lsRead(LS_AUTO_KEY)` 有档则隐藏
   启程按钮、显示继续/重新开始与上次行程摘要；继续按钮走
   `applySave(lsRead(...))`，失败则清档回退；重新开始两步确认后
   `lsClear(LS_AUTO_KEY)`；另注册 `pagehide` 与 `visibilitychange(hidden)`
   时 `autoSaveNow()` 补存。
5. **触发钩子**（各一行 `queueAutoSave();`）：`completeVisit()` 的
   `renderObjective()` 后；`completeSideQuest()` 末尾；昼夜更替
   `dayTime >= 1` 分支内；`update()` 拾取段之后加一段「拾取签名」
   （`pickups` 已拾数 + `patches` 未就绪数×1000，与 `lastPickupSig`
   比对，变化即排队存档）。

另两处美术修正（非存档层，换底本时视空间版是否已同步决定是否重贴）：

- **去描边**：删 `outlineVersion()` 函数及其注释，`drawChar()` 改为只
  `ctx.drawImage(shown, ...)`。
- **屋顶连贯化**：`drawBuilding()` 寺庙分支重写为坡面＋正脊（鸱吻、宝珠）
  ＋上檐＋斗拱衔接带＋下檐＋椽头；民居/楼阁分支坡身延长落到檐口、加山墙
  封边与椽头、楼阁阁顶下加短颈。茅庵分支核查过本就逐层相接，未动。

## 文件结构

```
server.js            零依赖静态服务器（端口读 process.env.PORT）
package.json         name: sudhana-web，start: node server.js
public/
  index.html         游戏本体（空间版导出页 + 存档层 + 两处美术修正）
test/
  check-syntax.js        提取内嵌脚本过 node --check
  test-server.js         拉起服务器验首页 200、含标题、404 路径
  test-save-roundtrip.js 桩 DOM + 内存 localStorage 实跑存档往返（12 项断言）
DEPLOY.md            部署说明（GitHub + Render）
```

## 本地运行

```bash
node server.js            # 默认 http://localhost:3000
PORT=8080 node server.js  # 或指定端口
npm test                  # 三项自动检查
```

作者落款：鷺白秋（古典游戏复原系列）。
