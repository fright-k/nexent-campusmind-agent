# Nexent 配置指南

本文档说明如何把本仓库中的项目配置到 Nexent 中。

## 1. 导入主智能体

进入 Nexent 的 `Agent Development / Agent 开发` 页面，点击 `Import Agent / 导入智能体`。

选择本仓库中的文件：

```text
agents/campusmind_agent_suite.json
```

该文件来自 Nexent 导出的官方 JSON 结构，用于创建主智能体：

```text
校园智伴助手
```

导入后需要检查以下内容：

- 大语言模型是否可用。如果当前环境没有同名模型，请重新选择可用模型。
- 工具是否完整。至少需要文件读取、图片分析和知识库检索相关工具。
- 知识库不会随 JSON 自动导入，需要按后续步骤单独创建和上传。
- 协作智能体不会随当前 JSON 自动创建，如需完整多 Agent 版本，请按第 5 步手动创建。

## 2. 创建知识库

进入 Nexent 的 `Knowledge Base / 知识库` 页面，点击 `Create Knowledge Base / 创建知识库`。

推荐名称：

```text
campusmind
```

知识库摘要建议填写：

```text
高校学习科研与校园事务综合知识库，包含课程大纲、实验资料、论文模板、竞赛通知、简历模板、校园政策和个人计划等资料。主要用于支持学业规划、实验报告、科研阅读、竞赛项目、就业成长和校园事务问答。
```

## 3. 上传知识库文件

先上传本仓库的样例文件：

```text
knowledge_base_samples/campus_affairs_faq.md
knowledge_base_samples/course_learning_rubric.md
knowledge_base_samples/experiment_report_template.md
knowledge_base_samples/research_reading_template.md
knowledge_base_samples/career_resume_template.md
knowledge_base_samples/sample_schedule.csv
knowledge_base_samples/sample_lab_data.csv
```

然后上传你自己的资料，例如：

```text
课程大纲.pdf
课程 PPT.pptx
课堂笔记.docx
实验指导书.pdf
实验报告模板.docx
实验数据.csv
实验截图.png
论文 PDF.pdf
竞赛通知.pdf
简历.docx
岗位 JD.txt
校历.pdf
奖学金通知.pdf
```

上传后等待文件状态变成 `Ready / 就绪`。

## 4. 检查主 Agent

导入后主 Agent 名称应为：

```text
校园智伴助手
```

如果导入失败，可以手动创建主 Agent，并使用以下信息：

名称：

```text
校园智伴助手
```

描述：

```text
面向高校学生的综合型校园智能体，负责协调学习规划、实验报告、科研论文、竞赛项目、就业成长和校园事务等子 Agent，基于知识库和文件解析工具生成结构化、可追溯的回答。
```

Prompt：

复制 `prompts/main_agent.md` 的全部内容。

## 5. 创建协作 Agent

继续在 Agent 开发页面创建以下协作 Agent。

| Agent 名称 | Prompt 文件 | 主要用途 |
| --- | --- | --- |
| Academic Planner | `prompts/academic_planner.md` | 学业规划、复习计划、课程学习 |
| Lab Report Analyst | `prompts/lab_report_analyst.md` | 实验数据、图片分析、报告生成 |
| Research Assistant | `prompts/research_assistant.md` | 论文阅读、文献综述、科研思路 |
| Project Competition Coach | `prompts/project_competition_coach.md` | 竞赛项目、任务拆解、答辩准备 |
| Career Growth Advisor | `prompts/career_growth_advisor.md` | 简历优化、面试准备、能力规划 |
| Campus Affairs Navigator | `prompts/campus_affairs_navigator.md` | 校园政策、办事流程、通知问答 |
| Quality Reviewer | `prompts/quality_reviewer.md` | 最终答案审查、缺失项和风险检查 |

每个协作 Agent 的描述可以直接使用 Prompt 文件开头的第一段。

## 6. 选择工具

在每个 Agent 的 `Select Tools / 选择工具` 中，推荐配置：

主 Agent：

```text
knowledge_base_search
analyze_text_file
analyze_image
```

Academic Planner：

```text
knowledge_base_search
analyze_text_file
```

Lab Report Analyst：

```text
knowledge_base_search
analyze_text_file
analyze_image
```

Research Assistant：

```text
knowledge_base_search
analyze_text_file
```

Project Competition Coach：

```text
knowledge_base_search
analyze_text_file
```

Career Growth Advisor：

```text
knowledge_base_search
analyze_text_file
```

Campus Affairs Navigator：

```text
knowledge_base_search
analyze_text_file
```

Quality Reviewer：

```text
knowledge_base_search
```

如果工具配置中需要选择知识库，请选择：

```text
campusmind
```

## 7. 绑定协作 Agent

回到主 Agent `校园智伴助手`，在 `Collaborative Agent / 协作 Agent` 中添加：

```text
Academic Planner
Lab Report Analyst
Research Assistant
Project Competition Coach
Career Growth Advisor
Campus Affairs Navigator
Quality Reviewer
```

## 8. 测试

使用 `demo/test_questions.md` 中的问题进行测试。

推荐先测这条综合问题：

```text
请根据我上传的课程安排、实验报告模板和竞赛通知，帮我生成本周学习计划、实验报告待办清单和竞赛项目时间线，并检查哪些资料还缺失。
```

如果回答能做到以下几点，说明配置基本可用：

- 能识别不同任务类型
- 会调用或体现不同协作 Agent 的能力
- 能引用知识库资料
- 会指出资料缺失
- 输出结构清晰、可执行

## 9. 截图建议

提交 GitHub Discussion 时建议准备 4 张截图：

1. 知识库页面：显示 `campusmind` 和上传文件。
2. 主 Agent 配置页：显示 Prompt 和工具。
3. 协作 Agent 配置页：显示多 Agent 结构。
4. 对话效果页：显示一次综合任务的完整输出。

截图不需要上传到本仓库，可以直接在 GitHub Discussion 中粘贴。
