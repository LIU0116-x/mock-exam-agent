# MockExam-Agent

**MockExam-Agent** is an AI-powered revision workflow that converts lecture notes, tutorial materials, and course summaries into structured mock exam questions, detailed answer explanations, and exam-focused knowledge summaries.

> 中文简介：MockExam-Agent 是一个面向考试复习的 AI Agent 项目，用于把 lecture notes、tutorial materials 和课程复习资料转化为模拟考试题、详细解析、错误选项分析和知识点总结。

---

## 1. Core Problem

Students often understand lecture notes when reading them, but they may not know how those concepts will appear in an exam. They may also struggle to identify why incorrect options are wrong, which concepts are commonly confused, and how to transfer knowledge from notes to exam-style questions.

This project addresses the following pain points:

- Passive revision: students read notes but do not actively test themselves.
- Unclear exam focus: students may not know which concepts are likely to be assessed.
- Weak error analysis: students often know the correct answer but cannot explain why other options are wrong.
- Knowledge gaps: students may overestimate their understanding until they attempt exam-style questions.
- Lack of structured feedback: revision is often not linked to clear knowledge-point summaries.

---

## 2. Agent Workflow

MockExam-Agent uses a multi-agent workflow rather than a single AI response.

### 2.1 Content Analyzer Agent

Extracts examinable concepts from course materials, including:

- key definitions
- mechanisms
- formulas
- experimental procedures
- comparison points
- common misconceptions

### 2.2 Question Generator Agent

Generates exam-style questions based on extracted knowledge points, such as:

- multiple-choice questions
- short-answer questions
- mechanism questions
- application-based questions
- mixed-difficulty practice questions

### 2.3 Examiner Agent

Reviews the generated questions from an examiner's perspective. It checks whether:

- the question is aligned with the course content
- the tested concept is clear
- the distractor options are reasonable
- the question is not too easy or too far beyond the course scope

### 2.4 Solution Agent

Provides detailed answers and explains:

- why the correct answer is correct
- why each incorrect option is wrong
- what reasoning process should be used
- what exam trap the question is testing

### 2.5 Knowledge Summary Agent

Summarizes each question into:

- core exam point
- common confusion
- revision reminder
- related concepts
- suggested follow-up practice

---

## 3. Reasoning Chain

The workflow follows this long-chain reasoning process:

```text
Course materials
→ Key knowledge extraction
→ Mock question generation
→ Examiner-style review
→ Detailed answer explanation
→ Incorrect option analysis
→ Knowledge-point summary
→ Revision feedback
```

---

## 4. Expected Outcomes

This project aims to:

- improve revision efficiency
- convert passive reading into active testing
- identify knowledge gaps earlier
- strengthen exam-oriented thinking
- improve understanding of why incorrect answers are wrong
- support repeated practice across different difficulty levels

---

## 5. Example Use Case

For an organic chemistry topic such as E1/E2 reactions, the workflow can:

1. extract the key concepts from lecture notes;
2. generate multiple-choice and mechanism questions;
3. check whether the questions test stereochemistry, leaving group ability, base strength, and substrate structure;
4. provide detailed explanations for the correct answer and all distractors;
5. summarize the core exam point and common traps.

---

## 6. Repository Structure

```text
mock-exam-agent/
│
├── README.md
├── LICENSE
├── prompts/
│   ├── content_analyzer_prompt.md
│   ├── question_generator_prompt.md
│   ├── examiner_agent_prompt.md
│   ├── solution_agent_prompt.md
│   └── knowledge_summary_prompt.md
│
├── examples/
│   ├── sample_lecture_notes.md
│   ├── generated_mock_exam.md
│   └── answer_explanations.md
│
├── workflow/
│   └── agent_workflow.md
│
└── docs/
    └── project_description.md
```

---

## 7. Academic Integrity Note

This project is designed as a revision and learning-support tool. Users should only upload materials they are allowed to use and should not upload copyrighted course materials publicly without permission. The examples in this repository are simplified demonstration materials created for this project.
