# Chatbot-for-Credit-for-Prior-Learning-CPL-

## Credit for Prior Learning (CPL) AI Assistant

This project presents an AI-powered Credit for Prior Learning (CPL) Assistant built using IBM watsonx technologies. The goal of the system is to simplify and accelerate the traditionally manual CPL evaluation process for students, faculty, and academic institutions.

The assistant guides students through eligibility checks, portfolio preparation, and documentation requirements while providing faculty with structured, AI-generated summaries to support consistent decision-making. The solution demonstrates a real-world application of generative AI in higher education and aligns with IBM SkillsBuild and enterprise GenAI use cases 

---

## System Architecture and Interface Design

![Image](https://developer.ibm.com/developer/default/learningpaths/get-started-watson-assistant/configure-and-deploy/images/after-customize.png?utm_source=chatgpt.com)

![Image](https://developer.ibm.com/developer/default/learningpaths/get-started-watson-assistant/preview-and-test-your-assistant/images/setting-sample-website.png?utm_source=chatgpt.com)

The front-end experience is powered by IBM watsonx Assistant and embedded into a web interface. Students interact with a guided conversational workflow that dynamically collects information about prior coursework, professional experience, and supporting documents.

The assistant is designed to:

* Ask structured, context-aware questions
* Guide users step-by-step through the CPL process
* Reduce ambiguity in eligibility requirements
* Improve accessibility through conversational UX

---

## Prompt Engineering and LLM Configuration

![Image](https://dataplatform.cloud.ibm.com/docs/api/content/wsj/getting-started/images/wx-prompt-structured.png?context=wx\&locale=en\&utm_source=chatgpt.com)

![Image](https://dataplatform.cloud.ibm.com/docs/api/content/wsj/getting-started/images/wx-sample-prompt-output-new-model.png?context=wx\&locale=en\&utm_source=chatgpt.com)

Custom prompt templates were created in IBM watsonx AI Studio using structured prompting. These prompts support course-specific waiver evaluations and introduction generation for CPL submissions.

Key aspects include:

* Few-shot examples to improve consistency
* Controlled decoding with temperature, top-p, and repetition penalty tuning
* Guardrails enabled to reduce hallucinations
* Prompt versioning for iterative refinement

---

## Development Workflow and Asset Management

![Image](https://dataplatform.cloud.ibm.com/docs/api/content/wsj/model/images/wos-run-eval-asset.png?context=wx\&locale=en\&utm_source=chatgpt.com)

![Image](https://dataplatform.cloud.ibm.com/docs/api/content/wsj/getting-started/images/e2e-sample-project.png?context=wx\&locale=en\&utm_source=chatgpt.com)

The project is organized within a watsonx project workspace, allowing modular development and collaboration across team roles. Prompt templates, data assets, and configuration files are centrally managed to support reproducibility and scalability.

Team responsibilities included:

* UI/UX and conversation design
* LLM training and tuning
* Data capture and management
* Project planning, milestones, and delivery tracking

---

## Problem Statement

The existing CPL process is highly manual and inefficient:

* A single CPL request can take 5–7 days to process
* Students struggle to understand requirements
* Faculty evaluations can be inconsistent
* Administrative workload is high

This project addresses these challenges by introducing an AI-guided workflow that standardizes inputs and accelerates decision support 

---

## Solution Overview

The CPL Assistant provides:

* Guided portfolio creation for students
* Automated eligibility analysis
* AI-generated summaries for faculty reviewers
* Consistent, explainable decision inputs

The conversational flow ensures students submit complete and relevant information while reducing back-and-forth communication.

---

## Business Impact

For students:

* Clear guidance on CPL eligibility
* Reduced confusion around documentation
* Faster feedback and outcomes

For faculty:

* Immediate AI-generated summaries
* More consistent evaluation inputs
* Reduced manual review time

For institutions:

* Improved operational efficiency
* Scalable academic AI framework

For IBM:

* A strong real-world GenAI case study
* Validation of watsonx Assistant, AI Studio, and RAG workflows 

---

## Risks and Mitigation

Key risks and mitigations implemented:

* Data privacy handled via RBAC, logging, and secure storage
* Hallucination reduced using RAG constraints and prompt rules
* Knowledge drift managed through curriculum-based update triggers
* Adoption challenges addressed with onboarding guidance

---

## Future Enhancements

Planned next steps include:

* Direct frontend integration with vector databases such as Milvus
* Integration with real-world skill extraction APIs
* Human-in-the-loop override for faculty
* Expansion to additional academic programs
* Multilingual and voice-first capabilities

---

## Tech Stack

* IBM watsonx Assistant
* IBM watsonx AI Studio
* Structured prompt templates
* Retrieval-augmented generation (RAG)
* Web-based conversational UI
