# OpenClaw 实战手册：高手用 Subagent 与 Skill 的 5 个 lesser-known 玩法

> 不是“会用”，而是“拿来打仗”。这份手册只讲实战型组合拳。

## 先讲结论：高手不是多装 skill，而是把三件事串起来

OpenClaw 里，真正拉开差距的不是单个工具，而是这条链路：

1. **主代理负责判断与收口**
2. **subagent 负责并行、隔离、低成本跑任务**
3. **skill 负责把某类动作做成稳定流程**

官方文档对 subagent 的定位很明确：它适合做 research / long task / slow tool 这类不该阻塞主会话的工作，而且每个 subagent 都有独立 session、独立 token 成本、默认不带 session 工具，天然更适合拆分任务与控风险。  
来源：<https://docs.openclaw.ai/tools/subagents>

而 skills 的本质也不是“插件市场”，而是把某类能力固化成 `SKILL.md` 指令包，按工作区、本地和 bundled 三层优先级加载。  
来源：<https://docs.openclaw.ai/tools/skills>

所以高手玩法，不是“多”，而是：

- **让主代理别下场做脏活累活**
- **把重复动作 skill 化**
- **把高风险写操作放进审批或回滚链路里**

---

## 玩法 1：主代理当 PM，subagent 当 Builder / Reviewer，做“轻量多工位流水线”

### 这玩法为什么少有人真用好

很多人会 `sessions_spawn`，但只拿它做“帮我再开个窗口查资料”。

高手会把它当成**可审计的轻量协作流水线**：

- 主代理：定 scope、定优先级、最后收口
- Builder subagent：产出代码 / 文档 / 方案
- Reviewer subagent：独立复核
- 必要时再加 Ops subagent：跑检查、整理结果、打状态

这不是瞎编。`agent-team-orchestration` 这个 skill 本身就在强调：

- 角色要单一，避免重叠
- 任务要有状态流转：Inbox → Assigned → In Progress → Review → Done/Failed
- handoff 必须包含：做了什么、产物在哪里、怎么验证、已知问题、下一步是谁接  
  参考：<https://github.com/openclaw/skills/tree/main/skills/arminnaimi/agent-team-orchestration/SKILL.md>

### 实战打法

#### 场景
要做一个新功能，但你不想让主会话被实现细节拖死。

#### 推荐拆法

- **主代理**：写任务卡、定义验收标准
- **subagent A / builder**：实现初版
- **subagent B / reviewer**：只看 diff、边界条件、回归风险
- **主代理**：综合 reviewer 意见，决定 merge / 返工

#### 在 OpenClaw 里怎么落

- 用 `sessions_spawn` 启 builder
- builder 完成后，把结果 announce 回主会话
- 再起第二个 reviewer subagent 做独立审查
- 主代理只处理“是否接受”这种判断题

### 为什么这招值钱

- 主代理上下文更干净，不容易被细节污染
- 低成本模型可以跑 builder，高质量模型留给 review
- reviewer 和 builder 分离，比“自己写自己夸”靠谱得多

### 游戏行业案例 1：客户端功能 + 性能复核分离

比如做一个手游活动页或 3D 交互模块时：

- **builder subagent**：按需求把 Android/Unity 侧功能先做出来
- **reviewer subagent**：专门检查贴图、帧率、内存、发热、输入适配

`android-3d-development` 这个游戏向 skill 的关注点就很像一个移动游戏技术负责人 checklist：

- 中端机 GPU/CPU 预算
- 热 throttling / 电池消耗
- shader / texture / mesh 优化
- 触控、分辨率、生命周期处理
- Play Store 打包与 ABI split  
  参考：<https://github.com/openclaw/skills/tree/main/skills/tippyentertainment/android-3d-developer/SKILL.md>

换句话说，这个玩法不是“让 AI 帮你写代码”，而是**把游戏客户端的“实现”和“性能把关”拆给不同 subagent**。

---

## 玩法 2：给 skills 上 GitOps，不把技能库当一次性提示词

### 这玩法的核心

大多数人装 skill 像装浏览器插件：装完就忘。

高手会把 skill 当成**生产资产**：

- 有版本
- 有快照
- 有回滚
- 变更前先检查

`arc-skill-gitops` 这个 skill 干的就是这件事：

- `init`：为 skill 建 git 跟踪
- `snapshot`：更新前打快照
- `deploy`：先快照再部署
- `history`：看版本历史
- `rollback`：一键回退到某个 tag
- `check`：部署前跑检查  
  参考：<https://github.com/openclaw/skills/tree/main/skills/trypto1019/arc-skill-gitops/SKILL.md>

### 实战打法

