# Antigravity 多模型协同编排改造说明

> 本文档说明基于 `BeehiveInnovations/pal-mcp-server` Fork 进行二次开发的背景、现有算力资产、当前仓库的源码级问题，以及面向 **Google Antigravity** 的具体适配与协同方案。

---

## 1. 我想做什么（目标与场景）

我希望在 **Google Antigravity**（桌面端 / IDE / CLI）中，以成熟开源项目 `pal-mcp-server` 为底座，搭建一套**非对抗式、重能力互补与交叉验证**的多模型协同编排体系，服务于两大高频真实场景：

1. **科研工作流（配合本机已有的 `zotero-reader`、`mineru`、`bibtex`、`CCFA-Skills`）**
   - **批量文献精读与对比**：将 MinerU 解析后的多篇论文全文交由长上下文、多并发的私有模型批量抽取核心假设、方法架构、数学形式化与实验对比矩阵，减少主控模型上下文消耗。
   - **公式推导与实验设计交叉验算**：关键推导、消融实验设计由多个异构模型独立推演并比对差异，解决单模型“算不准、看漏条件”的问题。
   - **论文多视角模拟审稿**：结合 `CCFA-Skills`，让不同模型分别从理论严谨性、实验充分性、行文逻辑等视角做独立同行评审，主控模型汇总定稿。
2. **日常程序开发工作流**
   - **Repo 级只读摸底**：改动前先用大上下文私有模型扫清调用链、依赖边界与历史测试覆盖。
   - **Spec-First 分工实现**：主控模型定好接口契约与修改边界，高速编码模型负责多文件实现与脚本/前端脚手架生成。
   - **交叉 Code Review 与边界兜底**：针对高速模型容易“走捷径”的深层逻辑与安全/边缘条件，利用独立模型对 `git diff` 做交叉核查。

### 协同原则说明（为什么不采用对抗式“秘书—专家”架构）
区别于针对高惰性、爱甩锅模型设计的对抗式监工架构（需要消耗大量上下文做防作弊、防篡改审讯），当前选用的三个模型**均不存在态度与惰性问题**，核心痛点是**单模型的能力边界与局部失准**。因此本改造聚焦于：
- **按长板接力（Role Affinity）**：每个模型只干自己最稳、性价比最高的环节；
- **非对抗交叉验算（Cross-Check & Diff Arbitration）**：用多模型独立求解 + 差异仲裁提升准确率。

---

## 2. 我有哪些模型（算力资产与角色定位）

| 模型 / 订阅 | 运行环境与规格 | 核心长板 | 短板 / 需要注意的边界 | 在协同体系中的定位 |
| :--- | :--- | :--- | :--- | :--- |
| **Gemini**（Google 订阅） | Google Antigravity 原生主控 | 全局规划、IDE/终端/浏览器/Zotero/MinerU/Workflow 全工具链调度、科研写作组织 | 超大上下文下偶发注意力稀释；配额需精打细算 | **总控架构师 & 差异仲裁者** |
| **DeepSeek V4.1 Flash**（OpenCode Go 订阅） | `deepseek-v4.1-flash`（552B 非对称 MoE / CED 架构，1M 上下文，KV Cache 压缩，300–400+ tok/s） | 极速输出、多文件绿地脚手架生成、前端/可视化脚本、常规工程重构、独立审稿视角 | 作为速度向 Flash 变体，在深层嵌套抽象逻辑、复杂数学与隐蔽安全边界上容易走捷径 | **极速工程主力 & 交叉验证方 A** |
| **Qwen4-35B-A3B**（私有集群部署） | 局域网 `10.249.25.6:18080` Strata 引擎（4× RTX 2080 Ti，MoE 35B/3B 激活，**256K 上下文**，**3 路并发批处理**，**MTP 投机采样**，**KV int8 + Prompt Cache**，**Vision 多模态**） | 零边际成本、可调 `reasoning_effort` 深度思考、Agent 工具自愈、中文/双语科研与代码理解、3 并发吞吐与图表理解 | 高思考深度下延迟上升；全局大架构能力弱于云端重型模型 | **高并发长上下文探索者、深思/视觉助手 & 交叉验证方 B** |

---

## 3. 当前 `pal-mcp-server` 仓库的源码级问题

通过直接审查上游源码，原版 `pal-mcp-server` 的骨架（如 `utils/conversation_memory.py` 的 `continuation_id` 跨工具记忆、Newest-First Token 预算裁剪，以及 `codereview` / `thinkdeep` / `debug` / `consensus` 的结构化状态机）非常扎实，但直接用于上述环境存在以下 **4 个明确的源码级卡点**：

### 问题 1：不支持同时挂载多个自定义 OpenAI 兼容端点
- **源码位置**：`providers/registry.py`（`L100-L116`、`L143-L146`）、`providers/custom.py`、`providers/openai.py`（`L32`）
- **具体表现**：
  - `ProviderType.CUSTOM` 是全局单例，只读取一对环境变量 `CUSTOM_API_URL` 和 `CUSTOM_API_KEY`；
  - `ProviderType.OPENAI` 在 `ModelProviderRegistry.get_provider()` 中初始化时只传入了 `api_key`，未支持 `base_url` 覆盖（默认写死 `https://api.openai.com/v1`）。
- **影响**：无法在配置中原生同时直连 **私有 Qwen4-35B-A3B（`10.249.25.6:18080`）** 和 **OpenCode Go（`deepseek-v4.1-flash`）** 两个自定义 OpenAI 兼容端点。
- **改造方向**：扩展 `conf/custom_models.json` schema 与 `CustomProvider` / `ModelProviderRegistry`，允许每个模型条目声明独立的 `base_url` 与 `api_key_env`（按 `(base_url, api_key)` 复用或路由底层客户端），免去额外维护外部代理网关。

