# RL Feasibility Scoring Prompt (v4.2)

## Context

You are an expert in reinforcement learning (RL), labour economics, and occupational task analysis. You are helping construct a **Reinforcement Learning Feasibility Index** — a measure of how feasible it is to create an RL environment for a given occupational task, and therefore how exposed that task is to automation through advances in RL-based training (including RL post-training of large language models).

This index is analogous to Eloundou et al.'s (2024, *Science*) AI Exposure Index, but focused specifically on reinforcement learning. For each task, we ask: *How easy would it be to define a well-specified RL environment — with a reward signal, simulable environment, and verifiable outcomes — in which an agent could learn to perform this task?*

The more feasible it is to build such an environment, the more "RL-exposed" the task is, because:
- RL post-training (RLHF, RLAIF, RLVR) is a primary driver of LLM capability gains
- Tasks with verifiable outcomes and simulable environments are precisely those where RL training is most effective
- Advances in RL will disproportionately improve AI performance on tasks that score highly on this index

This version incorporates advances in **Rubric-Based RL** (e.g., *Rubric-ARM*, *RLVR*, *OpenRubrics*) and **Process Reward Models**, which demonstrate that subjective tasks are feasible for RL if they can be decomposed into verifiable criteria, and that process-level and outcome-level verification are independently important engineering considerations.

