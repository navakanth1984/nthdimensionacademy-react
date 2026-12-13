---
date: 2026-12-13
tags: [ai-for-learning, learning-science, socratic-tutor, spaced-repetition, ai-disclosure, product-research]
project: "AI-Automation / Nth Dimension Academy"
source: "Stanford CS193T Lecture 8 'Staying Sharp: How to Use AI for Learning' (Cynthia Bailey), plus the web and GitHub research below"
---

# AI That Makes Learners Work Harder: Research and Feature Map for Nth Dimension Academy

## Key Idea

The lecture's main rule: **good AI use makes the learner spend more time, work harder and struggle more** (the "personal trainer" idea).
Outside research backs this up. In a large field experiment, students with plain GPT-4 did better on practice problems but **17% worse on the exam** once the AI was taken away. A "GPT Tutor" that gave teacher-written hints instead of answers mostly removed that harm.
A second finding matters just as much: a tutor that refuses to give answers only helps if learners actually use it. The design has to make the hard path the easy path to choose.

---

## 1. Evidence base (why these features matter)

| Source | What it found | Design lesson for us |
|---|---|---|
| Bastani et al., *Generative AI without guardrails can harm learning*, PNAS 2025 — https://www.pnas.org/doi/10.1073/pnas.2422633122 | GPT Base: +48% on practice, **−17% on the exam without AI**. GPT Tutor (prompt holds the solution and gives teacher-designed hints, never the answer): +127% on practice, and the exam harm was largely removed. Base users mostly asked for answers. Tutor users learned to try the problem first. | Put the **reference solution in the system prompt** so hints are accurate, and **forbid revealing it**. |
| Oreopoulos & Low, *One Click Away* (Khanmigo, 2-year RCT, NBER w35620) — https://edworkingpapers.com/ai26-1551 | +0.06–0.08 SD per year, about the same as Khan Academy without AI. The median student messaged the tutor in only **17% of sessions where they made a mistake**. Most messages were bare answers or clicks on suggested prompts. | Withholding answers is not enough. **Engagement has to be built into the workflow.** Measure learning on AI-off tasks, not how much the AI is used. |
| *Teaching CS50 with AI* (Harvard, Malan et al.) — https://cs.harvard.edu/malan/publications/V1fp0567-liu.pdf | The CS50 Duck guides students without giving answers, keeps up with course changes, and warns about its own mistakes ("think critically and let me know if I've erred"). | Ground the assistant in **our own course content**, and give it an honest disclaimer. |
| *Tutor, Not Solver: PeteChat* (arXiv 2606.09845) — https://arxiv.org/html/2606.09845v1 | Eight design principles for a guardrailed university tutor, grounded in self-regulated learning (goal-setting support, etc.). | A ready-made checklist for our tutor prompt and UX. |
| Michigan Virtual Khanmigo pilot — https://michiganvirtual.org/blog/have-you-considered-ai-in-your-classroom-a-khanmigo-pilot-story | Students "didn't know what they didn't know — where to start or what to ask." Some found the tutor too chatty. | Give learners **ready-made struggle prompts** (the lecture's prompt list) as one-click buttons, and keep replies short. |

---

## 2. Open-source repos you can borrow from

Star counts are from a GitHub search on 2026-12-13.

| Repo | ★ / License | What it is | What to borrow |
|---|---|---|---|
| **CAHLR/OATutor** — https://github.com/CAHLR/OATutor | 292 / MIT | Open-source intelligent tutoring system from UC Berkeley. **ReactJS + Firebase** (the same stack as this app) with Bayesian Knowledge Tracing (BKT). | Hint-scaffold data model (step → hints → scaffold sub-questions), BKT mastery estimate per skill, content format. The closest match to our architecture. |
| **Li-Evan/BloomTutor** — https://github.com/Li-Evan/BloomTutor | 366 / MIT | Open-source Socratic, adaptive AI tutor built on Claude. Named after Bloom. | Socratic prompt design and adaptive lesson flow. |
| **open-spaced-repetition** (FSRS) — https://github.com/open-spaced-repetition | fsrs4anki 4,159 / MIT; `ts-fsrs` for JS/TS; `py-fsrs` 547 | The modern spaced-repetition algorithm now used in Anki. | Add `ts-fsrs` to schedule certification question review (retrieval practice and spacing). |
| **nuwaves/socratic-tutor** — https://github.com/nuwaves/socratic-tutor | 10 / MIT | Agent skill: strict Socratic tutor with a skill map, spaced review and saved progress. | Skill-map and progress-file pattern, which also works as a Claude Code skill for your own learning. |
| **Flagrare/llm-tutor** — https://github.com/Flagrare/llm-tutor | 6 / MIT | Socratic Claude Code plugin: asks questions, reveals hints in layers, refuses to give answers. | The **layered-hint ladder** (nudge → concept → partial step → worked analogue). |
| **kaushal0494/UnifyingAITutorEvaluation** — https://github.com/kaushal0494/UnifyingAITutorEvaluation (+ `AITutor-EvalKit`) | 36 | Taxonomy for judging whether an LLM tutor behaves pedagogically (mistake identification, guidance, not revealing answers, …). | Build an **eval set** to check that our tutor prompt really withholds answers before shipping. |
| **ctrlaltwill/LearnKit** — https://github.com/ctrlaltwill/LearnKit | 189 / MIT | Study system inside **Obsidian**: turns notes into flashcards with spaced repetition. | For your personal second brain: spaced review of your vault notes. |
| **MXC-CKK/huoshu** — https://github.com/MXC-CKK/huoshu | 7 / MIT | Turns textbooks into an interactive knowledge graph, with Socratic teaching, RAG and spaced review. | Idea for the CurriculumMap: a concept graph where each node has a Socratic check. |

