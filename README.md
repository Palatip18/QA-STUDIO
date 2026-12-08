# QA STUDIO

**Knowledge-guided AI test design.** Describe your business in plain language; QA STUDIO drafts requirements, asks about what you left out, and proposes test cases. Each case cites the testing technique and source it came from, and nothing is used until a human approves it.

> **Status: design and specification phase (December 2026).** SRS v1.2 is approved and the Phase 1 scope is frozen. The UI design has 23 screens for desktop, tablet and mobile. Some screens (discovery, test selection and requirement drafting) still show the earlier requirements-first flow and are being updated to the AI-first workflow. Implementation has not started yet. Personal project for DevNest School, AI Driven Fullstack Bootcamp #3.

[ภาษาไทย](#ภาษาไทย) · [SRS v1.2](docs/QA_STUDIO_SRS_v1.0.md) · [Figma design](https://www.figma.com/design/QTY93GMQ5xp1OkiKjV4hOk/)

![AI proposes test cases grouped by requirement; the user selects them or asks for more](docs/images/ai-test-case-selection.png)

## The problem

Generic AI chat can write test cases quickly, but it guesses business rules it was never told, cites nothing, and writes expected results it cannot justify. A test case built on a guessed rule tests the wrong thing.

QA STUDIO constrains the model instead of trusting it:

- **Start from a description, not a form.** You describe the business or feature; no project or requirement has to exist first. The AI separates what you said from its own assumptions, asks about the gaps, and proposes candidate test cases you can select, edit, delete or ask more of.
- **Requirements before real test cases.** From the facts you confirmed, the AI builds draft requirements and acceptance criteria. It asks rather than inventing a rule (BR-35). Candidates become test cases only once the owner approves those requirements (BR-10, BR-59).
- **Every case is traceable.** Each test case records the requirement version, the skill (technique) version and the source section it used, such as *ISTQB CTFL §4.2.2 Boundary Value Analysis*. Expected results must come from the requirement or its acceptance criteria, never from the model (BR-36).
- **Humans approve.** AI output starts as a draft, passes automated validation, and waits for the project owner. The AI cannot approve its own work (BR-15).
- **Learning without fine-tuning.** Approved test cases become reusable patterns, and what users select, edit and reject turns into improvement proposals. Nothing changes until someone with the right role approves it.

## Screens

| Draft requirements with clarifying questions | Project dashboard |
| --- | --- |
| ![AI drafts requirements and lists questions about missing business rules](docs/images/ai-requirement-draft.png) | ![Project dashboard with coverage, results and open bugs](docs/images/dashboard.png) |

| AI evaluation: guided AI against a baseline |
| --- |
| ![AI evaluation comparing knowledge-guided AI with a baseline prompt](docs/images/ai-evaluation.png) |

All 23 screens, including login, test execution, bug tracking, the pattern library, admin and responsive layouts, are in the [Figma file](https://www.figma.com/design/QTY93GMQ5xp1OkiKjV4hOk/). The screens above and some in Figma still follow the earlier requirements-first flow and are being updated to the AI-first workflow in SRS v1.2.

## How the AI is guided

```mermaid
flowchart LR
    A[Business description] --> B[Discovery: context, risks,<br/>clarifying questions]
    B -->|User confirms facts| C[Select knowledge,<br/>skills and patterns]
    C --> D[Candidate test cases]
    D -->|User selects, edits,<br/>asks for more| E[Requirement Builder]
    E -->|Owner approves| F[Draft test cases<br/>and validation]
    F -->|Owner approves| G[Manual test execution]
    G --> H[Bugs, retest, close]
    G --> I[Propose new pattern]
    I -->|Approved| C
```

The AI only uses approved knowledge, at five levels: general standards, business domain, feature, project-specific facts and verified test patterns. Each item is checked for fit before use, and when no domain pack matches, the AI falls back to general knowledge and asks more questions. Each source records its publisher, version, section and review date.

| Type | Sources |
| --- | --- |
| Test design | ISTQB CTFL v4.0.1 (EP, BVA, Decision Table, State Transition, Error Guessing, Checklist, ATDD, risk-based priority), ISTQB CTAL-TA v4.0 (pairwise) |
| AI behaviour | ISTQB CT-GenAI v1.1, NIST AI 600-1 |
| Security | OWASP ASVS 5.0.0 Level 1, OWASP Top 10:2025, OWASP Top 10 for LLM Applications 2025, OWASP WSTG v4.2, CWE Top 25 (2025) |
| Accessibility and privacy | WCAG 2.2, Thailand PDPA |
| Domain packs | E-commerce; Thai data formats (national ID checksum, phone numbers, Buddhist calendar years, Thai text search) |

Domain packs tell the AI *what* a kind of business usually needs tested and which questions to ask, but they never become expected results. Text inside uploaded documents is treated as data, not instructions, to guard against prompt injection (BR-53). The reasons for choosing each source, and for rejecting alternatives, are recorded in SRS section 4.2.

## Measuring the AI

Phase 1 compares a plain prompt with Claude guided by knowledge and skills. Patterns are not part of Phase 1. In Phase 2, an ablation study separates what each part adds: a plain prompt, then knowledge, then knowledge and skills, then the full system with patterns. All four groups use the same model, tasks and output schema. The evaluation set has 20 human-reviewed business descriptions across games, e-commerce, authentication and business workflows, each with a scripted answer key for the AI's questions. Phase 1 runs the plain prompt and the knowledge-and-skills group on 10 of these, twice each (40 runs). Phase 2 runs all four groups on all 20, three times each (240 runs). Rule-based checks score every run, and an outside reviewer scores a blinded random sample. The bar: guided coverage at least 10 points above the plain prompt, with a 95% confidence interval above zero and no loss in correctness. Failures get reported too.

| Metric | Target |
| --- | --- |
| Correctness | ≥ 90% |
| Scenario coverage | ≥ 85% |
| Traceability to requirements | 100% |
| Knowledge selection precision and recall | ≥ 85% each |
| Pattern applicability accuracy | ≥ 85% |
| Expected results with no supporting requirement | 0 |
| Business rules with no user-confirmed fact | 0 |
| Missing information the AI asks about | ≥ 80% |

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
- Phase 1 accepts no source code. Phase 2 adds static analysis of JavaScript/TypeScript uploads: hardened unzip, secret redaction and parsing only, with nothing installed, built or run. Phase 2 also builds a sandbox proof of concept in a separate cloud account (microVM). Users can run code there only in Phase 3, after it passes a security gate.
- AI requests have token and budget limits, and every AI call records the model, requirement, knowledge, skill and pattern versions it used.

## Roadmap

Delivery is split into three phases. The scope of Phase 1 is frozen (SRS section 13).

- **Phase 1, graduation project (due 28 Dec 2026):** the AI-first loop from business description to discovery, test selection, requirement builder and approved test cases, then manual execution, bugs and dashboard. Also general and e-commerce knowledge with core test-design skills, output validation, logging of user choices for later learning, Claude, R2 and LINE integrations, and a baseline-vs-full AI evaluation.
- **Phase 2, portfolio (January 2027):** the pattern library and applicability checks, learning proposals, the four-group ablation study, static source-code analysis (JS/TS, no execution), pairwise design, Playwright script generation, accessibility and PDPA packs, and the sandbox design study and proof of concept in a separate account, not open to users.
- **Phase 3, commercial:** opening the sandbox to users after it passes the security gate, then automated testing, more languages, a local runner and support for other AI providers.

## Documents

- [Software Requirements Specification v1.2](docs/QA_STUDIO_SRS_v1.0.md) (Thai)
- [UI design in Figma](https://www.figma.com/design/QTY93GMQ5xp1OkiKjV4hOk/): 23 frames at 1440, 768 and 390 px

---

## ภาษาไทย

QA STUDIO เป็นเว็บแอปช่วยออกแบบ Test Case ด้วย AI ผู้ใช้เล่าธุรกิจเป็นภาษาธรรมดาโดยไม่ต้องสร้างโปรเจกต์ก่อน AI วิเคราะห์ความเสี่ยงและถามในจุดที่ยังไม่ชัด เสนอ Test Case ให้เลือก แก้ไข หรือขอเพิ่ม แล้วสร้าง Requirement จากข้อมูลที่ผู้ใช้ยืนยัน ทุกเคสอ้างอิงเทคนิคการทดสอบและแหล่งความรู้ที่ใช้ เช่น ISTQB และ OWASP และต้องผ่านการอนุมัติจาก Owner ก่อนนำไปทดสอบ

**สถานะ:** อยู่ในขั้นออกแบบและจัดทำ SRS (ธันวาคม 2569) ยังไม่เริ่มพัฒนา เป็น Personal Project ของ DevNest School หลักสูตร AI Driven Fullstack Bootcamp รุ่นที่ 3

- [Software Requirements Specification (SRS) ฉบับ 1.2](docs/QA_STUDIO_SRS_v1.0.md)
- [ไฟล์ออกแบบ Figma](https://www.figma.com/design/QTY93GMQ5xp1OkiKjV4hOk/) (บางหน้าจอยังรอปรับให้ตรงกับ AI-first Workflow)

ผู้จัดทำ: พลาธิป ปะลาวัน ([Palatip18](https://github.com/Palatip18))
