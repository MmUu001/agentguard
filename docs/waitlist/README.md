# Waitlist 单页（P2 前置件）

> **状态**：✅ **已上线** → <https://mmuu001.github.io/agentguard/waitlist/>（GitHub Pages，2026-12-14）。
> 页面自带降级：未接 Tally 时用 GitHub Star/Watch 作为原生 waitlist。
> 用途：分发落地页；三档价格点击做**只统计信号不收款**的验证；email 收集供 G2「waitlist ≥25」判定。

## 文件

- 页面：`docs/waitlist/index.html`（单文件、零外部依赖、移动端适配）
- 预览：双击打开即可 —— 现在没有占位符，直接就是可用状态

## 两种运行状态（页面自带降级）

| 状态 | 触发条件 | 页面表现 |
|---|---|---|
| **降级（当前）** | `CONFIG.tallyFormA/B` 为空 | 价格卡片点击 → 本地记录 + 提示；订阅入口 → **Star / Watch 仓库**按钮 |
| **完整** | 填入 Tally（或其他可 iframe 的表单）URL | 两处自动替换为内嵌表单 |

降级态下没有任何占位符、也不会向任何第三方发送数据；G2 的 waitlist 计数暂时以「Star/Watch 行为 + 后续表单」两边看。

## 升级步骤（拿到 Tally URL 后，2 分钟）

1. 建两个 Tally 表单（免费）：
   - 表单 A：单一 email 输入框
   - 表单 B：三选一（$29 / $39 / $79）
2. 编辑 `docs/waitlist/index.html` 底部的 `CONFIG`：

```js
const CONFIG = {
  tallyFormA: 'https://tally.so/embed/xxxxxx',   // email 表单
  tallyFormB: 'https://tally.so/embed/yyyyyy',   // 价格投票
};
```

3. 保存即生效，无需其他改动。

## 上线（二选一）

- **GitHub Pages**（推荐，与仓库同步）：Settings → Pages → Source = `main` 分支 `/docs` 目录 → 访问
  `https://mmuu001.github.io/agentguard/waitlist/`
  路径已验证：`../images/demo-agentguard.gif`、`../why-pro.md`、`../compliance/soc2-mapping-sample.md`
  在 `docs` 作为站点根时全部 200（2026-12-12 本地同构验证）
- **Cloudflare Pages**：上传 `docs/` 整个目录（注意保留 `images/`、`why-pro.md`、`compliance/`，否则页面资源会断）

## 数据口径

| 指标 | 来源 | G2 判定 |
|---|---|---|
| waitlist 人数 | Tally 表单 A 提交数；未接表单时看 Star/Watch 增量 | ≥ 25 |
| 价格信号 | Tally 表单 B 分布；未接表单时看点击分布（需人工问） | 「$39 可接受」≥ 5 |

## 注意

- 页面文案与 `docs/why-pro.md` 的状态声明保持一致：**未开售、无支付链接**。
- 价格只记录信号，页面不发起任何支付请求。