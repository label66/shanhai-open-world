# 山海异兽录 · 开放世界 (Shanhai Open World)

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/label66/shanhai-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/label66/shanhai-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)


一款以《山海经》为主题的原创开放世界小游戏，为 make.fun 赏金
**"Make the best open world game"** 而作。纯 Canvas 2.5D 渲染，
**零依赖、零网络请求**，单个 HTML 文件即可离线游玩。

## 玩法

你是一名初入山海的旅人。跟随金色光柱完成主线任务链，穿越整片大陆：

1. **初入山海 · 拜访青丘** — 前往青丘神殿，与九尾狐对话
2. **收集灵珠** — 在世界各地收集 3 颗灵珠
3. **点亮昆仑天门** — 登上北境雪山，穿过云海之巅的天门
4. **唤醒金乌** — 前往东方扶桑巨树，迎接黎明
5. **自由探索** — 归墟灯塔、穷奇巢穴、桃源村……山海无垠

### 世界内容

- **6 大地标**：青丘神殿（四层宝塔+鸟居）、扶桑巨树（金乌绕树）、
  昆仑天门（符文石柱+传送光幕）、归墟灯塔（扫射光束）、
  穷奇巢穴（发光兽瞳+獠牙洞口）、桃源村（炊烟+节日灯笼）
- **6 只异兽**：九尾狐、穷奇、毕方、玄龟、夫诸、小青丘狐，
  在各自领地内游荡
- **载具**：麒麟坐骑，可召唤（F）、骑乘（E），踏水而行、速度翻倍
- **地貌**：雪山、樱花林、竹海、红枫林、河流湖泊、石桥、
  路径网络连接全部地标
- **氛围**：昼夜循环（默认黄金时刻）、夕阳光晕、云雾、花瓣与萤火虫、
  石灯笼辉光、地点抵达横幅、任务光柱与小地图导航

### 操作

| 按键 | 动作 |
|---|---|
| WASD / 方向键 | 移动 |
| Shift | 疾跑（消耗体力） |
| 空格 | 冲刺 |
| E | 骑乘 / 下马 |
| F | 召唤麒麟 |
| 鼠标点击 | 点击寻路 |
| 鼠标滚轮 | 缩放视角 |

## 运行

```bash
node main.ts          # Node 22+，然后打开 http://localhost:8080/
# 或任意静态服务器指向 game/ 目录
python3 -m http.server -d game 8080
# 或直接用浏览器打开 game/index.html
```

## 截图模式

`?shot=1` 青丘神殿黄昏 · `?shot=2` 扶桑巨树骑乘 ·
`?shot=3` 昆仑天门雪境 · `?shot=4` 归墟灯塔暮色湖畔。
截图模式会定格机位、时段与任务阶段，并隐藏操作提示。

## 结构

```
main.ts                  Node 22 静态服务器入口（零依赖）
game/index.html          游戏本体（自包含，无外部资源）
screenshots/             参赛截图（JPEG）
vendor/makefun-game.ts   make.fun kit 原样复制
LICENSE                  MIT
```

## 技术

- 纯 Canvas 2D 手写渲染：预渲染地形、深度排序、程序化绘制的
  建筑/异兽/角色、粒子系统、昼夜光影叠加
- 种子随机生成植被与地貌，每次打开世界一致
- 无图片、无字体、无 CDN —— 完全离线

---

<sub>Entered on [make.fun](https://make.fun/?ref=phone&utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
