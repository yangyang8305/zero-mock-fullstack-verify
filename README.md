# zero-mock-fullstack-verify

一套**项目无关的广谱零 Mock 全栈真实验证规程 Skill**（L0–L3 硬门禁），适用于任意全栈 Web / 移动端 / 桌面端项目，防止 AI 编码助手用假 Mock 单测、绕过 UI 的假 E2E 或敷衍看图蒙混过关。

## 核心原则

- **自身系统零 Mock**：严禁 Mock 自身后端路由、鉴权、资源归属校验、异步 Worker、计费结算与真实数据库事务；严禁 `page.evaluate(fetch)` 绕过真实 UI。
- **外部付费 API 默认 0 付费**：所有第三方付费上游（LLM、生图/视频、语音、短信、支付等）默认走本地回环 HTTP 桩测完整闭环；仅在首次接入或修改外发协议且征得用户同意后才允许极少量付费实测。
- **四层动态门禁（L0 – L3）**：
  - **L0**：全仓横切面反向对齐（权限/GC/迁移/局部唯一索引/跨宿主组件/防泄漏扫描）
  - **L0.5**：静态检查、单测、生产构建与哈希产物卫生
  - **L1**：真实测试库、多归属交叉约束矩阵、异步结算与二次重入闭环、媒体鉴权 200/403 双向校验
  - **L2**：真实浏览器 UI 端到端数据流贯通、跨页导航互跳与深链刷新、A→B 跨实例隔离、零 `pageerror`/`console.error`/`5xx`
  - **L3**：肉眼看图 5 项一票否决清单（语言、意外遮罩、敏感词、几何居中/截断/边距、主题一致性）+ 目标环境非付费冒烟

## 安装方式

将 [`SKILL.md`](./SKILL.md) 放入你的工作区或全局 Agent Skills 目录即可生效：

- **工作区级（推荐）**：`<your-workspace>/.agents/skills/zero-mock-fullstack-verify/SKILL.md`
- **全局用户级**：`~/.gemini/antigravity/skills/zero-mock-fullstack-verify/SKILL.md`（或对应编码代理的全局 skills 目录）

建议在项目规则文件（如 `GEMINI.md` / `AGENTS.md` / `CLAUDE.md`）中补充一条硬约束：每次执行 `git push` 之前必须激活并执行 `zero-mock-fullstack-verify`。

完整规程见 [`SKILL.md`](./SKILL.md)。
