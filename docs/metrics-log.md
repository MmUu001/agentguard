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
| 2026-12-14 | 12-08=10 / 12-09=5 / 12-10=18 / 12-11=7 / 12-12=12 | 52（已知 5 天）**但见下方「下载量可信度」一节：该指标被自动化流量主导，不代表用户** | 1 | 0 | 0 | **Unique visitors = 3 / Views = 3（14 天）；Clones 83 / Clones unique 56** | dev.to 查询网络失败；Hashnode 待读；掘金 0 阅读 | W3；**Pages 上线**（六路径 200、浏览器零 4xx）；**Traffic 首次实测：3 人**；releases 仍 0 |
| 2026-12-15 | | | | | | | | W3 |
| 2026-12-22 | | | | | | | | W4 |
| 2026-12-28 | | | | | | | | **G1 判定日** |


## 下载量可信度（2026-12-14 实测）—— 重要：该指标不能当用户信号

**现象**：三个不相干的包在同一批日期都有 5–22/天 的下载地板。

```
日期       12-06  12-07  12-08  12-09  12-10  12-11  12-12
agentguard  2  7 10  5 18  7 12      ← 有推广（4 篇文 + 目录）
release-gt 13 11  9 22 19 10 16      ← 零推广（无文章、无目录、无外链）
changeguard 7 12 20  6 11 17 14      ← 另一项目
```

**决定性对照**：`release-gate` 从未做过任何推广，却维持 9–22/天。说明这个地板来自 npm 生态的自动化下载（包扫描器 / 索引服务 / 镜像同步），与推广无关。

**旁证**：GitHub 仓库 14 天只有 **3 个 unique visitor**（clones 83 次来自 CI 与爬虫）。3 个人访问 vs 每周 70+ 下载，二者不可能相容。

**结论**：
1. 「npm 去噪周下载 ≥60」作为 G1 判据 **失效**——它测的是扫描器，不是用户
2. 此前 W1「拐点信号确认」的判断**作废**（那是把扫描噪声当成了转化证据）
3. 唯一可信的人类信号：**GitHub unique visitors = 3 / 14 天**

**后续口径**：以「stars 增量、issues、unique visitors」作为真实用户信号；下载量仅作参考，不再作为 G1 通过依据。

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