#### 场景
你手上有一批会真实影响业务的 skills：Jira、GitHub、日程、邮件、游戏服管理、监控告警。

#### 推荐做法

把下面这套流程变成默认动作：

1. skill 更新前自动 snapshot
2. 变更 diff 存档
3. 测试环境先跑
4. 通过后再 deploy
5. 出问题立即 rollback

### 为什么这招少见但很强

因为多数人把 AI 工作流当聊天记录，不当系统资产。

但一旦你依赖 skill 驱动外部 API、文件系统、自动化账号，它本质上已经是**半生产系统**了。没有版本和回滚，迟早翻车。

### 游戏行业案例 2：LiveOps / GM 工具链稳态更新

如果你用 OpenClaw 帮你管理：

- 活动配置发布
- 运营日报汇总
- 商店素材生成
- 灰度服巡检
- FiveM / 私服资源修补

那 skill 一更新就可能直接影响产线。

这时 GitOps 化最值钱。比如：

- 新活动发布 skill 先 snapshot
- 更新后发现商店图命名规则错了
- 直接 rollback 到 `stable-2026-03-15`

这比“我记得昨天还能用”高级太多。

---

## 玩法 3：把“会后复盘”自动化，逼 agent 长脑子

### 多数人忽略的真问题

很多 OpenClaw 用着用着会变成：

- 当下挺能打
- 三天后忘光
- 同样错误反复犯

而 `alex-session-wrap-up` 这类 skill 的思路很硬核：**每次会话结束，不只是存档，而是抽取 learnings 并写回系统。**

它的四阶段很清楚：

1. Ship It：把未提交工作提交并 push
2. Extract Learnings：抽取关键决策和经验
3. Pattern Detect：识别重复问题和自动化机会
4. Persist & Evolve：写回 memory / AGENTS / MEMORY  
   参考：<https://github.com/openclaw/skills/tree/main/skills/xbillwatsonx/alex-session-wrap-up/SKILL.md>

### 实战打法

#### 场景
你已经不是偶尔用 OpenClaw，而是拿它长期带项目。

#### 推荐组合

- 白天：subagent 负责查资料、做初稿、跑检查
- 晚上：session wrap-up 自动抽取
  - 今天做成了什么
  - 哪类任务总是卡住
  - 哪些步骤该 skill 化
  - 哪些提醒该写进 AGENTS.md

### 为什么这是高手分水岭

因为高手不是“今天很猛”，而是**让系统明天更强**。

真正的复利，不是多跑一次模型，而是把错误和经验沉淀进规则层。

### 一个很实用的变种

让主代理不直接自己总结，而是先起一个廉价 subagent：

- subagent 只负责抽原始 learnings
- 主代理再决定哪些该进入长期记忆/工作规范

这样既省 token，也能减少“主代理自我合理化”。

---

## 玩法 4：外部系统接入不要裸连，用审批网关把“读”和“写”分家

### 这玩法为什么重要

OpenClaw 真跑起来后，最危险的不是读文档，而是：

- 发帖
- 改日历
- 改仓库
- 发消息
- 动生产系统

`agentgate` 的思路非常成熟：

- **读请求直接执行**
- **写请求进入审批队列**
- 可对可信 agent 开 bypass，但默认还是 human-in-the-loop  
  参考：<https://github.com/openclaw/skills/tree/main/skills/monteslu/agentgate/SKILL.md>

它甚至把跨 agent 消息、memento 持久记忆也一起接进去了。

### 实战打法

#### 场景
你想让 OpenClaw 接：

- GitHub
- Google Calendar
- Home Assistant
- 社交媒体
- 运营面板

#### 推荐架构

- OpenClaw：负责理解需求、组织动作
- AgentGate：负责凭证隔离、审批队列、服务编目
- 人：只审批高风险写入

### 为什么这比“直接给 token”高级

因为它把 AI 的行动分成三层：

1. **可直接读**
2. **需审批写**
3. **可信 bypass 写**

这才是能上生产的结构。

### 一个很容易忽略的高级用法

把 subagent 也纳入这个结构：

- research subagent 只读数据
- execute subagent 负责生成待审批写请求
- 主代理最后总结给人看：要批准哪些动作，为什么

这样就能把“探索”和“执行”隔离开。

---

## 玩法 5：装 skill 之前先做“信任评分”，别把 prompt injection 当盲盒

### 这玩法为什么是 lesser-known

大多数人知道“看看 star 数”。

但高手会把第三方 skill 安装前的检查变成固定流程。因为官方 skills 文档本身也提醒得很明确：**第三方 skills 视作不受信任代码**。  
来源：<https://docs.openclaw.ai/tools/skills>

