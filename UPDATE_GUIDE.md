# 📋 数据更新指南

每次比赛后按这份指南更新，全程不需要写代码。

---

## 更新频率建议

| 时机 | 更新内容 |
|------|----------|
| 每天早上 | 赔率数据（`pct` 和 `chg` 字段） |
| 比赛结束后 | 对应小组积分、淘汰赛对阵 |
| 有重大新闻时 | 球队情报（伤病、阵容变化） |
| 有赔率异动时 | 交易信号 |

---

## 第一步：找到数据位置

用文本编辑器（VS Code / 记事本）打开 `index.html`，按 `Ctrl+F`（Mac 用 `Cmd+F`）搜索要修改的内容。

---

## 更新赔率（最常用）

搜索 `const TEAMS`，找到这段：

```js
const TEAMS = [
  { name:'西班牙', flag:'🇪🇸', pct:16.0, chg:'+0.3', sig:'hold', color:'#5b9cf6', conf:'欧洲' },
  { name:'法国',   flag:'🇫🇷', pct:16.0, chg:'+1.8', sig:'buy',  color:'#39e07a', conf:'欧洲' },
  ...
]
```

修改以下字段：
- `pct` — 当前赔率百分比（从 Polymarket 复制）
- `chg` — 24小时变化（正数写 `+1.2`，负数写 `-0.8`）
- `sig` — 信号：`buy`（买入）/ `sell`（卖出）/ `hold`（持有）

---

## 更新小组赛结果

搜索 `const GROUPS`，修改对应小组的 `pct`（出线概率）：

```js
{ id:'A', teams:[
  { name:'墨西哥', flag:'🇲🇽', pct:56 },  // ← 修改这里
  { name:'韩国',   flag:'🇰🇷', pct:22 },
  ...
]}
```

---

## 更新淘汰赛对阵

搜索 `const BRACKET`，进入淘汰赛阶段后更新实际晋级球队：

```js
// 八强
qf: [
  { home:{f:'🇪🇸',n:'西班牙'}, away:{f:'🇦🇷',n:'阿根廷'}, odds:[52,24,24], hot:true },
  ...
]

// 半决赛
sf: [
  { home:{f:'🇪🇸',n:'西班牙'}, away:{f:'🇫🇷',n:'法国'}, odds:[51,23,26], hot:true },
  ...
]

// 预测冠军
champion: { f:'🇪🇸', n:'西班牙', pct:16 }
```

---

## 更新新闻资讯

搜索 `const FEED`，在最前面插入新条目：

```js
const FEED = [
  // ← 在这里插入最新新闻
  { src:'ESPN', cat:'伤病', title:'你的新闻标题', time:'1小时前', url:'https://链接' },
  
  // 旧的条目保持不变...
]
```

`cat` 可选值：`伤病` / `战术` / `赔率` / `情报` / `场外` / `数据` / `官方`

---

## 更新球队情报

搜索 `const INTEL`，找到对应球队修改 `news` 字段：

```js
'西班牙': {
  ...
  injury: '无重大伤病',        // ← 伤病情况
  news: '最新的场外动态...',   // ← 这里写最新情报
}
```

---

## 第二步：推送到 GitHub

修改完保存后，有两种方式上传：

### 方式一：网页直接编辑（最简单）

1. 打开你的 GitHub 仓库页面
2. 点击 `index.html` 文件
3. 点击右上角铅笔图标（Edit）
4. 直接在网页上修改
5. 点击 `Commit changes`

### 方式二：用 GitHub Desktop（推荐）

1. 下载 [GitHub Desktop](https://desktop.github.com/)
2. Clone 你的仓库到本地
3. 用文本编辑器修改 `index.html`
4. 在 GitHub Desktop 里点 `Commit` → `Push`

---

## 推送后多久生效？

GitHub Pages 约 **1-2 分钟**后自动更新，刷新网页即可看到。

---

## 常见问题

**Q: 修改后网站没变化？**
A: 等 2 分钟，然后按 `Ctrl+Shift+R` 强制刷新浏览器缓存。

**Q: 不确定 Polymarket 最新数据在哪里？**
A: 访问 [polymarket.com/event/world-cup-winner](https://polymarket.com/event/world-cup-winner)，各球队的百分比就是 `pct` 值。

**Q: `chg` 字段怎么算？**
A: 今天的 `pct` 减去昨天的 `pct`，正数加 `+` 号。比如从 14.2% 涨到 16.0%，就写 `+1.8`。