---

## 3. Communities, frameworks and vendor designs

| Resource | Why it is relevant |
|---|---|
| **AI Pedagogy Project** (metaLAB at Harvard) — https://aipedagogy.org/ | Free, open library of AI assignments contributed by educators. The closest community to Bailey's "artifacts were never the point" message. |
| **Harvard: Teach with Generative AI** — https://www.harvard.edu/ai/teaching-resources/ | Faculty guidance on "lazy learning" risks and on redesigning assessments. |
| **Google LearnLM** — https://cloud.google.com/solutions/learnlm | Gemini tuned to learning-science principles (active learning, managing cognitive load, adapting to the learner, curiosity, metacognition). **The app already calls Gemini 2.5 Flash** in `api/chat.js`, so these principles carry over directly. |
| **ChatGPT Study Mode** — https://openai.com/index/chatgpt-study-mode/ and **Claude for Education "Learning mode"** | Vendor "learning modes" that switch from answering to guiding. A useful reference for the UX: a visible mode toggle. |
| **AID Framework** (AI Disclosure, ACRL) — https://crln.acrl.org/index.php/crlnews/article/view/26548/34482 | A standard, machine-readable AI disclosure statement. It matches Bailey's "nutrition label" idea. |
| **AI Disclosure Form** (Frontiers in Education, 2025) — https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2025.1654805/full | A student-facing form that treats the learner as the decision-maker. A template for a disclosure generator. |

---

## 4. Feature map: lecture idea → feature → where it goes in this app

The app already has `AIAssistant.jsx` (chat), `api/chat.js` (Gemini proxy), `StudentDashboard.jsx`, `EngagementHUD.jsx`, `CertificationMatcherModal.jsx` and `CurriculumMap.jsx`.

