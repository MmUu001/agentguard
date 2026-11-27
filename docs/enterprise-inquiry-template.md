# 企业询价处理模板（P4 一次性件）

> 用途：L3 客群（需 SOC2/ISO 27001/等保的工程团队）询价时，30 分钟内能回一封到位的信。
> 方案依据：P4「企业询价模板（一页报价 + 授权书 + 支持 SLA + 责任限额），验收=可直接回信」。
> 状态：模板就绪。**未使用过**——首次真实询价后回来修正本文件。

---

## 一、回复正文模板（英文，粘贴后改 [] 内内容）

```
Subject: Re: AgentGuard — enterprise support & custom rule packs

Hi [Name],

Thanks for reaching out — happy to walk through this.

1) What you get (annual, $[1,500–5,000] per company):
   - Custom rule packs matched to your codebase and stack (staging included)
   - Policy strategy review — we read your policy.yaml and send concrete edits
   - Priority support: 48h response, dedicated email thread
   - Signed authorization letter for your records
   - SOC 2 evidence pack alignment (the mapping sample you may have seen:
     docs/compliance/soc2-mapping-sample.md becomes your custom version)

2) How it starts:
   - 30-minute call to scope (your stack, which MCP servers, which compliance regime)
   - A draft custom pack for you to review in staging — no commitment before that
   - Annual agreement after you're satisfied with the draft

3) Boundaries up front, because we're a security tool:
   - AgentGuard enforces request-side policy on MCP tool calls. It does not
     inspect tool responses, and it is not a sandbox or network firewall.
   - Known limitation: lexical path matching can be bypassed via Windows
     junctions / \\?\ prefixes (fix tracked). We document this rather than
     claim otherwise.
   - Liability under the annual agreement is capped at fees paid.

If the fit looks right, reply with your stack + one production policy file (or
let me know and I'll send a 5-question intake form) and I'll send a scoped quote.

Best,
[Your name]
```

## 二、SLA 要点（写进合同的最小条款集）

| 项 | 值 | 备注 |
|---|---|---|
| 响应时效 | 48 小时（工作日） | 不含修复时限——安全工具不承诺「修好」时限，只承诺响应 |
| 渠道 | 专属 email 线程 | 不上工单系统（单人运营的真实边界） |
| 版本更新 | 优先获得 Pro 包季度新增 | 含在年费内 |
| 责任限额 | **上限 = 已付费用** | 强制条款，不可让步（与 README 边界声明一致） |
| 终止 | 任意一方 30 天通知 | 不玩自动续费陷阱 |

## 三、报价单骨架（一页，随信附 PDF 或正文）

```
AgentGuard Enterprise — Annual Support & Custom Policy Engagement
Client: [Company]                        Date: [YYYY-MM-DD]
Team size: [N] developers using MCP      Effective: [start date]

Deliverable                                        Qty     Included
Custom rule packs (matched to stack)               1 set   ✓
Policy strategy review (remote, 1h + written notes) 1      ✓
Priority support, 48h response                     12 mo   ✓
Signed authorization letter                        1       ✓
Quarterly Pro pack additions                       4       ✓

Annual fee: $[amount] (invoice via [MoR], taxes handled by MoR)
Liability cap: total fees paid under this agreement
Payment terms: annual, net-30
```

## 四、使用纪律

1. **不接定制开发**（方案 3.1：咨询换时间，须设上限）——超出「规则包 + 评审」的定制需求，报固定价或婉拒
2. **不在有没有案例之前报高价**——首单可打 5–7 折换客户案例与署名授权
3. 每次询价后回填本文件的「实际使用记录」段

## 五、实际使用记录

| 日期 | 对方 | 询价内容 | 报价 | 结果 |
|---|---|---|---|---|
| — | — | — | — | — |
