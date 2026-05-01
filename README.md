# Dev-Agent Pro: Enterprise-grade Autonomous Code Refactoring Multi-Agent System

**Dev-Agent Pro** 是一款基于大语言模型（LLM）驱动的自愈式研发效能工具。它通过多智能体协作（Multi-Agent Orchestration）和长链条逻辑推理（Long-chain Reasoning），实现了从 Bug 定位、代码修复、单元测试到 PR 提交的全自动化闭环。

## 🚀 核心架构 (Core Architecture)

本项目采用了 **Planner-Executor-Reviewer** 架构，解决了单次模型调用（Zero-shot）在处理复杂软件工程问题时的局限性：

- **Planner Agent**: 基于 Chain-of-Thought (CoT) 将复杂修复任务拆解为子任务。
- **Coder Agent**: 集成 LSP (Language Server Protocol) 进行仓库级代码改写。
- **Self-Correction Loop**: 自动捕获编译/测试报错，通过自反思机制（Self-Reflection）进行多轮迭代修复。

## 📊 落地成果 (Achievements)

- **Token 吞吐量**: 每日处理量达 1,000 万级，支撑大规模代码库全量扫描。
- **修复率**: 针对规范性、安全性 Bug 的自主修复率达 85% 以上。
- **效率提升**: 将 MTTR（平均故障修复时间）从小时级降至分钟级。

---

## 🔒 声明 (Disclaimer)

由于本项目涉及企业内部核心业务逻辑及私有基础设施配置，**本仓库仅展示系统 UI 逻辑与模拟运行演示 (Mock Demo)**。核心推理引擎与 Agent 调度代码已进行私有化部署。

## 🛠️ 如何运行 Demo

1. 安装依赖: `pip install -r requirements.txt`
2. 启动服务: `streamlit run app.py`
3. 访问浏览器显示的本地地址即可查看 Agent 工作流演示。