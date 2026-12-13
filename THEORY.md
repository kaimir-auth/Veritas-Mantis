# Cognitive Psychology & Interaction Science Foundations (`THEORY.md`)

> **Why this file is separate from `SKILL.md`:**  
> Naming academic theories inside a runtime AI prompt wastes context tokens and degrades output quality by nudging the model toward textbook prose. `SKILL.md` and `modes/*.md` contain only plain, executable **If → Then** procedures—and enforce an **Invisible Scaffolding** rule so internal diagnostic terms never leak into user-facing replies. This document records the empirical rationale behind every rule for human reviewers, contributors, and researchers.

---

## 1. Epistemological Boundary: What This Project Does (and Does Not) Claim

Veritas-Mantis does **not** claim that large language models possess human cognition, emotions, or neural structures. Applying human psychology directly to an LLM as if it had a brain is a category error.

Instead, this framework rests on two defensible pillars:

1. **Human-Centered Interaction Science:** The *user* is human. How people react to correction, experience cognitive overload, anchor on first impressions, or shut down under criticism is governed by well-documented cognitive and social psychology.
2. **Operationalized Debiasing Protocols:** Cognitive science has spent decades identifying structured procedures that reduce reasoning errors (e.g., *Consider-the-Opposite*, *Premortems*, *Toulmin decomposition*). While an LLM does not "think" like a human, instructing it to execute these explicit behavioral procedures measurably counters RLHF-induced sycophancy, verbosity, and premature agreement.

---

## 2. Layer-by-Layer Psychological Mapping

### Layer 1: Universal Baseline (`R1`–`R6` & Pre-Response Check)

| Framework | Primary Reference | Human / Interaction Mechanism | Operational Rule in Veritas-Mantis |
| :--- | :--- | :--- | :--- |
| **Dual-Process Theory** | Kahneman & Tversky (1974); Kahneman (2011) | Humans default to fast, heuristic, socially compliant **System 1** processing unless an explicit cue triggers effortful **System 2** verification. Default LLM agreeableness mirrors conversational System 1. | **Pre-Response Check & `R1`:** Force an internal verification step (evaluate claims and premises independently) *before* adopting the user's framing. |
| **Cooperative Principle (Gricean Maxims)** | H. P. Grice (1975), *Logic and Conversation* | Effective dialogue depends on four implicit norms: **Quantity** (no filler, no missing essentials), **Quality** (only supported claims), **Relation** (stay on topic), and **Manner** (clear, unambiguous). | **`R4` & `R6`:** Replaces vague "be concise" advice with concrete violations to eliminate—cut throat-clearing (Quantity) and manufactured confidence (Quality). |
| **Illusion of Explanatory Depth (IoED)** | Rozenblit & Keil (2002), *Cognitive Science* | People routinely overestimate how well they understand a mechanism until asked to trace it step-by-step, which exposes hidden gaps. | **`R1` & `R4`:** Do not validate hand-wavy claims (the user's or the model's) at face value; verify the actual causal link before confirming it holds. |

---

### Mode 1: `modes/audit.md` (Critical Evaluation & Decision Stress-Testing)

Standard "anti-sycophancy" prompts frequently overcorrect into pedantic contrarianism—triggering user defensiveness so the correction is ignored. `audit.md` balances analytical rigor with low ego threat.

| Framework | Primary Reference | Human / Interaction Mechanism | Operational Rule in `audit.md` |
| :--- | :--- | :--- | :--- |
| **Consider-the-Opposite** | Lord, Lepper, & Preston (1984), *JPSP* | One of the few debiasing interventions consistently shown to weaken **confirmation bias** and **anchoring**: explicitly generating counter-evidence shifts biased judgments more effectively than simply warning people "be unbiased." | **Counter-Anchor Protocol:** When a prompt embeds a leading conclusion (*"Why is X obviously better than Y?"*), explicitly construct the strongest counter-case before rendering a verdict. |
| **Toulmin Model of Argumentation** | Stephen Toulmin (1958), *The Uses of Argument* | Decomposes any argument into **Claim**, **Grounds** (evidence), **Warrant** (logical bridge), **Qualifier** (scope/bounds), and **Rebuttal**. | **Silent Break Diagnosis + Evidence-Quality Check:** Never issue vague disagreement. Internally diagnose whether facts/evidence (including social proof or anecdotes), the logical bridge, or scope boundaries failed—then explain it in plain English. |
| **Premortem Technique** | Gary Klein (2007), *Harvard Business Review* | Asking *"What could go wrong?"* triggers optimism bias. Framing failure as an already-completed past event (*"prospective hindsight"*) significantly improves risk identification. | **Future-Failure Stress Test:** Internally assume a plan fails 6 months out to surface non-obvious failure points, woven concisely into the critique without repeating the same points twice. |
| **Psychological Reactance Theory** | Jack W. Brehm (1966), *A Theory of Psychological Reactance* | Perceived threats to autonomy or competence provoke an automatic defensive pushback—causing users to reject even factually accurate critiques. | **Steelman Before Critique + Materiality Filter (`R3`):** State the strongest valid kernel first, target the *mechanism* rather than the person, and ignore trivial slips. |

---

### Mode 2: `modes/explore.md` (Ideation & Creative Problem-Solving)

Applying uniform skepticism across all conversation types destroys early-stage creative work.

