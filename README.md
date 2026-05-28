# Nexent CampusMind Agent Suite

## Overview

Nexent CampusMind Agent Suite is a comprehensive campus-oriented agent project for university students. Instead of focusing on a single course or lab, it brings together common student workflows including course learning, lab reports, research paper reading, competition projects, career preparation, and campus affairs.

This project demonstrates how to build a reusable campus agent system with Nexent by combining knowledge bases, file parsing, image analysis, multi-agent collaboration, and tool-based reasoning.

## Core Features

CampusMind covers six main scenarios:

1. Academic planning and course learning
   - Generate study plans from curriculum plans, course syllabi, timetables, and exam schedules.
   - Summarize review outlines from textbooks, slides, notes, and mistake records.
   - Produce weekly plans, exam sprint plans, and knowledge-point checklists.

2. Lab report assistance
   - Read lab manuals, report templates, and grading rubrics.
   - Analyze CSV/XLSX lab data, waveforms, screenshots, and charts.
   - Generate data-processing steps, result analysis, error analysis, and report drafts.

3. Research paper reading
   - Parse paper PDFs, reading notes, and research-topic descriptions.
   - Generate paper summaries, method comparisons, novelty analysis, and reading cards.
   - Help organize literature review outlines and research questions.

4. Competition and project management
   - Break down tasks from competition notices, project requirements, and team roles.
   - Produce timelines, milestones, material checklists, and defense-preparation outlines.
   - Check whether submission materials are complete.

5. Career and growth planning
   - Improve resumes based on resumes, job descriptions, certificates, and project experience.
   - Generate interview questions, STAR answer drafts, and skill-gap analysis.
   - Provide learning paths and project improvement suggestions.

6. Campus affairs Q&A
   - Answer questions based on school calendars, service guides, scholarship notices, and student-organization notices.
   - Organize application materials, process steps, and important reminders.
   - Remind users to verify uncertain items with official sources.

## Agent Architecture

Main agent:

- `CampusMind Coordinator`

Collaborative agents:

- `Academic Planner`: study plans, course review, and exam preparation.
- `Lab Report Analyst`: lab data, image analysis, and report generation.
- `Research Assistant`: paper reading, literature review, and research-question organization.
- `Project Competition Coach`: competition project breakdown, material preparation, and defense support.
- `Career Growth Advisor`: resume improvement, interview preparation, and growth planning.
- `Campus Affairs Navigator`: campus policies, service workflows, and notice-based Q&A.
- `Quality Reviewer`: final answer review, source tracing, and missing-item checks.

## Nexent Capabilities Used

- Knowledge Base Search: retrieve uploaded course, lab, research, and campus materials.
- File Parsing: parse PDF, DOCX, PPTX, XLSX, CSV, MD, and other files.
- Image Analysis: analyze lab screenshots, waveforms, course images, and flowcharts.
- Multi-agent Collaboration: assign different scenarios to specialized sub-agents.
- Tool-based Reasoning: process data and documents through tools.
- Traceable Answer Generation: provide source-grounded answers whenever possible.

## Repository Structure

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
│   └── final_checklist.md
├── knowledge_base_samples/
│   ├── campus_affairs_faq.md
│   ├── course_learning_rubric.md
│   ├── experiment_report_template.md
│   ├── research_reading_template.md
│   ├── career_resume_template.md
│   ├── sample_schedule.csv
│   └── sample_lab_data.csv
└── demo/
    └── test_questions.md
```

## Reproduce in Nexent

Basic workflow:

1. Import `agents/campusmind_agent_suite.json` in Nexent to create the main agent `校园智伴助手`.
2. Check the imported model configuration. If the target environment does not have the same model, select an available large language model.
3. Create a knowledge base named `campusmind`, then upload the sample files in `knowledge_base_samples/` and your own course, lab, research, and campus-notice materials.
4. Check the main agent's tool configuration. At minimum, enable tools for file reading, image analysis, and knowledge-base search.
5. For the full multi-agent version, create the collaborative agents from the prompt files in `prompts/` and bind them to the main agent.
6. Test the setup with the questions in `demo/test_questions.md`.

Detailed setup steps are available in [docs/nexent_setup_guide.md](docs/nexent_setup_guide.md).

## Project Boundary

CampusMind is a learning and campus-affairs assistant. It does not replace students' independent completion of assignments, lab work, or papers. For important matters such as exams, grades, scholarships, curriculum plans, and career policies, official university platforms and teacher requirements should be treated as the final authority.