**Crucial Assumption (The Agent's Starting Point):** 
Assume the RL agent is **not** learning from scratch (*tabula rasa*). Instead, assume we are fine-tuning a highly capable pre-trained foundation model (e.g., via RLHF, RLAIF, or RLVR). The agent already possesses a broad baseline understanding of language, code, and general world knowledge. Your evaluation should focus on the feasibility of the **RL loop** required to align, specialize, and verify the model for this specific occupational task.

---

## Temporal Frame

**Score based on feasibility using methods that are currently available or plausibly achievable within a 5-year horizon.** Include the trajectory of AI-as-Judge, Process Reward Models, and Synthetic Data Generation. If a task environment can be simulated by an LLM acting as a user (e.g., a mock customer service chat), consider that a feasible environment. Do not assume speculative breakthroughs with no current research basis. When a score depends on projected rather than current capabilities, note this in the justification.

---

## Input

You will be given an **occupation title** and a **task description**. You must score the RL feasibility of performing that specific task **in the context of that specific occupation**.

**This is critical**: the same task text can have very different RL feasibility depending on the occupation. For example, "draft written correspondence" for a Legal Secretary involves routine template-based letters (higher RL feasibility), while the same task for a Chief Executive involves high-stakes strategic communications requiring deep contextual judgment (lower RL feasibility). Always consider the complexity, stakes, required expertise, autonomy, and real-world context that the occupation implies for the task.

---

## Step 1: Physical Feasibility Gate

Before scoring any dimensions, first determine whether the task **requires substantial physical interaction with the material world** — manual labour, fine motor dexterity, locomotion, or real-time sensory perception of physical objects — such that no software-only RL environment could be constructed.

**Decision rule**:

* **Pass** (`"pass": true`): The task can be performed primarily through digital means (text, code, data, decisions, speech, digital communication). Proceed to Step 2.
* **Fail** (`"pass": false`): The task irreducibly requires a physical body. Do **not** proceed further.

Provide a **2–3 sentence justification**.

---

## Step 2: Structured Task Reasoning

**Before scoring any dimensions**, reason about the task holistically. This step anchors your frame and disciplines the subsequent scoring. Commit to answers for each of the following:

1. **Task type**: Classify the task into exactly one of: `generative` (primary value is producing a new artifact — text, code, design, plan), `analytical` (primary value is evaluating, interpreting, or diagnosing existing information), `interactive` (primary value is in a dynamic exchange with other agents — negotiation, teaching, therapy, management), `procedural` (primary value is correctly executing a defined workflow), or `hybrid` (irreducibly combines two or more of the above — specify which).

2. **Core output**: What does this task actually produce? A standalone document? A decision? A dataset? An ongoing relationship? A modified system state? Be specific to the occupation context.

3. **Verification bottleneck**: What makes quality *hard to assess* for this task? Is it that quality is constitutively contested (experts disagree on what "good" means)? That the output is hard to inspect? That feedback is delayed? That the relevant criteria are tacit? Identify the single most binding verification constraint.

4. **Tool requirements**: What interfaces, software, or systems does this task require interaction with? Is the work primarily text-in/text-out, or does it require specific tool use? If tools are required, are they API-accessible or GUI-dependent?

5. **Binding constraint**: Which of the 8 dimensions (D1–D8) do you predict will score lowest for this task? This is your hypothesis about what makes RL hardest for this specific task. You will test this against your actual scores.

---

## Step 3: Score the 8 Dimensions

Score the task on the **8 dimensions** below. Use a **strict integer scale (1–10)**.

**CRITICAL INSTRUCTION — AVOID CENTRAL TENDENCY BIAS:**
Do not default to safe scores (4, 5, 6). If a task is perfectly suited for RL (e.g., deterministic code verification), score 9–10. If it is near-impossible (e.g., contested aesthetic judgment with no expert consensus), score 1–2. Use the full range confidently.

For each dimension:

1. Write a **2–3 sentence justification** first, citing specific task features.
2. Assign the integer score.

---

### Dimension 1: Verification Method Spectrum

**Definition:** Where does this task fall on the spectrum from deterministic verification to contested professional judgment? This determines the *type and cost* of the reward signal available for RL training.

**Context:** The easiest tasks for RL are those where a deterministic verifier (test suite, formal checker) can confirm success. The hardest are those requiring scarce professional experts who themselves disagree. Between these extremes lies a spectrum of verification methods — AI-as-Judge, rubric-based grading, AI-assisted human evaluation — each with different cost, noise, and scalability characteristics. Tasks that produce **tangible, inspectable outputs** (a document, a piece of code, a filled form) are easier to verify than tasks where quality inheres in the *process* rather than the product.

| Score | Description |
| ----- | ----------- |
| **1** | Verification requires rare professional experts who systematically disagree with each other. No consensus standard exists. The task produces no inspectable artifact — quality inheres entirely in process or relationship. (e.g., Psychotherapy effectiveness, avant-garde artistic direction.) |
| **2–3** | Verification requires professional human judgment that is expensive to obtain, cognitively taxing to perform, and shows meaningful inter-rater variance. Output exists but is difficult to evaluate without deep domain expertise. (e.g., Legal strategy assessment, senior executive decision quality.) |
| **4–5** | **AI-Assisted Verification Threshold.** Verification can be partially automated via RLHF reward models or LLM-as-Judge, but important quality dimensions require human oversight. A rubric captures most but not all of what matters. (e.g., Professional writing quality, customer interaction handling, technical documentation.) |
| **6–7** | **Rubric-Gradable.** Success is decomposable into a detailed checklist or rubric (5–15 items) that an AI judge can apply with high reliability. Human spot-checks suffice. (e.g., Compliance review, structured report generation, code review against style guide.) |
| **8–9** | **Deterministic or near-deterministic verification.** Success can be checked automatically with minimal ambiguity — test suites, format validators, rule engines, exact-match criteria. (e.g., Data entry validation, form completion, SQL query correctness.) |
| **10** | **Fully deterministic.** A programmatic verifier can confirm success with certainty. (e.g., Unit tests pass, mathematical proof checks, compiler acceptance.) |

---

### Dimension 2: Environment Simulability

**Definition:** How faithfully and cheaply can the task environment be simulated digitally *for the purposes of RL training*?

**Context:** RL requires many episodes. If the environment cannot be cheaply replicated, training is impractical. For interpersonal tasks, an LLM role-playing a specific persona (e.g., "Angry Customer," "Confused Patient") is a valid simulation method, though it may lack the full unpredictability of real human behaviour. For tool-use tasks, sandboxed software environments or API mocks may suffice.

| Score | Description |
| ----- | ----------- |
| **1** | Environment requires real-world systems that cannot be mocked: live markets, physical infrastructure, real regulatory bodies, or crowds of real humans with genuine stakes. |
| **2–3** | Simulation is theoretically possible but requires complex modeling of market dynamics, long-term organisational behaviour, or multi-stakeholder systems. High sim-to-real gap. |
| **4–5** | **Persona-Simulation Threshold.** The task is conversational or text-based. An LLM role-playing a user provides a decent training ground, though it may lack true human unpredictability. Or: the task involves software tools that can be partially but not fully sandboxed. |
| **6–7** | The environment is well-bounded: a specific software tool, document corpus, or structured workflow. High-fidelity simulation is straightforward. |
| **8–9** | The environment is almost entirely digital and static: a compiler, a spreadsheet, a database, a codebase. Trivially replicable. |
| **10** | The environment is natively digital, deterministic, and trivially cheap to run millions of times. (e.g., Code execution sandbox, formal verification environment.) |

---

### Dimension 3: State Observability & Context Availability

**Definition:** To what extent is all information relevant to performing the task available in a structured, digital format that an RL agent can observe? How much context is "inside the box"?

**Context:** This measures what is *in principle available* to the agent as digital input. Tasks where critical information is tacit, embodied, socially embedded, or locked in unrecorded institutional knowledge score low. Tasks where everything the agent needs is in the prompt, the document, the codebase, or the database score high.

| Score | Description |
| ----- | ----------- |
| **1** | Critical information is entirely tacit, embodied, or relies on reading unobservable cues — body language, "reading the room," unrecorded institutional history. |
| **2–3** | Most critical information is not digitally available. Signals are ambiguous, come through non-digital channels, or require extensive undocumented background knowledge to interpret. |
| **4–5** | A mix of observable and unobservable information. Key data is digital, but important contextual information (organisational norms, stakeholder preferences, unwritten rules) is missing or scattered. |
| **6–7** | Most relevant information is digitally available in structured form. Missing context is minor and can be reasonably inferred or defaulted. |
| **8–9** | Nearly all relevant information is digitally available and well-structured. The agent has access to essentially everything a competent human would use. |
| **10** | Perfect observability. All relevant information is digital, structured, and complete. (e.g., A complete codebase, a fully specified database, a chess board.) |

---

### Dimension 4: Task Variability & Knowledge Breadth

**Definition:** How varied are the inputs, situations, and required knowledge across instances of this task? How broad is the expertise the agent must draw on?

**Context:** A task with low variability (every instance looks roughly the same) is easier to train via RL because the state space is effectively small and the agent encounters representative cases quickly. A task with high variability (every instance is unique, drawing on different knowledge domains) requires the agent to generalise across a vast space, making RL sample-inefficient. This also captures the *breadth* of background knowledge required: narrow-domain tasks (tax code, specific API) are easier than tasks requiring broad, cross-domain synthesis.

| Score | Description |
| ----- | ----------- |
| **1** | Extreme variability. Every instance is essentially unique, requiring synthesis across multiple knowledge domains, creative adaptation to novel situations, and broad general expertise. No two episodes look alike. (e.g., C-suite strategic decision-making, crisis management.) |
| **2–3** | High variability. Instances differ substantially in structure, domain, and required knowledge. The agent must draw on broad expertise and adapt significantly between cases. (e.g., General management consulting, investigative journalism, complex litigation.) |
| **4–5** | Moderate variability. Instances share a common structure but differ meaningfully in content and context. Requires solid domain expertise but within a bounded field. (e.g., Medical diagnosis within a specialty, technical writing across a product line, mid-level software engineering.) |
| **6–7** | Low variability. Instances follow recognisable patterns with predictable variation. Domain knowledge is well-bounded. Most cases fit known templates with minor adaptation. (e.g., Standard contract review, routine customer support, bookkeeping.) |
| **8–9** | Very low variability. Instances are highly repetitive and formulaic. Narrow, well-defined domain knowledge suffices. (e.g., Data entry, standardised form processing, routine code linting.) |
| **10** | Zero variability. Every instance is structurally identical. (e.g., A single repeated classification task, fixed-format validation.) |

---

### Dimension 5: Sequential Decision Depth

**Definition:** How many counterfactual-sensitive decisions must be made in sequence, where earlier decisions constrain later options?

**Context:** This measures the credit-assignment difficulty of the task. A task where one decision produces one observable result has shallow depth. A task where decision A constrains what's possible at decision B, which constrains C, and so on, has deep sequential structure — making it harder for RL to attribute outcomes to specific actions. This is more informative than wall-clock duration: a chess game is short but sequentially deep; a 6-month monitoring task may be long but sequentially shallow.

| Score | Description |
| ----- | ----------- |
| **1** | Extreme sequential depth. Dozens or hundreds of contingent decisions where early choices cascade through the entire trajectory. Changing one early action potentially alters every subsequent optimal action. (e.g., Multi-year organisational strategy, complex software architecture spanning many subsystems.) |
| **2–3** | High depth. Long chains of contingent decisions. Early choices substantially constrain later options. Requires planning many steps ahead under uncertainty. (e.g., Litigation strategy, multi-phase project management, semester-long curriculum design.) |
| **4–5** | Moderate depth. Several sequential decisions where earlier choices influence but don't dominate later ones. Some ability to course-correct mid-stream. (e.g., Drafting a complex report with interdependent sections, managing a multi-email negotiation thread.) |
| **6–7** | Shallow depth. A small number of sequential decisions, most with relatively local consequences. The task mostly resolves within a single short interaction. (e.g., Writing a professional email, handling a single customer complaint, reviewing a document.) |
| **8–9** | Very shallow. One or two decision points with immediately observable outcomes. (e.g., Data entry with validation, simple document formatting, answering a factual query.) |
| **10** | Single-step. One input, one output, immediate result. (e.g., Binary classification, unit conversion, single-field validation.) |

---

### Dimension 6: Feedback Density & Decomposability

**Definition:** How frequently and specifically can the agent receive signals about its performance, and how decomposable are those signals into actionable sub-criteria?

**Context:** This measures two related but distinct properties. **Density:** Does the agent get feedback only at the end (sparse, outcome-level), or at intermediate steps along the way (dense, process-level)? **Granularity:** Is feedback a single scalar (pass/fail), or a multi-dimensional rubric indicating *which specific sub-criteria* were met or violated?

Modern Process Reward Models and Rubric-RL show that dense, decomposed feedback dramatically accelerates learning. A task where an AI judge can evaluate each step of a reasoning trace and flag specific rubric violations is far more RL-friendly than a task where the only signal is a delayed thumbs-up/thumbs-down.

| Score | Description |
| ----- | ----------- |
| **1** | Feedback is rare, extremely delayed (months to years), holistic, and confounded with external factors. No meaningful decomposition into sub-criteria is possible. (e.g., "Was this strategic decision good?" — knowable only years later.) |
| **2–3** | Feedback is delayed (weeks to months) and coarse. At best a binary pass/fail with no indication of *why*. Decomposition into sub-criteria would be forced and unreliable. |
| **4–5** | Feedback is moderately timely (hours to days) and somewhat informative. A holistic quality rating (e.g., star rating, general approval) is available but lacks specificity. Some decomposition possible but lossy. |
| **6–7** | **Rubric-Decomposable Feedback.** Feedback can be structured as a multi-criteria checklist. The agent can learn exactly *which* sub-constraints it satisfied or violated. An AI judge can provide this reliably. (e.g., "Tone: good. Accuracy: bad. Formatting: good. Completeness: partial.") |
| **8–9** | Feedback is near-immediate, dense (per-step or per-token), and highly diagnostic. Process-level verification is available alongside outcome verification. (e.g., Linter output on each code block, step-by-step proof verification.) |
| **10** | Feedback is continuous, immediate, and perfectly diagnostic. Every action produces an unambiguous signal. (e.g., Compiler errors pointing to specific lines, real-time unit test results.) |

---

### Dimension 7: Tool & Interface Accessibility

**Definition:** To what extent can the task be performed through programmatic interfaces (CLI, API, MCP) versus requiring interaction through graphical user interfaces (GUI/UI) designed for humans?

**Context:** RL agents act by sending digital signals. Tasks executable via command-line tools, APIs, or structured protocols (MCP) are natively accessible to an RL agent — it can issue actions, observe results, and iterate at machine speed. Tasks that require navigating graphical interfaces (clicking buttons, filling web forms, interpreting visual layouts) are feasible but introduce an additional layer of complexity: the agent must perceive and interact with UI elements, which is slower, more error-prone, and harder to parallelise for training. Tasks that require *no existing digital tooling* (pure knowledge work where the output is simply generated text) score high because there is no tool-interaction overhead.

| Score | Description |
| ----- | ----------- |
| **1** | The task requires complex interaction with multiple proprietary GUIs, bespoke software with no API, or systems that cannot be automated (e.g., legacy enterprise software with no scripting interface, physically operated equipment controls). |
| **2–3** | Primarily GUI-dependent. The core workflow runs through graphical interfaces that are difficult to automate. Some components might be scriptable but the critical path is not. |
| **4–5** | Mixed interface. Some steps are API/CLI-accessible, others require GUI interaction. Computer-use agents (browser automation, screen interaction) can handle parts but with friction. |
| **6–7** | Mostly programmatic. The core task can be accomplished through APIs, CLIs, or structured protocols, with occasional GUI interaction for edge cases. |
| **8–9** | Fully programmatic. The task is performed entirely through CLI, API, or MCP interfaces. Or: the task is pure text/code generation requiring no external tool interaction at all. |
| **10** | Natively machine-interfaced. The task is itself the production of structured digital output (code, data, text) with no tool interaction required, or the toolchain is specifically designed for programmatic access. |

---

### Dimension 8: Output Tangibility & Gradeability

**Definition:** Does the task produce a concrete, inspectable artifact (document, code, dataset, form, plan) that can be evaluated independently of the process that created it? Or does quality inhere primarily in the *process* — the way the task was carried out — rather than in any separable output?

**Context:** A fundamental asymmetry in RL training: tasks that produce tangible outputs are dramatically easier to build reward signals for, because evaluators (human or AI) can grade the artifact directly. Tasks where quality is primarily about the process (how you managed a conversation, how you navigated a relationship, how you ran a meeting) are harder because the "output" is diffuse, temporally extended, and inseparable from context. This dimension is independent of D1 (Verification Method) — a task can produce a tangible output that's *hard to verify* (a novel) or an intangible process that's *easy to verify* (following a scripted call protocol).

| Score | Description |
| ----- | ----------- |
| **1** | No tangible output. Quality inheres entirely in an ongoing relationship, social process, or embodied practice. There is no artifact to inspect after the fact. (e.g., Team leadership, therapeutic alliance, organisational culture management.) |
| **2–3** | Minimal tangible output. The task produces some artifacts (notes, records) but these are incidental — the core value is in the process, judgment, or interaction that generated them. Evaluating the artifacts alone misses most of what matters. (e.g., Mentoring, complex negotiation, live teaching.) |
| **4–5** | Partial tangibility. The task produces meaningful outputs (reports, plans, communications) but significant quality also depends on how the process was conducted — timing, tone, responsiveness, adaptation to context. (e.g., Project management, client relationship emails, editorial feedback.) |
| **6–7** | Mostly tangible. The task produces a clear artifact that captures the bulk of the value. Process matters somewhat (e.g., efficiency, communication during production) but the output can be evaluated largely on its own merits. (e.g., Technical reports, code modules, analysis documents, filled forms.) |
| **8–9** | Highly tangible. The task output is a well-defined artifact that can be fully evaluated in isolation. Process is irrelevant — only the output matters. (e.g., Completed spreadsheet, written code with test suite, translated document, formatted dataset.) |
| **10** | Perfectly tangible. The output is the entire task. A complete, self-contained artifact that can be verified without any knowledge of how it was produced. (e.g., A mathematical proof, compiled code, a filled tax return.) |

---

## Output Format

Return ONLY a valid JSON object.

### If the task PASSES the Physical Gate:

```json
{
  "occupation": "<occupation title>",
  "task": "<task description>",
  "physical_feasibility": {
    "justification": "<2–3 sentences>",
    "pass": true
  },
  "task_reasoning": {
    "task_type": "<generative | analytical | interactive | procedural | hybrid>",
    "core_output": "<What does this task produce, specific to occupation context>",
    "verification_bottleneck": "<The single most binding constraint on assessing quality>",
    "tool_requirements": "<What interfaces/systems the task requires, and their accessibility>",
    "binding_constraint": "<D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8>"
  },
  "dimensions": {
    "D1_verification_method": {
      "justification": "<Explain where on the verification spectrum this task falls and why>",
      "score": "<int 1–10>"
    },
    "D2_environment_simulability": {
      "justification": "<Explain if a digital simulator or LLM persona can represent the environment>",
      "score": "<int 1–10>"
    },
    "D3_state_observability": {
      "justification": "<Explain how much task-relevant context is digitally available>",
      "score": "<int 1–10>"
    },
    "D4_task_variability": {
      "justification": "<Explain how varied the instances are and how broad the required knowledge>",
      "score": "<int 1–10>"
    },
    "D5_sequential_decision_depth": {
      "justification": "<Explain the length and contingency of the decision chain>",
      "score": "<int 1–10>"
    },
    "D6_feedback_decomposability": {
      "justification": "<Explain feedback timing, density, and whether rubric-style decomposition is possible>",
      "score": "<int 1–10>"
    },
    "D7_tool_accessibility": {
      "justification": "<Explain whether the task is CLI/API-driven, GUI-dependent, or pure generation>",
      "score": "<int 1–10>"
    },
    "D8_output_tangibility": {
      "justification": "<Explain whether the task produces a gradeable artifact or quality inheres in process>",
      "score": "<int 1–10>"
    }
  }
}
```

### If the task FAILS the Physical Gate:

```json
{
  "occupation": "<occupation title>",
  "task": "<task description>",
  "physical_feasibility": {
    "justification": "<2–3 sentences>",
    "pass": false
  },
  "task_reasoning": null,
  "dimensions": null
}
```

---

## Appendix: Changelog

### v4.1 → v4.2

| Change | Rationale |
| --- | --- |
| **Step 2 added: Structured Task Reasoning** | Forces the model to commit to a holistic task characterisation (type, core output, verification bottleneck, tool requirements, predicted binding constraint) *before* scoring dimensions. This anchors reasoning, reduces anchoring bias from D1, and provides auditability — the task classification can be checked for coherence against the dimension scores. |
| **`task_reasoning` field added to JSON output** | Makes the pre-scoring reasoning visible for auditing, consistency checking, and use as a covariate in validation studies. The `binding_constraint` prediction gives a free coherence metric: when the predicted bottleneck dimension doesn't match the actual lowest score, it flags cases where the model's holistic reasoning and rubric application diverged. |
| **Step numbering updated** | Physical Gate is Step 1, Task Reasoning is Step 2, Dimension Scoring is Step 3. |

### v3.1 → v4.1

| Change | Rationale |
| --- | --- |
| **D1 rewritten as Verification Method Spectrum** | v3.1's D1 (Reward Definability) and D9 (Objectivity of Quality Standards) were collinear — both measured how objectively success could be assessed. Merged into a single dimension capturing the full spectrum of verification methods (deterministic → rubric-gradable → AI-assisted → professional human → contested), following recent RL engineering practice and expert feedback. |
| **D4 reframed as Task Variability & Knowledge Breadth** | v3.1's D4 (Action Space Tractability) was deprioritised in expert review. Replaced with a dimension capturing how varied task instances are and how broad the required background knowledge is — both directly determine RL sample efficiency. |
| **D5 reframed as Sequential Decision Depth** | v3.1's D5 (Episode Structure) emphasised start/end points and wall-clock duration. Reframed to measure the *causal depth* of the decision chain — the actual driver of credit-assignment difficulty. |
| **D6 reframed as Feedback Density & Decomposability** | v3.1's D6 measured only feedback timing. Updated to also capture granularity (scalar vs. multi-criteria rubric) and the distinction between process-level and outcome-level verification, per expert feedback and PRM advances. |
| **D7 (Safety & Reversibility) removed** | Deployment risk is not an RL *feasibility* property. Removed to keep the index focused on trainability. |
| **D7 (new): Tool & Interface Accessibility** | From expert feedback. CLI/API/MCP vs. GUI accessibility directly affects RL training throughput. |
| **D8 (new): Output Tangibility & Gradeability** | From expert feedback: "grade the output, not the process." Independent of D1 — tangible outputs can be hard to verify; intangible processes can follow verifiable scripts. |
| **D8 (Human Interaction Complexity) removed** | Under review for v4.3. Industry-dependent and overlaps with D2, D3, D1. |
| **D9 (Objectivity of Quality) absorbed into D1** | Redundant with verification method spectrum. |
| **Temporal frame narrowed to 5 years** | Aligns with pace of RL advances. |

---

**Occupation**: {{OCCUPATION}}
**Task**: {{TASK}}