<div align="center">

# Berkeley Navigator

**An AI course-enrollment copilot for UC Berkeley undergraduates, grounded in official sources and student experience**

`Product discovery` · `0→1 MVP` · `LLM tool calling` · `FastAPI` · `PostgreSQL`

*Independent student project · Not affiliated with or endorsed by UC Berkeley*

</div>

<p align="center">
  <img src="assets/screenshots/00-ai-answer-cs189.png" width="860" alt="Berkeley Navigator: student profile and a cited AI answer about CS 189">
</p>

## 1. Product Overview

**Problem.** Much of what makes a course the right choice isn't in official documents: the real preparation, the usual sequence, whether a prerequisite is enforced. Students learn it from friends. Those without that network, especially early-stage and transfer students, often learn it too late.

**Product.** A chat assistant for course decisions. Each answer combines three kinds of knowledge and keeps them apart:

| Official | Student experience | Personal fit |
|---|---|---|
| Catalog requirements, class schedule, department enrollment policy | Student course guides, grade data, instructor course sites | The student's completed courses, year, major and goals |

Every fact links to its source. **Scope (v0.1):** Computer Science, Data Science and Statistics courses, plus related supporting courses.

## 2. My Role & Product Discovery

**Role:** Founder & product lead. I ran the user research, defined the product direction, MVP scope and requirements, and directed AI-assisted engineering, setting acceptance criteria and reviewing the implementation and test results.

**Discovery**
- Interviewed **3 Berkeley undergraduates and 1 sociology PhD student** and synthesized the findings, tagging each claim by evidence strength.
- Narrowed a broad question about student connection and well-being to **course and major decisions**: they come up at a clear moment every enrollment period, the evidence was consistent, and an MVP could test them within one to two months.
- **Core insight:** the gap wasn't access to course information. It was *unwritten* knowledge (real preparation, sequencing, enforcement), which tends to arrive late and depends on who you know.
- The sample was small, so these are early signals. The MVP is the tool for validating them.

**Key product decisions**

| Insight | Decision |
|---|---|
| Official info alone wasn't enough; peer knowledge filled the gaps | Make student experience a core part of every answer, clearly labeled as non-official |
| Students need advice that fits their own situation | Lightweight editable profile instead of CalNet login or transcript upload, so no sensitive data is collected |
| Wrong academic advice is costly | Cite every fact, keep official wording verbatim, return "unknown" instead of guessing, never imply seat availability |

## 3. Current Features & Product Demo

**What works today**
- **Multi-turn chat** personalized by the student's profile
- **Official knowledge:** catalog requirements with their AND/OR logic kept verbatim, the class schedule (Spring 2027), and department enrollment policies
- **Student experience:** student course guides, grade data and instructor course sites, each labeled with its source, scope and date
- **Prerequisite checker** that evaluates the student's profile against the nested requirement rules and returns *satisfied*, *not satisfied* or *unknown*
- **Source link on every fact**, with a records-only fallback when the AI model is unavailable
- **Privacy by design:** profile and chat live only in the browser tab; no accounts or student database

**Demo:** *"I haven't taken CS 70. Should I take CS 189 next semester?"* asked by a junior Data Science transfer student (screenshot above). The answer recommends waiting and explains why in four cited layers: **the official requirement** (consent of instructor is the alternative path), **how strictly it's enforced**, **major restrictions on enrollment**, and **the preparation students and instructors expect**.

<table>
<tr>
<td align="center" valign="top" width="50%"><b>Official requirement + prerequisite check</b><br><img src="assets/screenshots/02-prerequisite-check-cs189.png" width="360" alt="CS 189 official prerequisite and three-valued check"></td>
<td align="center" valign="top" width="50%"><b>Student experience, labeled by source and date</b><br><img src="assets/screenshots/03-student-experience-cs189.png" width="360" alt="CS 189 student experience records"></td>
</tr>
</table>

## 4. Technical Architecture & Tech Stack

```mermaid
flowchart LR
    UI["Browser UI<br/>chat + profile<br/>(session-only)"] --> API["FastAPI<br/>answer loop"]
    API <--> LLM["LLM via adapter<br/>DeepSeek · OpenAI-compatible · Gemini"]
    LLM -. "tool calls" .-> TOOLS["6 read-only tools<br/>+ prerequisite evaluator"]
    TOOLS --> DB[("PostgreSQL<br/>published views<br/>full-text search")]
    API --> CHECK["Citation check<br/>keeps only retrieved<br/>sources & URLs"] --> UI
    PIPE["Data pipeline<br/>collect → validate → review → publish"] --> DB
```

| Layer | Stack |
|---|---|
| Frontend | Vanilla HTML / CSS / JavaScript (ES modules) |
| Backend | Python, FastAPI, Pydantic |
| Data | PostgreSQL (Supabase) with full-text search; versioned, source-linked records; audit log on edits |
| AI | Model-agnostic adapter with native tool calling: any OpenAI-compatible API (currently DeepSeek) or Google Gemini |
| Quality | pytest against real PostgreSQL; GitHub Actions CI |

**Engineering highlights**
- **Grounded answers:** the model gets facts only through read-only tools; the server drops any citation or URL that wasn't retrieved in that turn.
- **Three-valued prerequisite logic:** uncheckable conditions (consent, grades, "equivalent background") become *unknown*, never a false *not satisfied*.
- **Swappable models:** one answer loop, per-provider adapters, retries and a fallback model.
- **Security:** no model access to the database or write tools; read-only DB role; keys stay server-side.

## 5. Verified Results & Current Product Stage

| Result | Detail |
|---|---|
| **Working prototype** | End-to-end: profile → chat → tool calls → cited answer, running locally with a live LLM |
| **Knowledge base** | 51 catalog courses · 55 Spring 2027 class sections · 87 student-experience and policy records |
| **Automated tests** | 103 passed, 2 skipped (the opt-in live-API tests); CI passing on every push and PR |
| **Live LLM tool calling** | Verified with Gemini (automated live test) and DeepSeek (manual local session) |

**Current stage: working prototype, preparing for the first interviewee test.**
- No user testing has taken place yet, so no user numbers or outcomes are claimed.
- Course data has been checked against official sources by an AI review pass; human spot-checks are pending.
- Cloud deployment is prepared but not live yet.

---

<sub>This public repository is a portfolio overview. Development happens in a separate private repository. Interview materials, credentials and internal documents are not included.</sub>
