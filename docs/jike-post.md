# 即刻发布包（reddit 阻断替代 · 渠道 2-2）

> 发布形式：即刻「想法」短帖（200 字内），配 demo GIF 截图。
> 节点：发在个人动态即可；即刻的「AI 探索站」「独立开发者」圈子可以转发。
> 语气：即刻是产品社区，口语化、直接、别写长文。评论区互动比帖子本身重要。

## 帖子正文（直接粘）

```
上周让 AI agent「清理构建产物」，它 rm -rf 了仓库根。还好我瞥了一眼。

于是我写了个本地闸门：agentguard——在 MCP 配置里把 server 命令包一层，每次工具调用先过一遍 YAML 策略再转发。

关键设计是 fail-closed：没匹配到规则 = 拒绝。agent 读 .env、翻私钥、把密钥贴进 issue，都在默认拦截列表里；rm -rf ./build、--force-with-lease 这类正常操作照常放行（护栏太紧一天就没人用了）。

不联网、不注册、审计就在本地 JSONL，grep 能查。Apache-2.0。

30 秒自测，不用接任何 AI 客户端：
npx -y @leeruu/agentguard demo

GitHub 搜 MmUu001/agentguard。最想听的反馈：你的 agent 干过什么差点出事的事？漏拦比误拦值得说。
```

## 配图

自己终端跑一遍 `npx -y @leeruu/agentguard demo` 截屏（即刻原生图比外链稳），或直接用这张：

```
https://raw.githubusercontent.com/MmUu001/agentguard/main/docs/images/demo-agentguard.gif
```

## 运营要点

- 发布后转发到「AI 探索站」「一起独立开发」等圈子（即刻转发是主要分发机制）
- 评论区语气：即刻用户吃「工程决策坦白」这套——「为什么不用沙箱」「为什么不用 LLM 判断」按预答清单回（见 docs/en/reddit-posts.md）
- **别在即刻贴长文链接**（即刻外链打开率极低），GitHub 链接放评论区置顶
- 发布 24h 后把数据（戳/评论）发我登记
