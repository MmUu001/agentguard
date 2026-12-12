# v0.2.1 — 接入官方 MCP Registry

> GitHub Release 页面正文可直接粘贴本文件内容。
> Tag: `v0.2.1` · npm: [`@leeruu/agentguard@0.2.1`](https://www.npmjs.com/package/@leeruu/agentguard)

**English summary:** v0.2.1 adds `mcpName` and `server.json` so the package can be
published to the official MCP Registry. No functional changes — the policy engine,
rule packs and audit format are identical to v0.2.0.

---

## 这一版做了什么

**功能零变化。** 判决策略、30 条规则、审计格式、CLI 行为与 v0.2.0 完全一致。

真正的改动只有两处，目的是让包能被官方 MCP Registry 收录：

- `package.json` 增加 **`mcpName`** 字段：`io.github.MmUu001/agentguard`
  —— Registry 通过它验证「这个 npm 包确实归这个 GitHub 账号所有」。
- 随包附带 **`server.json`**（Registry 的服务器清单），描述安装方式与包标识。

## 仓库文档同步补齐

这一版同时把对外材料补齐了（不影响安装行为）：

| 文档 | 内容 |
|---|---|
| `docs/quickstart.md` | 5 分钟接入指南：Cline 演示 + init/check/验证四步 + 排障速查 |
| `docs/why-pro.md` | 免费 / 付费边界说明：核心永久免费，Pro 卖的是内容与报告 |
| `docs/compliance/soc2-mapping-sample.md` | SOC 2 映射样例（CC6.1 / 6.6 / 6.7 / 7.2 / 7.3 → 真实规则 ID → 审计字段） |
| `docs/index.html`、`docs/waitlist/` | 站点入口与 Pro 意向页（GitHub Pages 托管） |

## 升级

```bash
npx -y @leeruu/agentguard@0.2.1 demo
```

已接入的配置不需要动 —— 命令里没有版本固定时，重跑即取到新版。

## 已知限制（与 v0.2.0 相同，未修）

- **只看请求方向**，不检查工具返回值：返回值里泄露的密钥拦不住。
- 路径匹配是**词法**的：Windows 目录联接（`mklink /J`）可绕过 allow 目录的路径判定。
  已实测复现并记录，修复在路线图上（`realpathSync` 归一化）。
- `ask` 在没有审批通道时**按拒绝处理**（fail-closed），不是放行。

误拦与漏拦是最有价值的反馈：<https://github.com/MmUu001/agentguard/issues>