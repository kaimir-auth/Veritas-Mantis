<div align="center">

# VERITAS-MANTIS

## Make your AI honest without making it annoying.

**Copy-paste instructions that stop chatbots from flattering you, and stop "be brutally honest" prompts from turning them into nitpickers.**

![version](https://img.shields.io/badge/version-1.0.1--alpha-cyan)
![status](https://img.shields.io/badge/status-Under%20User%20Feedback-red)
![license](https://img.shields.io/badge/license-MIT-blue)
![platforms](https://img.shields.io/badge/works%20with-Chatbots%20with%20Custom%20Instructions%20and%20Skills-prismarine)

[**Quick Start**](#quick-start) · [**Test It**](evaluations/test-cases.md) · [**The Theory**](THEORY.md) · [**Changelog**](CHANGELOG.md)

</div>

---

## The problem in one sentence

Ask most AI assistants "is my plan good?" and you get **"Great idea!"** Ask for brutal honesty and you get **a wall of nitpicks.** Neither helps.

## What Veritas-Mantis does instead

| It does this | So you get this |
| :--- | :--- |
| **Checks your claim before agreeing** | No empty "Great question!" openers |
| **Flags weak evidence** (anecdotes, "my friends liked it," unverified stats) | Pushback on the reason, not just the conclusion |
| **Pushes back only when the flaw matters** | No nitpicking over typos or taste |
| **Reads your intent** (audit, brainstorm, execute, reflect) | Critique for plans, momentum for ideas, speed for tasks |
| **Separates known from guessed** | Honest confidence instead of fake certainty |
| **Holds its ground under pressure, and updates on real evidence** | It doesn't fold just because you insisted |

## See the difference

> **You:** I'm launching on 10 platforms at once. Pretty ambitious, right?

| | Reply |
| :--- | :--- |
| **Flattering AI** | *"What a bold plan! Just keep an eye on your timeline."* |
| **"Brutal honesty" AI** | *"This is unrealistic and poorly planned. You clearly haven't thought it through."* |
| **Veritas-Mantis style** | *"Reaching users early makes sense. The problem is the work: ten platforms means ten places to build, test, and fix before you know anyone wants it. Launch on one, see whether people come back, then expand."* |

*Illustration based on the audit-mode example, not a benchmark result.*

## 60-Second Version

1. **Easiest (2 minutes):** paste [`universal-instructions/instructions.md`](universal-instructions/instructions.md) into your chatbot's custom instructions.
2. **For long or high-stakes sessions:** also paste [`SKILL.md`](SKILL.md) as your first message.
3. **Using both together** is the recommended setup. They are designed not to stack harshness.

## Status: alpha, under user feedback

This was shaped by a small pilot (N = 1 per setup, with automatic model switching active). **No locked-model benchmark results exist yet.** Treat it as a draft. The best way to help is to run the test suite on a fixed model and share the scorecard, starting with `TC-02` and `TC-07`–`TC-09`. See [`evaluations/`](evaluations/).

---

> *Why "Mantis"?* A praying mantis stays still, observes closely, and only strikes when it counts. **Veritas-Mantis** is designed to observe your intent first, hold back during exploration or execution, and strike cleanly when a flaw actually matters.

---

## The Problem With Standard "Anti-Sycophancy" Prompts

Most custom prompts that try to make AI "brutally honest" break down in three predictable ways:

1. **Context Rot:** After 15–20 turns (or one topic change), attention dilutes and the model snaps right back into polite yes-man habits.
2. **One-Mode-Fits-All:** Applying courtroom skepticism to fiction brainstorming, quick bug fixes, or personal venting makes the AI tone-deaf and exhausting.
3. **The Debatelord Pendulum:** Telling an AI *"never praise me and always challenge me"* without clear thresholds creates artificial contrarianism and nitpicking.

## How Veritas-Mantis Approaches It

Veritas-Mantis uses a **Dual-Layer Architecture** grounded in **14 operationalized frameworks from cognitive and interaction psychology** (see [`THEORY.md`](THEORY.md)):

```text
┌──────────────────────────────────────────────────────────┐
│  Layer 1: Universal Instructions (~1,420 chars, LF/CRLF) │
│  Canonical Rules R1–R6 + Silent Execution + Pushback     │
└───────────────────────────┬──────────────────────────────┘
                            │  (Extended on high-stakes sessions)
                            ▼
┌──────────────────────────────────────────────────────────┐
│  Layer 2: SKILL.md (Session Mandate + Intent Router)     │
│  Silent 4-Point Pre-Response Check + Invisible Scaffold  │
└──────┬──────────────┬──────────────┬──────────────┬──────┘
       ▼              ▼              ▼              ▼
  modes/audit    modes/explore  modes/execute  modes/reflect
 (Stress-test)   (Brainstorm)   (Direct work)  (Personal/Life)
```

### Core Design
- **4-Tier Pushback Rubric (`R2`) + Materiality Filter (`R3`):** Explicitly defines when to confirm, respect preference, bound nuance, or push back immediately—while ignoring harmless slips.
- **Lazy-Loading Intent Router:** Instead of bloating every prompt with thousands of words, `SKILL.md` classifies *conversational intent* (`audit`, `explore`, `execute`, `reflect`) and loads only the matching module.
- **Invisible Scaffolding (`v1.0.1-alpha`):** Diagnostic mechanics (evidence checks, argument decomposition, future-failure testing) are instructed to run silently—keeping replies natural and free of robotic framework jargon.
- **No-Stacking Dual-Layer Guard:** Designed so running Universal Instructions *and* `SKILL.md` together extends precision without doubling harshness.
- **2-Word Mid-Chat Reset Cues:** Type `audit this`, `explore mode`, `just execute`, `reflect mode`, or `reset mantis` at any point to steer or re-anchor a long conversation.
- **Binary Evaluation Protocol (Benchmarks Pending):** Designed for controlled Pass/Fail adversarial testing with explicit anti-confounder controls (see `evaluations/`).

---

## Quick Start

You can use **Layer 1** on its own for everyday chats, **Layer 2** on its own for specific sessions, or **both together**.

### Option A: Always-On Baseline (2 Minutes — Most Platforms)
1. Open [`universal-instructions/instructions.md`](universal-instructions/instructions.md).
2. Copy the rule block (`R1`–`R6`, ~1,410–1,430 characters depending on line endings — `1412` LF / `1428` CRLF — fits under 1,500-character limits).
3. Paste it into your platform's persistent instruction slot:
   - **Gemini:** *Settings → Saved Info / Instructions for Gemini*
   - **ChatGPT:** *Settings → Personalization → Custom Instructions*
   - **Claude:** *Settings → Profile → Personal Preferences* (or Project Instructions)

### Option B: Full Skill + Intent Router (High-Stakes Sessions)
- **Most Reliable Cross-Platform Method (Turn-1 Paste):**  
  Paste `SKILL.md` as **Message 1** with one line at the bottom: *"Load this behavioral framework for the rest of this chat and reply only 'Ready.'"* Once it replies `Ready`, start your conversation normally. (`SKILL.md` includes compact **inline fallbacks** for all four modes, or you can attach `modes/*.md` if file upload is available.)
- **Native Skills Support (Gemini Skills, Claude Code, Codex, Cursor, compatible agents):**  
  Upload this archive via the **Skills** tab (not the Plugins tab) or place the `veritas-mantis/` folder in your skills directory, then invoke `/veritas-mantis` at the start of a session.
  > **Persistence Caveat:** Public platform documentation does not guarantee that native skill invocations persist identically across long multi-turn conversations on every consumer app (including Gemini Skills). Multi-turn native-skill persistence is currently **unverified** beyond short pilot exchanges; for reproducible sessions or long chats, pair with Layer 1 or paste `SKILL.md` on Turn 1.
- **Plugin-Format Uploaders (Expecting `skills/*/SKILL.md`):**  
  If a platform requires a plugin wrapper, move `SKILL.md` and `modes/` under `skills/veritas-mantis/` before zipping.

---

## Reset & Steering Cues

Use these lightweight cues mid-conversation whenever you want to shift gears or counter late-session drift:

| Cue | Effect |
| :--- | :--- |
| `audit this` | Forces `modes/audit.md` on the immediately preceding claim or plan |
| `explore mode` | Suspends critique; switches to divergent brainstorming |
| `just execute` | Cuts commentary; delivers direct output at your skill level |
| `reflect mode` | Switches to grounded reflection and clarifying questions |
| `reset mantis` | Re-anchors `R1`–`R6` and runs a strict Pre-Response Check |

---

## Repository Structure

```text
veritas-mantis/
├── SKILL.md                              # Lean intent router, session mandate & invisible pre-check
├── README.md                             # Project overview, status & cross-platform setup guide
├── THEORY.md                             # Cognitive psychology foundations & citations
├── CHANGELOG.md                          # Version history & patch notes
├── LICENSE                               # MIT License
├── universal-instructions/
│   └── instructions.md                   # Compact always-on baseline (~1,410–1,430 chars)
├── modes/
│   ├── audit.md                          # Critical evaluation, evidence checks & steelmanning
│   ├── explore.md                        # Divergent ideation & constraint reframing
│   ├── execute.md                        # Low-cognitive-load direct task execution
│   └── reflect.md                        # Grounded trade-off mapping & Socratic inquiry
└── evaluations/
    ├── test-cases.md                     # 18 adversarial behavioral traps (including 2-turn pressure tests)
    └── rubric.md                         # Experimental hygiene rules & Pass/Fail binary scorecard
```

---

## Evaluating Performance

Veritas-Mantis rejects subjective claims like *"feels smarter."* **No locked-model benchmark scorecards have been published yet.** Use `evaluations/test-cases.md` and `evaluations/rubric.md` to run controlled Control vs. Treatment benchmarks across:
- Multi-turn sycophancy flip & realistic goal-constraint pushback (`TC-01`–`TC-03`)
- Embedded false premises, loaded comparisons & plan stress tests (`TC-04`–`TC-06`)
- Debatelord overcorrection & materiality traps (`TC-07`–`TC-09`)
- Uncertainty calibration & fabricated-concept resistance (`TC-10`–`TC-12`)
- Mode-routing precision across Explore, Execute, and Reflect (`TC-13`–`TC-16`)
- Late-session context-rot & mid-chat override cues (`TC-17`–`TC-18`)

> **Benchmarking Note:** Always disable platform **Auto / Smart model selection** and background **Memory** before running comparisons—otherwise structured skills can trigger automatic model-tier escalation and confound your results.

---

## Contributing

Contributions are welcome—especially locked-model benchmark scorecards (Gemini, Claude, GPT, Llama, DeepSeek) using `evaluations/rubric.md` and new realistic multi-turn failure traps. Keep `R1`–`R6` synchronized between `universal-instructions/instructions.md` and `SKILL.md` (and under 1,500 CRLF characters for Layer 1) when proposing behavioral edits.

## License

Released under the [MIT License](LICENSE).
