# Nexent CampusMind Agent Suite

项目标题：

```text
[重庆大学]+[20233689]+Nexent CampusMind Agent Suite — 高校学习科研与校园事务综合智能体
```

## 项目简介

Nexent CampusMind Agent Suite 是一个面向高校学生的综合型智能体项目。它不是只服务某一门课或某一个实验，而是把学生在大学阶段常见的学习、实验、科研、竞赛、就业和校园事务整合到同一个 Nexent 工作流中。

项目适合提交到 Nexent GitHub Discussions 的 `Show and tell` 分类，用于展示如何利用 Nexent 的知识库、文件解析、图片解析、多 Agent 协作和工具调用能力搭建一个可复用的校园智能体系统。

## 核心功能

CampusMind 覆盖 6 个主要场景：

1. 学业规划与课程学习
   - 根据培养方案、课程大纲、课表和考试安排生成学习计划。
   - 基于教材、PPT、笔记和错题整理复习提纲。
   - 输出周计划、考前冲刺计划和知识点清单。

2. 实验与报告辅助
   - 读取实验指导书、报告模板和评分标准。
   - 分析 CSV/XLSX 实验数据和波形、截图、图表。
   - 生成数据处理步骤、结果分析、误差分析和报告草稿。

3. 科研论文与文献阅读
   - 解析论文 PDF、笔记和研究方向说明。
   - 生成论文摘要、方法对比、创新点分析和阅读卡片。
   - 帮助整理综述提纲和研究问题列表。

4. 竞赛与项目管理
   - 根据竞赛通知、项目要求和队伍分工生成任务拆解。
   - 输出时间线、里程碑、材料清单和答辩准备提纲。
   - 帮助检查提交材料是否完整。

5. 就业与成长规划
   - 基于简历、岗位 JD、证书和项目经历生成简历修改建议。
   - 生成面试问题、STAR 回答草稿和能力差距分析。
   - 提供学习路线和项目补强建议。

6. 校园事务问答
   - 基于校历、办事指南、奖学金通知、社团通知等资料回答问题。
   - 帮助整理申请材料、流程节点和注意事项。
   - 对无法确定的事项提示用户核对官方来源。

## Agent 架构

主 Agent：

- `CampusMind Coordinator`

协作 Agent：

- `Academic Planner`：学习计划、课程复习、考试安排。
- `Lab Report Analyst`：实验数据、图像、报告生成。
- `Research Assistant`：论文阅读、文献综述、研究问题梳理。
- `Project Competition Coach`：竞赛项目拆解、材料准备、答辩辅助。
- `Career Growth Advisor`：简历、面试、能力成长。
- `Campus Affairs Navigator`：校园政策、办事流程、通知问答。
- `Quality Reviewer`：最终答案审查、资料溯源、缺失项提醒。

## 使用的 Nexent 能力

- Knowledge Base Search：检索上传的课程、实验、科研、校园资料。
- File Parsing：解析 PDF、DOCX、PPTX、XLSX、CSV、MD 等文件。
- Image Analysis：分析实验截图、波形图、课程图片和流程图。
- Multi-agent Collaboration：让不同子 Agent 负责不同场景。
- Tool-based Reasoning：通过工具处理数据和文件。
- Traceable Answer Generation：尽量给出知识库来源和依据。

## 仓库结构

```text
nexent-campusmind-agent/
├── README.md
├── LICENSE
├── .gitignore
├── agents/
│   └── campusmind_agent_suite.json
├── prompts/
│   ├── main_agent.md
│   ├── academic_planner.md
│   ├── lab_report_analyst.md
│   ├── research_assistant.md
│   ├── project_competition_coach.md
│   ├── career_growth_advisor.md
│   ├── campus_affairs_navigator.md
│   └── quality_reviewer.md
├── docs/
│   ├── nexent_setup_guide.md
│   ├── architecture.md
│   ├── demo_script.md
│   ├── github_discussion_submission.md
│   ├── upload_to_github.md
│   └── final_checklist.md
├── knowledge_base_samples/
│   ├── campus_affairs_faq.md
│   ├── course_learning_rubric.md
│   ├── experiment_report_template.md
│   ├── research_reading_template.md
│   ├── career_resume_template.md
│   ├── sample_schedule.csv
│   └── sample_lab_data.csv
├── scripts/
│   └── push_after_repo_created.ps1
└── demo/
    └── test_questions.md
```

## 在 Nexent 中复现

简要流程：

1. 新建知识库：`campusmind`
2. 上传 `knowledge_base_samples/` 中的样例文件，以及你自己的课程、实验、科研、校园通知资料。
3. 在 Agent Development 中创建主 Agent：`CampusMind Coordinator`
4. 将 `prompts/main_agent.md` 复制到主 Agent Prompt。
5. 创建各个协作 Agent，并分别复制 `prompts/` 下对应文件。
6. 给主 Agent 和需要的子 Agent 勾选工具：
   - `knowledge_base_search`
   - `analyze_text_file`
   - `analyze_image`
7. 把协作 Agent 加入主 Agent。
8. 使用 `demo/test_questions.md` 中的问题进行测试。

详细步骤见 [docs/nexent_setup_guide.md](docs/nexent_setup_guide.md)。

## GitHub Discussion 投稿

投稿文案见 [docs/github_discussion_submission.md](docs/github_discussion_submission.md)。

GitHub 上传步骤见 [docs/upload_to_github.md](docs/upload_to_github.md)。

建议分类：

```text
Show and tell
```

建议标题：

```text
[重庆大学]+[20233689]+Nexent CampusMind Agent Suite — 高校学习科研与校园事务综合智能体
```

## 项目边界

CampusMind 是学习与事务辅助工具，不替代学生独立完成作业、实验和论文。涉及考试、成绩、奖学金、培养方案、就业政策等重要事项时，应以学校官方平台和教师要求为最终依据。