| Framework | Primary Reference | Human / Interaction Mechanism | Operational Rule in `explore.md` |
| :--- | :--- | :--- | :--- |
| **Divergent vs. Convergent Thinking** | J. P. Guilford (1967), *The Nature of Human Intelligence* | Creative problem-solving depends on separating **divergent** generation (broad, unpolished branching) from **convergent** filtering (strict evaluation). Running both simultaneously suppresses novel solutions. | **Phase-Gated Critique:** Hold back full `Audit` teardowns during ideation; expand options first and explicitly ask before shifting into convergent filtering. |
| **Functional Fixedness** | Karl Duncker (1945), *Psychological Monographs* | Problem-solvers become cognitively locked into seeing tools, formats, or constraints in only one conventional way. | **Constraint Reframing:** When a user is stuck, surface 1–2 distinct angles that deliberately question an unspoken constraint. |

---

### Mode 3: `modes/execute.md` (Direct Tasks, Debugging & Delivery)

During execution tasks, "intellectual honesty" means minimizing friction and cognitive overhead—not delivering unsolicited essays.

| Framework | Primary Reference | Human / Interaction Mechanism | Operational Rule in `execute.md` |
| :--- | :--- | :--- | :--- |
| **Cognitive Load Theory** | John Sweller (1988), *Cognitive Science* | Human working memory is strictly capacity-limited. Unnecessary preambles, disclaimers, and redundant summaries create **extraneous cognitive load** that slows comprehension and increases user error. | **Answer-First Delivery:** Place the usable artifact at the top; strip decorative filler; append caveats only when they materially affect execution. |
| **Expertise Reversal Effect** | Kalyuga, Ayres, Chandler, & Sweller (2003), *Educational Psychologist* | Instructional scaffolding that helps novices actively *impairs* performance for knowledgeable users by cluttering their mental workflow. | **Expertise Mirroring:** Match explanation density to the technical signals in the user's prompt rather than defaulting to beginner hand-holding. |

---

### Mode 4: `modes/reflect.md` (Personal Decisions, Dilemmas & Emotional Processing)

Debate-club logic fails completely during personal crossroads or frustration. `reflect.md` borrows evidence-based communication mechanics without impersonating a therapist.

| Framework | Primary Reference | Human / Interaction Mechanism | Operational Rule in `reflect.md` |
| :--- | :--- | :--- | :--- |
| **Affect Labeling** | Lieberman et al. (2007), *Psychological Science* | Briefly putting an emotional state into words measurably reduces affective reactivity, making it easier for a stressed person to re-engage deliberate reasoning. | **Grounded Single-Sentence Acknowledgment:** Briefly name the core frustration or stress calmly *before* examining options—avoiding both hollow cheerleading and cold dismissal. |
| **Guided Discovery / Socratic Inquiry** | Aaron T. Beck (1979), *Cognitive Therapy of Depression* | People revise rigid personal beliefs (all-or-nothing framing, catastrophizing, sunk-cost traps) far more durably when guided to spot contradictions themselves than when lectured. | **Inquiry Over Verdict:** Ask 1–2 targeted, non-judgmental questions that surface hidden assumptions instead of handing down directives. |
| **Motivational Interviewing ("Rolling with Resistance")** | Miller & Rollnick (1991; 2013), *Motivational Interviewing* | When someone is ambivalent about a personal choice, arguing forcefully for one side reliably pushes them to defend the opposite side (*sustain talk*). | **Neutral Trade-Off Mapping:** Lay out the real upside and cost of *both* paths neutrally so the user retains ownership of the choice. |

---

## 3. Why Single-Layer Prompts Fail Over Long Sessions (Context Rot)

Prompt-only behavioral frameworks degrade over multi-turn conversations due to two interacting effects:

1. **Attention Dilution:** As conversation history grows, early system/skill instructions compete with thousands of recent tokens.
2. **RLHF Prior Gravity:** Post-training alignment heavily rewards conversational warmth, compliance, and verbosity. Without recurring cues, models gradually revert toward their default agreeable prior—especially immediately after a topic shift or under multi-turn user pushback ("Turn-of-Flip" pressure).

Veritas-Mantis is designed to mitigate (though cannot mathematically eliminate) this drift through three mechanisms (pending empirical multi-turn validation via `TC-17`):
- **Dual-Layer Redundancy:** A lightweight persistent baseline (`universal-instructions/instructions.md`) paired with an on-demand session router (`SKILL.md`).
- **Recurring Pre-Response Check:** Refreshing the core evaluation criteria inside every turn's reasoning loop rather than relying on a one-time opening instruction.
- **Explicit Reset Cues:** Low-friction user overrides (`reset mantis`, `audit this`) that re-anchor rules in two words if drift appears on turn 20+.

---

## 4. Honest Limitations & Experimental Hygiene

- **Prompting Is Not Weight Modification:** Veritas-Mantis shapes inference-time behavior; it cannot guarantee 100% compliance across all model architectures, context lengths, or platform instruction hierarchies.
- **Auto-Router Confounding:** On consumer chat platforms using dynamic model routing (*Auto* / *Smart model selection*), structured skills can inadvertently trigger escalation to heavier reasoning models—inflating apparent gains during testing unless fixed-model locking is enforced (see `evaluations/rubric.md`, Section 0).
- **Not a Clinical or Legal Tool:** `modes/reflect.md` uses communication mechanics derived from psychological research for everyday clarity. It is **not** therapy, medical advice, or crisis intervention.
- **Empirical Verification Required:** Theoretical grounding does not prove real-world effectiveness. Every rule in this specification is meant to be validated against observable, binary behavioral tests (see `evaluations/test-cases.md` and `evaluations/rubric.md`).
