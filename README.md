# Reinforcement Learning Feasibility Index

Task-level scores measuring how feasible it is to construct a reinforcement-learning (RL) environment for each occupational task in the U.S. O\*NET database. The index is analogous in spirit to Eloundou et al. (2024, *Science*)'s AI exposure index, but specifically targets RL-based automation: the more easily a task can be embedded in an RL training loop (well-defined reward, simulable environment, verifiable outcomes), the more exposed it is to capability gains from RL post-training (RLHF, RLAIF, RLVR, process-reward models).

## File

`RL_index.csv` — one row per O\*NET occupation–task pair.

| Statistic | Value |
|-----------|-------|
| Tasks scored | 17,951 |
| Occupations | 894 |
| O\*NET version | db\_30\_0 (Task Ratings) |
| Scoring model | `google/gemini-2.5-flash` (via OpenRouter) |
| Scoring prompt | v4.2 (8 dimensions + physical-feasibility gate) |
| Scale | Each dimension 1–10 (integer); index rescaled to 0–100 |

## Columns

| Column | Description |
|--------|-------------|
| `O*NET-SOC Code` | O\*NET-SOC occupation code (format `XX-XXXX.XX`) |
| `Title` | Occupation title |
| `Task ID` | O\*NET task identifier |
| `Task` | Task statement text |
| `gemini_physical_gate` | `True` if the task can be performed primarily through digital means; `False` if it irreducibly requires physical interaction |
| `gemini_physical_gate_justification` | Model's 2–3 sentence justification |
| `gemini_task_type` | One of `generative`, `analytical`, `interactive`, `procedural`, `hybrid` |
| `gemini_core_output` | What the task produces (artifact, decision, dataset, modified state, …) |
| `gemini_verification_bottleneck` | Single most binding reason quality is hard to assess |
| `gemini_tool_requirements` | Interfaces, software, or systems the task relies on |
| `gemini_binding_constraint` | Dimension predicted to score lowest |
| `gemini_D1` … `gemini_D8` | Integer 1–10 scores on the eight dimensions (see below) |
| `gemini_D1_justification` … `gemini_D8_justification` | Model's justification per dimension |
| `gemini_rl_weighted_avg` | Equal-weighted mean of `D1`–`D8` (1–10 scale) |
| `gemini_rl_index` | The headline RL Feasibility Index, rescaled to 0–100 |

Tasks that fail the physical-feasibility gate have `gemini_rl_index = 0` and null dimension scores.

## The eight dimensions

Each task is scored on:

1. **D1 — Verification method spectrum.** Where does verification fall between deterministic checking (test suite, formal checker) and contested professional judgment?
2. **D2 — Environment simulability.** How faithfully and cheaply can the task environment be replicated for RL training?
3. **D3 — State observability & context availability.** How much of the relevant state is digitally observable versus tacit or off-record?
4. **D4 — Task variability & knowledge breadth.** How much novel context must the agent handle across episodes?
5. **D5 — Sequential decision depth.** How long are the action chains, and how delayed is credit assignment?
6. **D6 — Feedback density & decomposability.** Can outcomes be decomposed into sub-rewards, or is feedback sparse and holistic?
7. **D7 — Tool & interface accessibility.** Are the required tools API-accessible or GUI-bound?
8. **D8 — Output tangibility & gradeability.** Does the task produce an inspectable artifact, or does quality inhere in the process?

Higher scores mean the task is more amenable to RL training.

## Index construction

For each task:

1. **Physical-feasibility gate.** A binary check; failing tasks receive `rl_index = 0`.
2. **Structured task reasoning.** The model commits to task type, core output, verification bottleneck, tool requirements, and a predicted binding dimension *before* scoring.
3. **Eight dimension scores.** Integer 1–10, with a 2–3 sentence justification each.
4. **Aggregate.** Equal weights across the eight dimensions:

   ```
   rl_weighted_avg = mean(D1, D2, D3, D4, D5, D6, D7, D8)        # range 1–10
   rl_index        = ((rl_weighted_avg - 1) / 9) * 100            # range 0–100
   ```

The scoring prompt instructs the model to assume the agent is fine-tuning a capable pre-trained foundation model (not learning *tabula rasa*) and to score under a five-year capability horizon that includes contemporary developments in AI-as-Judge, process reward models, and synthetic data generation.

## Reproducing the scores

The pipeline lives in the parent project repository (currently private):

- `Code/score_rl_index.py` — async OpenRouter client (50 concurrent requests), reads O\*NET `Task Ratings.xlsx`, writes one row per task.
- `Documents/rl_feasibility_scoring_promptv4.2.md.txt` — the full scoring prompt.
- `Raw_data/db_30_0_excel/Task Ratings.xlsx` — O\*NET source data.

To regenerate:

```bash
export OPENROUTER_API_KEY='sk-or-v1-...'
python Code/score_rl_index.py
```

Temperature is fixed at 0; results are still subject to small run-to-run variation because of provider-side non-determinism.

## Quick start

The snippets below compute an unweighted occupation mean, which is useful for exploration. To replicate the paper's occupation-level index, weight each task by its O\*NET task-importance rating (1–5), available in the O\*NET `Task Ratings` file:

$$\overline{\text{RL}}_j = \sum_{i \in T_j} \frac{\text{Imp}_{i,j}}{\sum_{k \in T_j} \text{Imp}_{k,j}} \cdot \text{RL}_i$$

**Python (pandas):**

```python
import pandas as pd
df = pd.read_csv("RL_index.csv")

# Unweighted occupation mean (quick exploration)
occ = (
    df.groupby(["O*NET-SOC Code", "Title"])["gemini_rl_index"]
      .mean()
      .reset_index()
      .rename(columns={"gemini_rl_index": "rl_mean"})
      .sort_values("rl_mean", ascending=False)
)
print(occ.head(20))
```

**R (data.table):**

```r
library(data.table)
dt <- fread("RL_index.csv")
occ <- dt[, .(rl_mean = mean(gemini_rl_index, na.rm = TRUE)),
          by = .(`O*NET-SOC Code`, Title)][order(-rl_mean)]
head(occ, 20)
```

## What the index is and is not

- **Is.** A task-level estimate of how feasible it is to *build* an RL environment for the task, not a forecast of when or whether automation will occur.
- **Is.** A relative ranking. The 0–100 scale is bounded by the 1–10 dimension extremes; the absolute level is interpretable only against other tasks scored under the same prompt.
- **Is not.** A measure of current LLM capability on the task (see Eloundou et al. 2024 for that).
- **Is not.** A direct measure of labour-market displacement. Exposure to RL training is upstream of adoption, organisational change, and policy.

## Caveats

- This file contains scores from a single LLM (Gemini 2.5 Flash). The paper reports multi-model robustness checks; cross-model agreement is not bundled in this release.
- O\*NET task statements vary in granularity. Tasks scored at coarse granularity (e.g. "Direct or coordinate operations") will tend toward middling scores.
- The five-year horizon judgement is the model's; users projecting further out should interpret accordingly.

## License and citation

The data are released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. If you use the index, please cite:

> Tomei, P. M., & Klein Teeselink, B. (2026). *What Jobs Can AI Learn? Measuring Exposure by Reinforcement Learning*. Working paper.

The underlying O\*NET task data are produced by the U.S. Department of Labor, Employment and Training Administration, and distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (O\*NET® is a trademark of USDOL/ETA).

## Contact

Questions, bug reports, or replication requests: open an issue on this repository or email the corresponding author.