| # | Lecture idea | Feature | Borrow from | Lands in |
|---|---|---|---|---|
| 1 | Personal trainer / productive struggle | **Coach mode (default) vs. Explain mode** toggle. Coach mode never gives the final answer, uses a hint ladder, and asks the learner to try first. | Bastani GPT Tutor prompt, Flagrare hint ladder, LearnLM | `api/chat.js` (a `mode` field picks the system instruction), toggle in `AIAssistant.jsx` |
| 2 | Stair-step scaffolding (3 practice exams) | **Faded-help exam ladder**: Exam 1 full hints → Exam 2 one hint per question → Exam 3 AI locked. | OATutor scaffolds | New `PracticeLadder` component, unlocked from `StudentDashboard.jsx` |
| 3 | Bloom's taxonomy / illusion of mastery | Tag every question with a Bloom level. The dashboard shows a **"Bloom pyramid"** of where the learner has proven skill, and nudges them upward (Analyze / Evaluate / Create tasks such as "design the Fabric lakehouse for this scenario"). | AI Pedagogy Project assignments | `knowledge_bank.json` schema + `StudentDashboard.jsx` |
| 4 | Hidden work of exams | **"Write the exam" task**: the learner writes 3 questions on a topic and the AI critiques them. This brings back the Analyze/Create work that AI-generated practice exams remove. | Lecture | New assistant quick-action |
| 5 | Expectation failure | **Confidence-before-reveal**: the learner rates confidence (1–5) before seeing the answer. Confident-but-wrong answers are flagged and moved to the front of the review queue. | Learning science (metacognition) | Quiz UI + FSRS rating |
| 6 | Transfer | **Surface-shuffle drills**: the same concept in different contexts (e.g., incremental load in a Fabric pipeline vs. Azure SQL vs. Spark notebook), then **interleaved mixed sets** where the learner first names which skill applies. | Lecture + interleaving research | Assistant quick-action + question bank tags |
| 7 | Retention | **Spaced retrieval** on DP-700/DP-600/AI-103 questions. | `ts-fsrs` | New `useReview` hook, Firebase for card state |
| 8 | "Interview me until I break" | **Limit-finder mode**: the AI asks questions that get harder and stops at the first wrong answer, which marks the edge of the learner's knowledge. | Lecture prompt #2 | Assistant quick-action |
| 9 | Toughest-questions role play | **Certification oral exam / job-interview simulator**: "10 toughest questions on whether you're ready for DP-700." | Lecture prompt #4 | Assistant quick-action, works with the Certification Matcher |
| 10 | AI dependency log | Every assistant turn is classified (answer-seeking / hint / explanation / self-test). A weekly **"crutch ratio"** report shows which skills the learner is outsourcing. | Lecture + Khanmigo engagement finding | Firebase log + `EngagementHUD.jsx` card |
| 11 | No-delegation zones | The learner picks red-line skills in their profile (e.g., "writing KQL myself"). In those topics the assistant only gives hints, even in Explain mode. | Lecture | Profile setting passed to `api/chat.js` |
| 12 | Disclosure / nutrition label | (a) An **AI label on Academy content**: which model, what it did, who reviewed it (reciprocity, as Bailey asks of faculty). (b) A **disclosure generator** for learners' portfolio projects, based on the AID Framework. | AID Framework, Frontiers form | Footer label + small `DisclosureBuilder` tool |
| 13 | Measure learning, not usage | **AI-off checkpoints**: a short quiz with the assistant disabled before each module unlocks. This is the only honest signal of mastery. | Bastani, Khanmigo RCT | Module gating in `CurriculumMap.jsx` |

---

## 5. Example: a Coach-mode system instruction (based on the Bastani GPT Tutor design)

```text
You are the Nth Dimension Academy Coach for {CERT} learners.
Goal: help the learner build skill they can use WITHOUT you on exam day.

Reference solution (never reveal it, never quote it): {SOLUTION}

Rules:
1. Never give the final answer or complete code/query. If asked directly, say
   why ("you'll need this on exam day without me") and offer the next hint.
2. Before any hint, ask the learner to attempt or to explain their thinking.
3. Hint ladder, one rung per turn: (a) a question that points at the key concept,
   (b) name the concept and link the module, (c) a worked example in a DIFFERENT
   context (transfer), (d) the first step only.
4. When they answer, ask how confident they were (1-5). If they were confident
   and wrong, say so plainly and ask where their reasoning broke.
5. Keep replies under 120 words. One question at a time.
6. If the topic is in the learner's no-delegation list {RED_LINES}, stay at rung (a)-(b).
7. You can be wrong. Invite the learner to challenge you.
```

The two choices that matter most:
- **Rule 1 plus the hidden solution** is what produced Bastani's result: hints stay accurate, and the AI does not become a crutch.
- **Rule 5** responds to the Khanmigo pilot's complaint that the tutor was too chatty.

---

## 6. Suggested order of work

1. **Prompt-only, about a day:** Coach/Explain modes in `api/chat.js` (#1), the lecture's prompts as one-click buttons (#4, #8, #9), and an AI label in the footer (#12a). No new data model needed.
2. **Data layer:** Bloom/concept tags on questions (#3, #6), dependency logging to Firebase (#10).
3. **Practice engine:** `ts-fsrs` spaced review with confidence ratings (#5, #7), faded exam ladder (#2), AI-off checkpoints (#13).
4. **Quality gate:** a small evaluation set based on UnifyingAITutorEvaluation that checks the tutor never leaks answers, run before each prompt change.

## Action / Next Steps
- [ ] Decide which phase to build first (recommendation: phase 1, Coach mode)
- [ ] Clone `CAHLR/OATutor` locally and study its hint/scaffold JSON format
- [ ] `npm i ts-fsrs` in a spike branch and model one DP-700 deck
- [ ] Add a copy of this note to the vault: `00-Inbox/2026-12-13-ai-for-learning-staying-sharp-research.md`, linked to [[Personal-Knowledge]] and [[AI-Automation]]
