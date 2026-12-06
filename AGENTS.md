# AGENTS.md

给在这个仓库里工作的编码 agent 的操作手册。

**这个仓库是一个纯本地的大盘看板**：React + Vite + ECharts，读 `public/data.json` 渲染 A 股市场情绪与流动性。

| 目标 | 命令 |
|---|---|
| 跑起来 | `cd market-dashboard && npm start` → http://127.0.0.1:5183 |
| 端口被占 | `PORT=5190 npm start` |
| 只做类型检查 | `cd market-dashboard && npm run typecheck` |
| 校验大盘数据 | `cd market-dashboard && npm run data:validate` |
| 增量更新行情 | `cd market-dashboard && npm run data:refresh` |
| 写每日研判 | `cd market-dashboard && npm run review:note -- --judgment "…"` |

**唯一硬前置是 Node**（`^20.19.0 || >=22.12.0`，见 `.nvmrc`）。看板本身**不需要 Python、不需要联网** ——
`public/data.json` 随仓库提交，开箱即有行情数据。只有想抓**新**数据时才需要 Python + akshare（见 §5）。

---

## 0. 项目现状（改之前先读）

> ### ✅ 持仓看板已于 2026-12-06 整体移除
>
> 用户明确要求删除「我的持仓」看板，以下内容**全部已删**，不要凭记忆去找：
>
> - 源码：`src/holdings.ts`、`src/holdingsHistory.ts`、6 个 `Holdings*.tsx` 组件（Board / Table /
>   Summary / StructureChart / PnlChart / PnlTrendChart）、全部 `.holdings-*` CSS
> - 脚本：`scripts/export_holdings.py`、`record_holdings_snapshot.py`、`reconcile_broker.py`
> - 命令：`npm run holdings:export`、`npm run holdings:snapshot`
> - 接口：`GET /api/holdings`（`server/apiCore.ts` 里那 200 行也一并删了）
> - 数据（**本地文件，从未入库**）：`holdings.md`、`public/holdings.json`、
>   `public/holdings-history.json`、`public/realized-trades.json`、`public/buys.json`、`public/cash.json`
> - 模板：`holdings.example.md`
>
> 现在顶部没有 tab 切换，只有「大盘趋势」一个视图。
> 恢复源码：`git log --all -- market-dashboard/src/holdings.ts` 能找到删前的提交。
> 恢复数据：删除当天在 `~/holdings-backup-20261206/` 留了备份（用户确认无误后可自行删除）。

---

## 1. 仓库结构：能动什么，别动什么

```
.
├── .gitignore               ← 忽略规则（校准日志、构建产物、临时图表）
├── AGENTS.md                ← 本文件
├── README.md
├── market-dashboard/        ← 看板本体（React + Vite + ECharts）。改东西基本都在这里
├── calibration-log.md       ← 行情判断的校准日志。**本地文件，不入库**
├── 2026-09-15-A股前瞻报告.md
├── research-2026-09-14-market-facts.md
├── m1-m2-*.html / .js / update_m1m2.py
└── glh_live.py              ← 拉格隆汇快讯的小脚本
```

- **用户说「跑看板」「加个功能」→ 只动 `market-dashboard/`。**
- `calibration-log.md`（本地、不入库）、研究报告、`glh_live.py`、`m1-m2-*` 是**行情分析产物**，与看板无关。用户没点名就不要改。

`market-dashboard/` 内部：

| 路径 | 作用 |
|---|---|
| `src/App.tsx` | 外壳：加载 /data.json、30s 轮询版本号自动重载、Toast、状态页 |
| `src/components/Dashboard.tsx` | 大盘看板装配（实时面板 + 每日复盘卡 + 摘要卡 + 5 图 + 分时） |
| `src/components/DailyReviewCard.tsx` | **通栏每日复盘卡**（摘要卡区第一张）：三态档位 + 判定依据 + 成交额/宽度/杠杆三组证据 + 三条企稳条件 + 观察线 + 研判行 |
| `src/trend.ts` | 沪深300 × MA20/MA60 三态判定，复盘卡与图 1 共用 |
| `src/review.ts` | 复盘卡**骨架**：阈值与观察线一律从 `data.json` 现算，不做判断 |
| `src/api.ts` | 大盘数据取数与 normalize，以及 `fetchReviewNotes()` |
| `src/stats.ts` | 历史分位（百分位 + P20/P50/P80） |
| `src/format.ts` | 金额/百分比格式化 |
| `src/chartTheme.ts` | 图表配色与分位灰带 |
| `plugin/localApi.ts` | Vite 插件：把 `server/apiCore.ts` 挂到 dev/preview |
| `server/apiCore.ts` | 本地接口核心：`/api/spot`、`/api/news`、`/api/data-version` |
| `scripts/export_data.py` | 大盘日频数据导出（含逐日缓存）→ `public/data.json` |
| `scripts/validate_data.py` | 数据校验（`npm run data:validate`） |
| `scripts/append_review_note.py` | 写每日研判 → `public/review-notes.json`（`npm run review:note`） |
| `scripts/refresh.sh` / `setup-data-env.sh` | 找解释器 / 建 venv |
| `public/data.json` | 大盘日频数据（**随仓库提交**，250 行） |
| `public/review-notes.json` | 每日研判文字（随仓库提交，**只允许谈指数与市场**） |

