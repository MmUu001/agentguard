# Waitlist 单页（P2 前置件）

> **状态**：页面骨架已就绪，等接表单后端 + 上线。
> 用途：12 月 HN / Reddit 发布时作为落地页；三档价格按钮做**只统计点击不收款**的验证；email 收集供 G2「waitlist ≥25」判定。
> 方案依据：AG 主攻版 P2 2.1/2.2（waitlist 单页 + 3 档价格点击测试）。

## 文件

- 页面：`docs/waitlist/index.html`（单文件、零外部依赖、移动端适配）
- 预览：双击打开即可（表单区在未接后端前显示占位提示）

## 你需要做的（10 分钟）

1. **建两个 Tally 表单**（免费，无需支付信息）：
   - 表单 A：一个 email 输入框（标题「Get notified when AgentGuard Pro packs ship」）——填 `FORM_A_URL` 的位置
   - 表单 B：三选一（「Which price feels fair?  $29 / $39 / $79」）——填 `FORM_B_URL` 的位置
2. 打开 `docs/waitlist/index.html`，把两处占位符替换成 Tally 嵌入 URL：
   - 搜 `FORM_A_URL` → 粘贴表单 A 的 embed 链接
   - 搜 `FORM_B_URL` → 粘贴表单 B 的 embed 链接
3. 上线（二选一）：
   - **GitHub Pages**：仓库 Settings → Pages → Source 选 `main` 分支 `/docs` 目录 → 保存 → 等 1 分钟 → 访问 `https://mmuu001.github.io/agentguard/waitlist/`
   - **Cloudflare Pages**：直接上传 `docs/waitlist/` 目录（与之前项目同法）
4. 把上线后的 URL 发我，我跑渲染探针并登记到分发材料（HN/Reddit 帖的链接位）

## 数据口径

| 指标 | 来源 | G2 判定 |
|---|---|---|
| waitlist 人数 | Tally 表单 A 提交数 | ≥ 25 |
| 三档价格点击分布 | Tally 表单 B 提交分布 | 「$39 可接受」≥ 5 → 视为愿付信号 |
| 访问量 | 页面无需埋点；以 HN/Reddit 帖子浏览数为代理 | — |

> 注意：Tally 免费版有月提交限额，waitlist 量级（几十）完全够。

## 设计约束（已写入页面）

- **不承诺存在的东西**：页面明写「Pro 内容包在验证阶段，未开售、无支付链接」——与 why-pro.md 的状态声明一致
- **价格只做点击测试**：按钮提交到表单 B，不接任何支付
- **SOC2 样例当钩子**：页面链到 `docs/compliance/soc2-mapping-sample.md`（`../compliance/soc2-mapping-sample.md`），这是目前唯一可公开的「付费物证样张」