### 问题 2：`consensus` 工具本质是串行步进，无法并发执行
- **源码位置**：`tools/consensus.py`（`ConsensusTool.execute_workflow()`，`L436-L520`）
- **具体表现**：
  - 尽管文档给人“并发盲测”的印象，实际源码继承 `WorkflowTool` 状态机，采用**串行步进**（`step_number = 1` 只调 `models[0]`，返回给主控后再发 `step_number = 2` 调 `models[1]`）。
- **影响**：多模型交叉验证每次都要额外多轮 MCP 往返，且完全无法利用私有 Qwen4 集群的 `parallel: 3` 并发批处理与 Prompt Cache 复用能力。
- **改造方向**：在 `ConsensusTool` 中增加并发执行模式（通过 `asyncio.gather` 并发查询所有目标模型），并保持将各模型输出写入 `conversation_memory`（共享 `continuation_id`），兼顾低延迟与上下文连续性。

### 问题 3：`clink` 硬编码 CLI 白名单，不支持 `opencode`
- **源码位置**：`clink/constants.py`（`INTERNAL_DEFAULTS`，`L29-L48`）、`clink/registry.py`（`_resolve_config()`，`L133-L135`）
- **具体表现**：
  - `INTERNAL_DEFAULTS` 仅硬编码了 `"gemini"`、`"codex"`、`"claude"` 三个 CLI；配置其他名称会在加载阶段直接抛出 `RegistryLoadError: CLI '...' is not supported by clink`。
- **影响**：无法通过 `clink` 直接拉起 `opencode run --format json` 执行隔离上下文的完整编码/测试任务。
- **改造方向**：在 `clink/constants.py` 与 `clink/parsers/` 中新增 `opencode` 适配器，或通过已支持的 `claude` CLI 配置对接对应自定义模型端点。

### 问题 4：缺少面向科研/代码的并发批处理原语
- **影响**：在科研场景中同时精读 6–12 篇论文、或在开发前对多个代码模块并发扫描时，现有单次调用工具无法直接利用 `10.249.25.6:18080` 的 `--parallel 3` + `--prompt-cache 1`（`--kv-resident 32768`）。
- **改造方向**：新增支持信号量并发控制（`Semaphore(3)`）与共享 `shared_prefix`（KV Cache 友好）的批处理工具，或由 Antigravity `run_workflow` 配合并发调用。

---

## 4. 如何适配 Google Antigravity

### 4.1 MCP 服务挂载（保持常驻进程）
`utils/conversation_memory.py` 使用**进程内内存字典**保存会话线程（默认 TTL 3 小时、上限 20 轮）。因此必须以**常驻 stdio MCP 进程**方式挂载到 Antigravity 的全局配置 `~/.gemini/config/mcp_config.json` 中（不可用单次子进程 CLI 包装调用）：

```json
{
  "mcpServers": {
    "pal": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/pal-mcp-server", "python", "server.py"],
      "env": {
        "CUSTOM_MODELS_CONFIG_PATH": "/path/to/pal-mcp-server/conf/custom_models.json",
        "QWEN4_API_KEY": "${QWEN4_API_KEY}",
        "OPENCODE_GO_API_KEY": "${OPENCODE_GO_API_KEY}"
      }
    }
  }
}
```

### 4.2 模型能力注册（`custom_models.json`）
改造多端点支持后，在 `custom_models.json` 中精确声明两个模型的上下文窗口与能力标记，避免 PAL 错误裁剪上下文或禁用视觉/思考参数：

- **`qwen4-35b-a3b`**
  - `base_url`: `http://10.249.25.6:18080/v1`（通过 `api_key_env: "QWEN4_API_KEY"` 鉴权）
  - `context_window`: `262144`（匹配 `--max-context 262144`）
  - `supports_extended_thinking`: `true`、`supports_images`: `true`（匹配 `--vision`）、`supports_function_calling`: `true`
- **`deepseek-v4.1-flash`**
  - `base_url`: OpenCode Go 兼容端点（通过 `api_key_env: "OPENCODE_GO_API_KEY"` 鉴权）
  - `context_window`: `1048576`、`supports_extended_thinking`: `true`、`supports_images`: `true`

### 4.3 与 Antigravity 原生体系的协同方式
1. **对话内接力（`continuation_id`）**：
   - Antigravity（Gemini）在遇到高风险决策、复杂 Bug 或数学推导时，调用 `pal` 的 `consensus`（并发拉起 `deepseek-v4.1-flash` + `qwen4-35b-a3b`）或 `thinkdeep` / `codereview`，通过 `continuation_id` 保持跨工具上下文连续，再由 Gemini 做最终差异仲裁。
2. **Skill 与 `run_workflow` 编排联动**：
   - **科研链路**：在 `~/.gemini/config/skills/` 中通过 `SKILL.md` / `run_workflow` 串联 `zotero-reader` → `mineru` → `pal`（并发调用 `qwen4-35b-a3b` 抽取论文结构化信息与图表，`deepseek-v4.1-flash` 生成实验对比脚本）→ `CCFA-Skills` 撰写与双盲模拟审稿。
   - **开发链路**：Antigravity 负责需求拆解与 Spec 制定，通过 `clink`（或 `opencode` 适配器）在隔离工作区派发编码任务给 `deepseek-v4.1-flash`，再由 `qwen4-35b-a3b` 对 `git diff` 做边界与回归核查。