---

## 2. 任务：让看板跑起来

### A1. 检查前置

```bash
node -v && npm -v
```

要求 `^20.19.0 || >=22.12.0`（Vite 8 的硬要求）。不满足时：

- 有 nvm：`nvm install && nvm use`（`.nvmrc` 已写 22.12.0）
- 无 nvm：引导装 Node 22 LTS（https://nodejs.org），**不要**用系统包管理器装过老的版本

`npm start` 自己会再校验一次 Node 版本，不满足会直接报错并给出可操作提示（不是栈回溯）。

### A2. 启动

```bash
cd market-dashboard
npm start
```

`scripts/start.sh` 依次做四件事，**不需要你手动分步**：

1. 校验 Node 版本；
2. `node_modules` 不存在就 `npm ci`（按 `package-lock.json` 精确还原，首次约 20–60 秒）；
3. 确认 `public/data.json` 存在（缺失会给生成命令）；
4. 起 vite dev server，绑 `127.0.0.1`，端口 **5183**（`strictPort`，被占会直接失败而不是静默换端口）。

长驻进程要用**后台任务**跑，不要让它阻塞你的回合。

### A3. 自己验收，别只看日志说「成功了」

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:5183/                # 期望 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:5183/data.json       # 期望 200
curl -s --max-time 20 http://127.0.0.1:5183/api/spot | head -c 120             # 期望 JSON
cd market-dashboard && npm run typecheck && npm run build                       # 都要过
```

有条件用无头浏览器时，再确认渲染结果（这是真正能证明「跑起来了」的检查）：

- **通栏每日复盘卡**：三态档位 + 成交额/宽度/杠杆三组证据 + 三条企稳条件进度 + 观察线；
  最后一行「研判」取自 `public/review-notes.json`，**只有 `as_of` 等于复盘日才显示**，
  否则显示「未写入」——这是预期状态，不是故障
- **4 张摘要卡**（顺序固定：成交额 → 杠杆率 → 两融 → 10Y 美债，都带 `NN% 分位` 角标；
  杠杆率与两融**必须相邻**，同一分子的两种读法）
- **5 张图**（图 1 沪深300 趋势图通栏：收盘 + MA20/MA60，站上/跌破以浅红/浅绿分段，
  右轴为创 20 日新高/新低家数；图 4/图 5 带分位灰带。图 6「跨市场科技情绪」已于 2026-12-06 移除）
- **8 张实时报价卡**（A50 / KOSPI / NQ / 恒生科技；黄金 / 白银 / WTI / **50ETF 期权 QVIX**）
- **盘中分时两张图**（沪深300 / 科创50，走 `/api/intraday`，交易时段 5 秒刷新）
- 底部固定指数条 5 个指数；右侧**折叠快讯坞**
- 控制台**无未捕获异常**

用 Chrome 无头 + CDP 自查时，**测试完把 Chrome 实例和端口进程杀掉**，别留在后台。

### A4. 故障对照表

| 现象 | 原因 | 处理 |
|---|---|---|
| `✗ Node 版本过低` | Node < 20.19 或 22.12 | `nvm use`；`node -v` 复核 |
| `Error: Port 5183 is already in use` | 端口被占 | `PORT=5190 npm start`；或 `lsof -ti :5183` 找进程杀掉（vite 会 fork，可能不止一个 PID） |
| `✗ 缺少 public/data.json` | 数据文件没拿到 | `npm run data:refresh -- --offline`（用仓库缓存离线重建）；或 `npm run data:setup && npm run data:refresh` |
| 页面能开，但「实时行情」显示「实时接口不可用」 | 不是用 dev / preview 打开的（静态托管没有 Node 服务端） | 用 `npm start` 或 `npm run preview`；静态托管下这是**预期降级**，不是 bug |
| `npm ci` 失败（网络） | 装依赖要联网 | 换网络 / 配镜像；不要退回 `npm install`（会破坏 lock 一致性） |

---

## 3. 硬约束（别踩的坑）

- **不要手改 `public/data.json`**，它是 `export_data.py` 的生成物；也不要手改 `public/review-notes.json`
  （走 `npm run review:note`，脚本会校验并复算数字）。
- **不要为了让脚本通过而伪造数字**（比如把 null 填成 0、把异常值改成"合理值"）。校验就是用来抓这类问题的。
- **不要动 `market-dashboard/dist/`**：它在 `.gitignore` 里，是构建产物。
- **改完跑 `npm run typecheck`**（`npm run build` 已包含）。`tsconfig` 开了 `strict` + `noUnusedLocals`。
- **不要自动 git commit / push**，除非用户明确要求。
- **`calibration-log.md` 是本地文件、不入库**；也不要把其中的真实金额抄进任何会入库的文件
  （`AGENTS.md`、`README.md`、`review-notes.json`…）。写复盘/研判时用**指数与市场口径**，不要写账户金额。

---

## 4. 关键实现注意点

| 位置 | 注意 |
|---|---|
| `src/format.ts` | **金额（元）一律精确到分**，走 `fmtYuan` / `fmtSignedYuan`。`亿元`（成交额/两融/流通市值）与图表刻度不适用 |
| `src/stats.ts` | 历史分位窗口取尾部 250 个**非 null** 值，样本 < 20 返回 `null`（小样本分位数是噪音）。分位带走 `chartTheme.percentileBand()`，用 `markArea`/`markLine` |
| `src/components/SummaryCards.tsx` | 四张卡**顺序固定：成交额 → 杠杆率 → 两融 → 10Y 美债**。①「最新交易日」已删（与小字重复）——不要加回来；② 科创50 已删（底部条已有）——**加任何卡前先确认底部条 / 实时面板 / 图里没有同一个读数**；③ 原「通栏趋势状态卡」已删，内容并入 `DailyReviewCard`——**别再往这里加趋势读数**。杠杆率与两融**必须相邻**（同一分子：绝对规模 vs 相对拥挤度，实测分位相反）。杠杆率的分子分母必须取**同一行**（跨日取会算出不存在的比率） |
| `src/review.ts` + `DailyReviewCard.tsx` | 复盘卡骨架**一律现算**：阈值不写死（MA20 用当日算出的均线值，量能门槛用成交额尾部样本的 **P20，每天随窗口滚动重算**），观察线用**近 20 个有效收盘（不含复盘日）的最低点**这种可复现规则。**不要**硬编码某个手工挑的点位（如「11-03 收盘 4008.87」）——那不是统计量，隔天说不清来源。研判行的 `as_of === 复盘日` 检查**留在渲染层**，`append_review_note.py` 的 `review_anchor` 必须与之逐字一致，否则研判写进文件也永不显示、且不报错 |
| `scripts/export_data.py` | **日K来源的列（`star50` / `hs300` / 宽度）必须过 `kline_ok()`**：盘中刷新会拿到没走完的当日 K 线（实测 09:32 把 1623.06 写成当日值，真实收盘 1606.29）。当日不到 `KLINE_FINAL_MINUTES`（15:05）就置 `null`，与两融同一约定。新增日K来源的列时**照做**。**指数序列还必须过 `clean_index()`**：上游会把最新一根的收盘写成 `0`（实测 2026-09-23 的 KOSPI 列，OHLC 与成交量都正常、只有 `c="0"`；该列已随图 6 于 2026-12-06 移除，但同样的上游缺陷对科创50/沪深300 仍成立），而 `merge_series` 只跳过 `None`，`0` 会进缓存并盖掉已修好的值 —— 入缓存前必须剔除 `≤0` 与 `NaN`。KOSPI 列移除后 `KOSPI_REPAIR` 也一并删了 |
| `src/components/TrendChart.tsx` | 图 1：沪深300 收盘 + MA20/MA60，右轴创 20 日新高/新低家数；站上/跌破 MA20 用浅红/浅绿底色分段 |
| `src/components/LeverageTurnoverChart.tsx` | 图 5：杠杆率（融资余额/流通市值）与换手率（成交额/流通市值），灰色带 = 换手率近 250 日 P20~P80 |

---

## 5. 可选：让「历史行情（日频）」能更新

**只有想抓新数据时才需要这一步。** 看板本身不需要。

```bash
cd market-dashboard
npm run data:setup      # 一次性：建 .venv-data/ 并装 akshare
npm run data:refresh    # 增量更新（联网，只抓缓存里没有的日期）
npm run data:validate   # 校验结果
```

- `scripts/refresh.sh` 按 `$DASH_PY` → `scripts/.python-path` → `./.venv-data` → `$SKILLS/akshare-data/.venv` → `python3` 的顺序找解释器（后两个是本机路径，新机器上通常不存在，会落到 `python3`）。
- 没有 akshare 时给的是可操作提示（装环境 / 改用 `--offline`），不是栈回溯。
- 完全离线重建：`npm run data:refresh -- --offline`（用仓库里的 `scripts/.turnover_cache.json` 与 `.series_cache.json`）。
- 数据是**增量**的：每天跑一次通常只抓 1 天，2–4 秒。跑完页面 ≤30 秒自动加载新数据。

> 仓库**没有任何 CI / 部署配置**（没有 Actions、没有 Pages 设置），看板只在本地 `npm start` 跑。
> 不要凭空新增 CI、Actions 或部署流水线——用户没要求就不加。
> 同理也不要新增桌面版 / Electron / 打包相关的东西：曾有过 `electron/` + `electron-builder.yml`
> + `desktop:pack`（macOS dmg），已整体删除（依赖树里也清掉了 electron 与 esbuild），
> 现在**纯 Web 项目**。

---

## 6. 每日收盘流程（agent 定时任务跑的那条链）

看板上一切「每天自己变」的东西都挂在这条链上。**人手工跑 `npm run data:refresh` 只走到第 2 步**，
研判那一格留空是设计如此 —— 主观结论只由定时任务里的 agent 写，脚本永远不生成它。

```
16:00 触发（当日 K 线 15:05 后才定稿）：
  npm run data:refresh        → public/data.json（当日 K 线过 kline_ok() 才落值）
  npm run data:validate       → 不通过就停在这里，不写研判
  python3 scripts/append_review_note.py --judgment "…"   → public/review-notes.json
                                （等价写法：npm run review:note -- --judgment "…"）
