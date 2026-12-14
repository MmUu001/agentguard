# AgentGuard 周指标记录（G1 数据底账）

> 采集节奏：每周一。数据源全部公开 API + 两个仅 owner 可见的后台（GitHub Traffic / Hashnode views）。
> 去噪规则（方案 6.2）：发布日 24h 内下载量剔除；多包同日同峰 = 镜像同步；只把「连续 3 天以上、每天 ≥3 次」算自然流量。

## G1 判定线（2026-12-28 评估，AG 主攻版口径）

| 指标 | 目标 |
|---|---|
| GitHub unique visitors | ≥ 400 / 月 |
| stars | ≥ 20（单仓库） |
| 外部 issue / 讨论 | ≥ 3 |
| npm 去噪周下载 | ≥ 60 |

## 周表

| 日期 | npm 本周非零日 | npm 去噪周下载 | stars | forks | issues | Traffic unique | 文章 views（HN/掘金/Hashnode） | 备注 |
|---|---|---|---|---|---|---|---|---|
| 2026-11-26 | 11-19~22 发布期尖峰；11-24 发布日 186；11-25 后待进 API | — | 1 | 0 | 0 | 待采 | dev.to: reactions 0 / comments 1（已回复）；Hashnode: 1 view；掘金: 0 | 基线 |
| 2026-12-01 | 11-25=22 / 11-26=15 / 11-27=14 / 11-28=7 / 11-29=24（文章发布后连续 5 天非零，满足「连续 3 天 ≥3」去噪规则 → 真实自然流量信号确认）；11-24=186 为发布日尖峰已剔 | 82（11-25~29，已过 G1 线 60，待观察持续性） | 1 | 0 | 0 | 待采 | dev.to: reactions 0 / comments 2（1 外部 + 1 作者回复）；Hashnode: 1 view（11-26 读数）；掘金: 0 | W1；**拐点信号出现**——文章→安装转化通道在工作；12-01 发 0.2.1（mcpName，Registry 前置），latest 已切 |
| 2026-12-08 | 12-02=19 / 12-03=8 / 12-04=23 / 12-05=19 / 12-06=2（12-07/08 未进 API，约 2 天延迟）；12-01=190 为 0.2.1 发布日尖峰已剔 | 71（12-02~06 已知合计，连续第二周 ≥60） | 1 | 0 | 0 | 待采 | dev.to: reactions 0 / comments 2（无新增第三方）；Hashnode: 待你读；掘金: 0 | W2；**连续两周过 G1 线**；12-06=2 为周六低谷属正常波动 |
| 2026-12-14 | 12-08=10 / 12-09=5 / 12-10=18 / 12-11=7 / 12-12=12（12-13/14 未进 API，约 2 天延迟） | 52（已知 5 天；折合周约 ~73，仍在线上方但趋势下行：82→71→52） | 1 | 0 | 0 | 待采 | dev.to 本次查询网络失败；Hashnode 待你读；掘金 首篇 0 阅读 | W3；**Pages 上线（12-14）**，G2 入口从 0 变可用；站点六路径全 200 + 浏览器零 4xx；releases 仍 0 |
| 2026-12-15 | | | | | | | | W3 |
| 2026-12-22 | | | | | | | | W4 |
| 2026-12-28 | | | | | | | | **G1 判定日** |

## 采集命令备忘（我这边跑的）

```powershell
# npm 逐日
Invoke-RestMethod "https://api.npmjs.org/downloads/range/last-week/@leeruu%2Fagentguard"
# GitHub 信任指标
Invoke-RestMethod "https://api.github.com/repos/MmUu001/agentguard" -Headers @{ "User-Agent" = "meta" }
# dev.to 互动（views 不公开）
Invoke-RestMethod "https://dev.to/api/articles/mmuu001/the-mcp-stdio-disclosure-wont-get-patched-i-built-a-local-guard-for-the-layer-it-named-52b6"
```

你的事（每次 1 分钟）：GitHub repo → Insights → Traffic 截图；Hashnode → Dashboard → Analytics 的 views 数字。

## 判定规则速查（方案 6.3）

- G1 曝光够、安装少 → 改首屏/GIF，**不改功能**
- G1 曝光不够 → 换渠道，不写代码
- 连续两轮（8 周）不达标 → 停止市场投入，转维护态