`trust-verifier` 这类 skill，补的是“没查出毒，不等于值得装”这层：

- publisher reputation
- version consistency
- 内容完整性 hash
- dependency trust chain
- community signal  
  参考：<https://github.com/openclaw/skills/tree/main/skills/trypto1019/arc-trust-verifier/SKILL.md>

### 实战打法

#### 场景
你想装一个看起来很酷的社区 skill，比如自动发帖、自动运维、自动交易、自动抓数据。

#### 推荐流程

1. trust-verifier 先打分
2. 如果要上生产，再走 security scan
3. 再用 GitOps 做 snapshot
4. 最后才放到正式 agent 工作流

### 为什么这招能救命

因为 skill 本质上是在给模型新的“行为模板”。

你引入的不是一个小插件，而是一段可能影响：

- 工具调用方式
- 外部 API 使用
- 文件改写路径
- 安全边界

所以真正成熟的做法是：

**Trust Verifier → Security Scan → GitOps Snapshot → 小流量试跑 → 正式启用**

这套链路，是能把 OpenClaw 从“玩具”推到“系统”的关键一步。

---

## 我给你的实战建议：怎么把这 5 个玩法组合成一个真正能打的 OpenClaw 体系

如果你要的是“高手打法”，我建议别散着学，直接按这个顺序搭：

### 第一层：先把 subagent 用对

先练会这三个固定分工：

- **Research subagent**：搜、读、归纳
- **Builder subagent**：实现、起草、整理
- **Reviewer subagent**：复核、找边界、挑错

### 第二层：把重复动作 skill 化

优先 skill 化这些动作：

- 会后复盘
- 外部系统读写
- 技术检查 / 产物检查
- 固定格式产出

### 第三层：把风险控制补上

至少补三件事：

- skill trust verification
- skill GitOps snapshot / rollback
- 外部写操作审批

### 第四层：游戏行业团队可以优先试的两个点

#### A. 客户端/技术美术/性能三拆分

- Builder：功能实现
- Reviewer：性能与边界检查
- Asset subagent：素材规格/atlas/资源组织

`sprite-sheet` 这类 skill 本身就是非常典型的游戏资产流水线知识包，覆盖：

- atlas / sprite sheet 概念区分
- Macroquad / Bevy / Godot 实现
- 打包工具链
- 贴图尺寸、padding、压缩与移动端限制  
  参考：<https://github.com/openclaw/skills/tree/main/skills/kjaylee/sprite-sheet/SKILL.md>

它特别适合做**技术美术规范检查 subagent**。

#### B. LiveOps / 运营自动化

- 主代理：看活动目标
- Research subagent：拉数据、收用户反馈
- Draft subagent：生成 patch note / 活动文案 / 商店描述
- Approval gateway：最后所有外发动作进入审批

这一套组合，对游戏运营尤其顺手。

---

## 什么时候该用 subagent，什么时候该写 skill？

### 用 subagent 的时候

当你面对的是：

- 一次性任务
- 并行任务
- 长任务
- 需要隔离上下文的任务
- 成本该用低模型兜底的任务

### 写 skill 的时候

当你面对的是：

- 高重复动作
- 有固定流程 / 固定格式
- 容易犯同类错误
- 需要让 agent 稳定触发同一套路
- 需要让团队共享最佳实践

### 最高手的用法

**skill 定义套路，subagent 执行套路。**

这才是 OpenClaw 最狠的地方。

---

## 附：我筛出来最值得你继续深挖的资源

### 官方文档

- Sub-agents: <https://docs.openclaw.ai/tools/subagents>
- Skills: <https://docs.openclaw.ai/tools/skills>
- Creating Skills: <https://docs.openclaw.ai/tools/creating-skills>
- ACP Agents: <https://docs.openclaw.ai/tools/acp-agents>
- Showcase: <https://docs.openclaw.ai/start/showcase>

### 技能/案例仓库

- OpenClaw 官方 skills 仓库：<https://github.com/openclaw/skills>
- VoltAgent / awesome-openclaw-skills：<https://github.com/VoltAgent/awesome-openclaw-skills>
- sundial / awesome-openclaw-skills：<https://github.com/sundial-org/awesome-openclaw-skills>
- Adam Holt 的多代理编排文章：<https://github.com/adam91holt/orchestrated-ai-articles>

---

## 一句话收尾

真正的 OpenClaw 高手，不是 chat 里多会下命令。

而是把：

- **主代理的判断力**
- **subagent 的并行能力**
- **skill 的流程固化能力**
- **审批 / 回滚 / 信任验证的安全能力**

拧成一整套生产系统。

这才叫会玩。