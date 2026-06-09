# 🌱 入门 AI Agent (Starter AI Agents)

> 单文件项目，只需 API Key 即可运行。**AI Agent 开发的起点**。

---

## 项目列表

### 1. 🛫 AI Travel Agent

| 维度 | 详情 |
|------|------|
| **文件** | `travel_agent.py` + `local_travel_agent.py` |
| **模型** | GPT-4o / Ollama (本地) |
| **工具** | SerpAPI (网络搜索) |
| **UI** | Streamlit |
| **模式** | Researcher + Planner 双 Agent 协作 |
| **亮点** | ICS 日历导出、云端/本地双模式 |

**核心学习点**:
- Agent 的基本组成（LLM + 提示词 + 工具）
- 双 Agent 分工协作模式
- Tool Use 让 Agent 获取实时信息

**适合场景**: 新手第一次接触 AI Agent

---

### 2. 😂 AI Meme Generator

| 维度 | 详情 |
|------|------|
| **文件** | 单文件 Streamlit 应用 |
| **模型** | GPT-4o (多模态) |
| **工具** | 无 |
| **UI** | Streamlit + 图片展示 |
| **模式** | 单 Agent，文生图 |

**核心学习点**:
- 多模态 LLM 的使用方式
- 生成式 AI 在创意领域的应用

**适合场景**: 想做 AI 创意工具的开发者

---

### 3. 📊 AI Data Analysis Agent

| 维度 | 详情 |
|------|------|
| **文件** | 单文件 Streamlit 应用 |
| **模型** | GPT-4o |
| **工具** | Pandas、Matplotlib、数据清洗 |
| **UI** | Streamlit + 图表展示 |
| **模式** | Agent 调用代码分析数据 |

**核心学习点**:
- Agent 如何操作结构化数据
- 代码生成 + 执行的 Pipeline
- 自动可视化

**适合场景**: 想做 AI 数据分析工具的开发者

---

### 4. 🎙️ AI Blog to Podcast

| 维度 | 详情 |
|------|------|
| **文件** | 单文件，< 200 行代码 |
| **模型** | GPT-4o + TTS |
| **工具** | Blog 抓取、语音合成 |
| **UI** | Streamlit + 音频播放 |
| **模式** | 多步骤 Pipeline: 抓取 → 摘要 → 语音 |

**核心学习点**:
- LLM + TTS 的串联使用
- 端到端的文本→语音流水线

**适合场景**: 想做 AI 内容创作工具的开发者

---

### 5. ❤️‍🩹 AI Breakup Recovery Agent

| 维度 | 详情 |
|------|------|
| **文件** | 单文件 Streamlit 应用 |
| **模型** | GPT-4o |
| **工具** | 无 |
| **UI** | Streamlit 对话界面 |
| **模式** | 单 Agent 情感对话 |

**核心学习点**:
- 情感/陪伴型 Agent 的提示词设计
- 对话系统的记忆管理

**适合场景**: 想做 AI 陪伴/情感支持产品

---

### 6. 🎵 AI Music Generator

| 维度 | 详情 |
|------|------|
| **文件** | 单文件 Streamlit 应用 |
| **模型** | GPT-4o + 音乐生成 API |
| **工具** | MIDI 处理、音频合成 |
| **UI** | Streamlit + 音频播放 |
| **模式** | Agent → 音乐参数 → 生成 |

**核心学习点**:
- 创意 AI 应用的设计思路
- Agent 与专业 API 的集成

**适合场景**: 对 AI + 音乐/创意感兴趣的开发者

---

### 7. 🩻 AI Medical Imaging Agent

| 维度 | 详情 |
|------|------|
| **文件** | 单文件 Streamlit 应用 |
| **模型** | GPT-4o + 视觉能力 |
| **工具** | 医学影像处理 |
| **UI** | Streamlit + 图片分析 |
| **模式** | 多模态单 Agent |

**核心学习点**:
- 视觉 LLM 在专业领域的应用
- 高风险场景下的 Agent 设计考虑

**适合场景**: 对 AI + 医疗感兴趣的开发者

---

### 8. ✨ Gemini Multimodal Agent

| 维度 | 详情 |
|------|------|
| **文件** | 单文件 |
| **模型** | Gemini 2.5 Flash |
| **工具** | 无 |
| **UI** | Streamlit |
| **模式** | 单 Agent 多模态 |

**核心学习点**:
- Gemini 多模态能力（图片+文本+视频）
- Google 生态集成

**适合场景**: 想探索 Gemini 能力的开发者

---

## 🎯 本分类学习顺序建议

```
1. AI Travel Agent ──────── 理解 Agent 基本概念
         │
2. AI Blog to Podcast ───── 理解多步骤 Pipeline
         │
3. AI Data Analysis Agent ─ 理解 Agent 操作数据
         │
4. Gemini Multimodal Agent─ 探索多模态能力
         │
5-8. 按兴趣自选 ────────── Meme/Music/Medical/Breakup
```

---

## 🔗 相关链接

- 详见主 README 中的 Level 1 学习路线
- 所有项目在 `starter_ai_agents/` 目录下

---

> 📅 创建日期: 2026-06-10
