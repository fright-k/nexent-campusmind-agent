# 项目架构

CampusMind 采用“主 Agent 协调 + 多协作 Agent 分工 + 知识库增强 + 工具解析”的结构。

## 1. 总体结构

```text
用户问题
  |
  v
CampusMind Coordinator
  |
  +-- Academic Planner
  +-- Lab Report Analyst
  +-- Research Assistant
  +-- Project Competition Coach
  +-- Career Growth Advisor
  +-- Campus Affairs Navigator
  +-- Quality Reviewer
  |
  v
结构化答案 + 资料依据 + 待补充信息 + 下一步建议
```

## 2. 知识库层

知识库 `campusmind` 负责存储：

- 课程资料：课程大纲、PPT、笔记、考试安排。
- 实验资料：实验指导书、报告模板、评分标准、实验数据。
- 科研资料：论文 PDF、阅读笔记、课题说明。
- 竞赛资料：竞赛通知、评分标准、申报书模板。
- 就业资料：简历、岗位 JD、项目经历。
- 校园事务资料：校历、通知、办事指南、政策文件。

## 3. 工具层

推荐使用：

- `knowledge_base_search`：负责资料检索和依据提取。
- `analyze_text_file`：负责文档、表格和文本解析。
- `analyze_image`：负责截图、波形图、图表和图片资料解析。

## 4. Agent 分工

| Agent | 输入 | 输出 |
| --- | --- | --- |
| CampusMind Coordinator | 用户问题、子 Agent 结果 | 最终综合回答 |
| Academic Planner | 课程资料、考试安排 | 学习计划、复习提纲 |
| Lab Report Analyst | 实验资料、数据、图片 | 数据分析、报告草稿 |
| Research Assistant | 论文、笔记、课题 | 阅读卡片、综述提纲 |
| Project Competition Coach | 竞赛通知、项目要求 | 任务拆解、时间线 |
| Career Growth Advisor | 简历、岗位 JD | 简历建议、面试准备 |
| Campus Affairs Navigator | 校园通知、政策 | 办事流程、材料清单 |
| Quality Reviewer | 候选答案、资料依据 | 风险检查、修改建议 |

## 5. 典型执行流程

### 综合任务

用户输入：

```text
请帮我安排本周学习任务，同时检查实验报告和竞赛项目还有哪些材料没准备好。
```

执行：

1. 主 Agent 识别为跨场景任务。
2. 调用 Academic Planner 生成学习计划。
3. 调用 Lab Report Analyst 检查实验报告材料。
4. 调用 Project Competition Coach 检查竞赛项目材料。
5. 调用 Quality Reviewer 审查输出。
6. 主 Agent 汇总为最终答案。

### 实验任务

用户输入：

```text
请分析我上传的实验数据和波形截图，生成结果分析和误差分析。
```

执行：

1. Lab Report Analyst 检索实验指导书和评分标准。
2. 使用文件解析工具读取数据。
3. 使用图片解析工具分析波形。
4. 生成结果分析、误差分析和报告片段。
5. Quality Reviewer 检查是否缺少公式、单位和图像依据。

## 6. 项目亮点

- 场景覆盖广：学习、实验、科研、竞赛、就业、校园事务。
- 符合 Nexent 特点：零代码 Agent、知识库、工具、多 Agent 协作。
- 可复现：所有 Prompt、样例知识库和测试问题都放在仓库中。
- 可扩展：后续可以接入日历、待办、邮件、GitHub、文献检索等 MCP 工具。
