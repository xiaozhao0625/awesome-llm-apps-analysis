# 🎯 Awesome LLM Apps — 学习路线图

> 从零到精通 AI Agent 开发的系统化学习路径

---

## 学习层级概览

```
Level 0: 环境搭建 ─── 1天
    │
Level 1: 入门 Agent ─── 1-2周
    │
Level 2: RAG 深入 ─── 2-3周
    │
Level 3: 多 Agent 协作 ─── 2-3周
    │
Level 4: 前沿探索 ─── 持续
```

---

## Level 0: 环境搭建（第1天）

### 必做
- [ ] 安装 Python 3.10+
- [ ] Clone awesome-llm-apps 仓库
- [ ] 获取 OpenAI API Key（$5 免费额度）
- [ ] 获取 SerpAPI Key（100次/月免费）
- [ ] 安装 Streamlit 并确认可运行
- [ ] 安装 Ollama（可选，本地模式）

### 验证
```bash
streamlit hello  # 确认 Streamlit 正常工作
```

---

## Level 1: 入门 Agent（第1-2周）

### 核心概念
- Agent 的组成：LLM + 提示词 + 工具 + 记忆
- Tool Use：Agent 如何调用外部工具
- Streamlit 快速搭建 AI 应用 UI

### 学习项目（按顺序）

| 天数 | 项目 | 学习目标 |
|------|------|----------|
| Day 1-2 | 🛫 AI Travel Agent | 理解 Agent 基本模式、双 Agent 协作 |
| Day 3-4 | 🎙️ AI Blog to Podcast | 理解 LLM + TTS 串联、多步骤 Pipeline |
| Day 5-6 | 😂 AI Meme Generator | 理解多模态输入输出 |
| Day 7 | 📊 AI Data Analysis Agent | 理解 Agent 调用代码/数据工具 |

### Day 7 检验
- [ ] 能独立创建一个简单的 Streamlit + LLM 应用
- [ ] 理解 Agent 提示词的设计要点
- [ ] 能解释 Tool Use 的工作流程

---

## Level 2: RAG 深入（第2-4周）

### 核心概念
- RAG 基本原理：检索 → 增强 → 生成
- Embedding、向量数据库、相似度搜索
- 高级 RAG 模式：纠错、自主、混合搜索

### 学习项目（按顺序）

| 天数 | 项目 | 学习目标 |
|------|------|----------|
| Day 8-9 | Simple RAG | 理解 RAG 基础流程 |
| Day 10-11 | Chat with PDFs | 实战：让 LLM 和文档对话 |
| Day 12-13 | Agentic RAG | Agent 驱动的智能检索 |
| Day 14-15 | Corrective RAG | 纠错式检索，高精度 |
| Day 16-17 | Hybrid Search RAG | 向量+关键词混合方案 |
| Day 18-20 | Vision RAG | 多模态 RAG 入门 |

### Day 20 检验
- [ ] 能独立搭建一个 RAG 系统
- [ ] 理解 embedding、chunking、retrieval 的核心原理
- [ ] 知道何时用哪种高级 RAG 模式

---

## Level 3: 多 Agent 协作（第4-7周）

### 核心概念
- 多 Agent 团队的设计模式
- Agent 间通信与协作
- 任务分解与角色分配

### 学习项目（按顺序）

| 天数 | 项目 | 学习目标 |
|------|------|----------|
| Day 21-23 | AI Finance Agent Team | 理解多 Agent 商业场景 |
| Day 24-26 | AI Recruitment Agent Team | 理解多步骤协作流水线 |
| Day 27-29 | AI Legal Agent Team | 理解云端+本地双部署 |
| Day 30-32 | Browser MCP Agent | 理解 MCP 协议 |
| Day 33-35 | GitHub MCP Agent | MCP + 开发工具集成 |

### Day 35 检验
- [ ] 能设计一个简单的多 Agent 协作系统
- [ ] 理解 MCP 协议的核心概念
- [ ] 知道何时用单 Agent vs 多 Agent 团队

---

## Level 4: 前沿探索（持续）

### 方向选择

| 方向 | 推荐项目 | 适合人群 |
|------|----------|----------|
| **语音 Agent** | Customer Support Voice → Insurance Claim Live | 想做实时交互产品 |
| **MCP 深度** | Multi-MCP Router → Pinchwork MCP | 想深入 Agent 工具生态 |
| **自进化 Agent** | Self-Evolving Agent → Autonomous RAG | 对 Agent 智能上限感兴趣 |
| **知识图谱 RAG** | Knowledge Graph RAG | 做企业级搜索 |
| **多模态协作** | Multimodal Coding Team | 想做跨模态应用 |
| **Agent Skills** | 19 个技能文件 | 想做可复用 Agent 模板 |

---

## 技能矩阵

| 技能 | Level 0 | Level 1 | Level 2 | Level 3 | Level 4 |
|------|---------|---------|---------|---------|---------|
| Python 基础 | ✅ | ✅ | ✅ | ✅ | ✅ |
| LLM 提示词工程 | | ✅ | ✅ | ✅ | ✅ |
| Streamlit | ✅ | ✅ | | | |
| Agent 设计模式 | | ✅ | ✅ | ✅ | ✅ |
| RAG | | | ✅ | ✅ | |
| 向量数据库 | | | ✅ | | |
| 多 Agent 协作 | | | | ✅ | ✅ |
| MCP 协议 | | | | ✅ | ✅ |
| 语音处理 | | | | | ✅ |
| 模型微调 | | | | | ✅ |

---

## 每周检查清单

### 第1周
```markdown
## 本周完成
- [ ] AI Travel Agent 成功运行
- [ ] 理解 Researcher + Planner 的分工
- [ ] 能解释 Tool Use 的流程

## 遇到的问题
-

## 下周目标
-
```

### 第2周
```markdown
## 本周完成
- [ ] 完成 AI Blog to Podcast
- [ ] 完成 AI Data Analysis Agent
- [ ] 能独立创建 Streamlit + LLM 应用

## 遇到的问题
-

## 下周目标
-
```

---

> 📅 更新日期: 2026-06-10
