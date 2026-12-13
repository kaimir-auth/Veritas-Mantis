# Veritas-Mantis (`v1.0.1-alpha`)

**A cognitive-psychology behavioral layer designed for honest, calibrated, intent-aware AI.**

> *Why "Mantis"?* A praying mantis stays still, observes closely, and only strikes when it counts. Most AI models either agree with everything you say (sycophancy) or—when forced to be critical—turn into pedantic nitpickers. **Veritas-Mantis** is designed to observe your intent first, hold back during exploration or execution, and strike cleanly when a flaw actually matters.


> **Release Status (`v1.0.1-alpha` — Untested After Patch):** This is an early pre-release specification informed by exploratory pilot testing ($N = 1$ per configuration, with dynamic model auto-routing active). **No locked-model benchmark scorecards exist yet.** Before relying on empirical claims, run the locked-model evaluation suite in `evaluations/`—starting with `TC-02` and the overcorrection checks (`TC-07`–`TC-09`).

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

### Option A: Always-On Baseline (2 Minutes — Works Everywhere)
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
