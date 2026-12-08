# QA STUDIO

**Knowledge-guided AI test design.** Describe your business in plain language; QA STUDIO drafts requirements, asks about what you left out, and proposes test cases. Each case cites the testing technique and source it came from, and nothing is used until a human approves it.

> **Status: design and specification phase (December 2026).** The SRS and the full UI design (23 screens, desktop, tablet and mobile) are done. Implementation has not started yet. Personal project for DevNest School, AI Driven Fullstack Bootcamp #3.

[ภาษาไทย](#ภาษาไทย) · [SRS v1.1](docs/QA_STUDIO_SRS_v1.0.md) · [Figma design](https://www.figma.com/design/QTY93GMQ5xp1OkiKjV4hOk/)

![AI proposes test cases grouped by requirement; the user selects them or asks for more](docs/images/ai-test-case-selection.png)

## The problem

Generic AI chat can write test cases quickly, but it guesses business rules it was never told, cites nothing, and writes expected results it cannot justify. A test case built on a guessed rule tests the wrong thing.

QA STUDIO constrains the model instead of trusting it:

- **Requirements first.** The AI turns a business description into draft requirements and acceptance criteria. When something is missing, it asks rather than inventing a rule (BR-35). Test cases are generated only from approved requirements (BR-10).
- **Every case is traceable.** Each test case records the requirement version, the skill (technique) version and the source section it used, such as *ISTQB CTFL §4.2.2 Boundary Value Analysis*. Expected results must come from the requirement or its acceptance criteria, never from the model (BR-36).
- **Humans approve.** AI output starts as a draft, passes automated validation, and waits for the project owner. The AI cannot approve its own work (BR-15).
- **Learning without fine-tuning.** Approved test cases become reusable patterns. Before reuse, each pattern is assessed for fit as Reuse, Adapt, Exclude, Conflict or Needs Clarification.

## Screens

| Draft requirements with clarifying questions | Project dashboard |
| --- | --- |
| ![AI drafts requirements and lists questions about missing business rules](docs/images/ai-requirement-draft.png) | ![Project dashboard with coverage, results and open bugs](docs/images/dashboard.png) |

| AI evaluation: guided AI against a baseline |
| --- |
| ![AI evaluation comparing knowledge-guided AI with a baseline prompt](docs/images/ai-evaluation.png) |

All 23 screens, including login, test execution, bug tracking, the pattern library, admin and responsive layouts, are in the [Figma file](https://www.figma.com/design/QTY93GMQ5xp1OkiKjV4hOk/).

## How the AI is guided

```mermaid
flowchart LR
    A[Business description] --> B[Draft requirements<br/>and clarifying questions]
    B -->|Owner approves| C[Select knowledge<br/>and skills]
    C --> D[Find patterns and<br/>assess applicability]
    D --> E[Claude generates<br/>draft test cases]
    E --> F[Validation:<br/>schema, citations,<br/>duplicates, conflicts]
    F -->|Owner approves| G[Manual test execution]
    G --> H[Bugs, retest, close]
    G --> I[Propose new pattern]
    I -->|Approved| D
```

The AI only uses knowledge an admin has reviewed and approved, and each source records its publisher, version, section and review date.

| Type | Sources |
| --- | --- |
| Test design | ISTQB CTFL v4.0.1 (EP, BVA, Decision Table, State Transition, Error Guessing, Checklist, ATDD, risk-based priority), ISTQB CTAL-TA v4.0 (pairwise) |
| AI behaviour | ISTQB CT-GenAI v1.1, NIST AI 600-1 |
| Security | OWASP ASVS 5.0.0 Level 1, OWASP Top 10:2025, OWASP Top 10 for LLM Applications 2025, OWASP WSTG v4.2, CWE Top 25 (2025) |
| Accessibility and privacy | WCAG 2.2, Thailand PDPA |
| Domain packs | E-commerce; Thai data formats (national ID checksum, phone numbers, Buddhist calendar years, Thai text search) |

Domain packs tell the AI *what* a kind of business usually needs tested and which questions to ask, but they never become expected results. Text inside uploaded documents is treated as data, not instructions, to guard against prompt injection (BR-53). The reasons for choosing each source, and for rejecting alternatives, are recorded in SRS section 4.2.

## Measuring the AI

Claude with a generic prompt is compared against Claude with QA STUDIO's knowledge, skills and patterns. Both use the same model, tasks and output schema. The evaluation set has 20 human-reviewed requirements across games, e-commerce, authentication and business workflows. Each is run three times per group, for 120 runs in total.

| Metric | Target |
| --- | --- |
| Correctness | ≥ 90% |
| Scenario coverage | ≥ 85% |
| Traceability to requirements | 100% |
| Knowledge selection precision and recall | ≥ 85% each |
| Pattern applicability accuracy | ≥ 85% |
| Expected results with no supporting requirement | 0 |

These are targets from the SRS. Results will be published here once the system is built.

## Tech stack (planned)

| Layer | Choice |
| --- | --- |
| Frontend | Next.js, TypeScript, Tailwind CSS, shadcn/ui, React Hook Form, Zod, TanStack Query |
| Backend | NestJS (modular monolith with a BFF), class-validator, Swagger |
| Data | PostgreSQL, Prisma |
| Auth | Auth.js, JWT, LINE Login |
| AI | Anthropic Claude API behind a provider adapter |
| Storage and notifications | Cloudflare R2 (private), LINE Messaging API |
| Testing | Jest, Supertest, Vitest |
| Hosting | Vercel (frontend), Render (backend) |

## Security by design

- Role and project isolation are enforced in the backend. Admins cannot read private projects automatically.
- Secrets stay on the server. Uploads are type- and size-checked and stored privately, with short-lived signed URLs.
- The MVP does not accept or run external source code. A sandboxed code-analysis pipeline is planned for a later phase.
- AI requests have token and budget limits, and every AI call records the model, requirement, knowledge, skill and pattern versions it used.

## Roadmap

- **P0 (MVP):** users and projects, requirements with versioning, test cases, manual execution, bugs, dashboard, knowledge base, skill library, patterns, AI generation and validation, AI evaluation, LINE notifications
- **P1:** pairwise test design, Playwright script generation, accessibility and PDPA test packs, bug-history analysis
- **P2:** automated testing in an isolated sandbox, limited to approved targets
- **Later:** source-code analysis and a local runner that keeps code on the user's machine

## Documents

- [Software Requirements Specification v1.1](docs/QA_STUDIO_SRS_v1.0.md) (Thai)
- [UI design in Figma](https://www.figma.com/design/QTY93GMQ5xp1OkiKjV4hOk/): 23 frames at 1440, 768 and 390 px

---

## ภาษาไทย

QA STUDIO เป็นเว็บแอปช่วยออกแบบ Test Case ด้วย AI ผู้ใช้เล่าธุรกิจเป็นภาษาธรรมดา ระบบร่าง Requirement และถามในจุดที่ยังไม่ชัด แล้วเสนอ Test Case ให้เลือกหรือขอเพิ่ม ทุกเคสอ้างอิงเทคนิคการทดสอบและแหล่งความรู้ที่ใช้ เช่น ISTQB และ OWASP และต้องผ่านการอนุมัติจาก Owner ก่อนนำไปทดสอบ

**สถานะ:** อยู่ในขั้นออกแบบและจัดทำ SRS (ธันวาคม 2569) ยังไม่เริ่มพัฒนา เป็น Personal Project ของ DevNest School หลักสูตร AI Driven Fullstack Bootcamp รุ่นที่ 3

- [Software Requirements Specification (SRS) ฉบับ 1.1](docs/QA_STUDIO_SRS_v1.0.md)
- [ไฟล์ออกแบบ Figma](https://www.figma.com/design/QTY93GMQ5xp1OkiKjV4hOk/)

ผู้จัดทำ: พลาธิป ปะลาวัน ([Palatip18](https://github.com/Palatip18))