```

第 3 步的硬要求（脚本会拦，但知道规则比被拦有用）：

- **一句话，≤80 字，必须绑数字**。`收盘 4059.11 还差 MA20 的 0.77%…` 合格；
  「情绪偏弱」「风险较大」这种形容词结案不合格 —— 校验里那条「必须含数字」就是为挡它。
- 数字必须来自**同一次 `data:validate` 通过后的 `data.json`**，不许凭印象写，也不许从
  前一天的研判里抄。`refs` 由脚本复算，作者改不了读数。
- **只谈指数与市场**。这个文件**随仓库提交**，所以账户口径的词（份额 / 成本 / 浮亏 / 已实现 /
  盈亏 / 账户 / 现金 / 持仓 / 总市值）以及「数字 + 元」的金额一律拒写。
- 数据抓取或校验失败时**不写研判**，并在会话开头声明缺口。缺了就空着，空着比错着好。

### 定时任务

调度用 Qoder 内置自动化（**不要** launchd / crontab）。现成的那条叫
**「收盘数据更新与A股复盘（工作日16点）」**，cron `0 16 * * 1-5`（Asia/Shanghai）、
`cwd=/Users/xuean/Projects/thinking-ss`，提示词就存在任务里 —— **改流程改任务里的提示词，
本节只记口径，不复制提示词**（两份副本必然漂移）。

> ⚠️ 该任务 2026-11-06 起被 **failureCircuit 自动停用**（连续 3 次 `session-failed`，
> 每次 2 秒即挂 —— 是会话起不来，不是提示词写错）。重启用前先确认根因，否则会立刻再被熔断。

---

## 7. 参考

- `market-dashboard/README.md` —— 看板的完整设计与口径说明（数据来源、字段含义、图表读法、边界）。改看板前先读它。
- `calibration-log.md`（本地、不入库）—— 行情判断的原始校准记录；提炼层在 skill 仓库。
