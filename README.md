# ⚽ WC2026 Monitor

**2026 FIFA 世界杯实时追踪 · Polymarket 赔率 · AI 赛事分析**

[🌐 Live Site](https://yourusername.github.io/wc2026-monitor) · [📊 Polymarket](https://polymarket.com/event/world-cup-winner) · [🐦 Twitter](https://twitter.com/yourhandle)

---

## 功能

- 🏆 **48支球队夺冠赔率** — Polymarket 实时概率 + 24h涨跌 + 买卖信号
- 🗺 **淘汰赛对阵图** — 基于市场赔率的预测路径
- 🗂 **12组小组赛** — 各组出线概率
- 🕵️ **球队情报** — 西班牙/法国/巴西等10队场外动态、伤病、能力评估
- ⚡ **交易信号** — 异常成交量、赔率漂移、大户持仓
- 🤖 **AI 赛事分析** — 每场比赛深度战术分析
- 📰 **多源资讯流** — ESPN、BBC、L'Equipe、FIFA 等汇总

## 截图模式

点击任意页面右上角「📷 截图 · 发推特」按钮，生成适合 Twitter 分享的数据卡片。

---

## 本地使用

直接下载 `index.html`，双击用浏览器打开，无需服务器。

## 如何更新数据

每次比赛结束后只需修改 `index.html` 中 `<script>` 部分的数据：

```js
// 修改球队赔率
const TEAMS = [
  { name:'西班牙', flag:'🇪🇸', pct:16.0, chg:'+0.3', ... },
  ...
]

// 修改小组赛结果
const GROUPS = [ ... ]

// 修改淘汰赛对阵
const BRACKET = { ... }
```

修改后 push 到 GitHub，网站自动更新。

---

## 部署到 GitHub Pages（5分钟）

1. Fork 或 clone 本仓库
2. `Settings` → `Pages` → Source 选 `main` 分支 → `/ (root)`
3. 保存后约 1 分钟，访问 `https://yourusername.github.io/wc2026-monitor`

可选：在 `Settings → Pages → Custom domain` 绑定自定义域名（如 `wc2026.app`）

---

## 数据来源

- 赔率数据：[Polymarket](https://polymarket.com/event/world-cup-winner)
- 赛程数据：[FIFA 官网](https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicous2026)
- 新闻资讯：ESPN、BBC Sport、L'Equipe、The Athletic

> ⚠️ 本站数据仅供参考，不构成投资建议。Polymarket 为预测市场平台。

---

## License

MIT
