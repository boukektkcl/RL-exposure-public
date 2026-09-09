# Reinforcement Learning Feasibility Index

Task-level scores measuring how feasible it is to construct a reinforcement-learning (RL) environment for each occupational task in the U.S. O\*NET database, plus the occupation-level index built from them. The index is analogous in spirit to Eloundou et al. (2024, *Science*)'s AI exposure index, but specifically targets RL-based automation: the more easily a task can be embedded in an RL training loop (well-defined reward, simulable environment, verifiable outcomes), the more exposed it is to capability gains from RL post-training (RLHF, RLAIF, RLVR, process-reward models).

This is the data release for *What Jobs Can AI Learn? Measuring Exposure by Reinforcement Learning* (Tomei and Klein Teeselink, 2026). The files reproduce the numbers in the paper exactly.

## Release notes (September 2026)

- The main index is now scored by **Gemini 3.8 Flash** (`google/gemini-3.8-flash`). The April 2026 release used Gemini 2.5 Flash; it remains available under the tag [`v1-gemini-2.5-flash`](https://github.com/boukektkcl/RL-exposure-public/tree/v1-gemini-2.5-flash).
- Column prefixes changed from `gemini_` to `gemini38_` to match the scoring code.
- New: the occupation-level index (`RL_index_occupation.csv`).
- New: task- and occupation-level scores from two further annotators, GPT-5.6 Luna and GLM-5.3, used in the paper's robustness checks (`robustness/`).

## Files

| File | Rows | Content |
|------|------|---------|
| `RL_index.csv` | 17,951 | Task-level scores, Gemini 3.8 Flash (main specification) |
| `RL_index_occupation.csv` | 894 | Occupation-level index, importance-weighted mean of task scores |
| `robustness/RL_index_luna.csv` | 17,951 | Task-level scores, GPT-5.6 Luna |
| `robustness/RL_index_glm53.csv` | 17,951 | Task-level scores, GLM-5.3 |
| `robustness/RL_index_occupation_all_models.csv` | 2,682 | Occupation-level index for all three annotators (894 occupations each) |
| `rl_feasibility_scoring_prompt_v4.2.md` | | The scoring rubric sent to every model |

### Main specification at a glance

| Statistic | Value |
|-----------|-------|
| Occupation--task pairs | 17,951 |
| Tasks with a valid score | 17,893 (58 missing, see below) |
| Occupations | 894 (all retain at least one scored task) |
| O\*NET version | 30.0 (August 2025 release), Task Ratings file |
| Scoring model | `google/gemini-3.8-flash` via OpenRouter |
| Scoring prompt | v4.2 (physical-feasibility gate + structured task reasoning + 8 dimensions) |
| API settings | temperature 0, max output tokens 4,000, reasoning effort `medium`, JSON-object output |
| Scale | Each dimension 1--10 (integer); index rescaled to 0--100 |

## Columns

### Task-level files

The three task-level files share one layout. The prefix is `gemini38_` in `RL_index.csv`, `luna_` in `robustness/RL_index_luna.csv`, and `glm53_` in `robustness/RL_index_glm53.csv`.

| Column | Description |
|--------|-------------|
| `O*NET-SOC Code` | O\*NET-SOC occupation code (format `XX-XXXX.XX`) |
| `Title` | Occupation title |
| `Task ID` | O\*NET task identifier |
| `Task` | Task statement text |
| `<prefix>_physical_gate` | `True` if the task can be performed primarily through digital means; `False` if it irreducibly requires physical interaction |
| `<prefix>_physical_gate_justification` | Model's 2--3 sentence justification |
| `<prefix>_task_type` | One of `generative`, `analytical`, `interactive`, `procedural`, `hybrid` |
| `<prefix>_core_output` | What the task produces (artifact, decision, dataset, modified state, ...) |
| `<prefix>_verification_bottleneck` | Single most binding reason quality is hard to assess |
| `<prefix>_tool_requirements` | Interfaces, software, or systems the task relies on |
| `<prefix>_binding_constraint` | Dimension predicted to score lowest |
| `<prefix>_D1` ... `<prefix>_D8` | Integer 1--10 scores on the eight dimensions (see below) |
| `<prefix>_D1_justification` ... `<prefix>_D8_justification` | Model's justification per dimension |
| `<prefix>_rl_weighted_avg` | Equal-weighted mean of `D1`--`D8` (1--10 scale, rounded to 2 decimals) |
| `<prefix>_rl_index` | The headline RL Feasibility Index, rescaled to 0--100 (rounded to 1 decimal) |

Three kinds of rows occur:

- **Gate failures** have `<prefix>_physical_gate = False`, `<prefix>_rl_index = 0`, and empty task-reasoning and dimension columns.
- **Gate passes** have all columns filled.
- **Missing scores** have an empty `<prefix>_rl_index`. For Gemini 3.8 Flash, 8 tasks have no gate decision (the model returned malformed JSON) and 50 tasks pass the gate but lack a complete set of dimension scores. The paper excludes these 58 tasks rather than assigning a zero. GPT-5.6 Luna has 4 missing scores and GLM-5.3 has 24.

### Occupation-level files

| Column | Description |
|--------|-------------|
| `model`, `model_tag` | Annotator (only in `robustness/RL_index_occupation_all_models.csv`): `gemini38`, `luna`, `glm53` |
| `onet_code` | O\*NET-SOC occupation code |
| `occ_title` | Occupation title |
| `soc_major` | Two-digit SOC major group |
| `soc_label` | Major group label |
| `rl_mean` | **Occupation-level RL Feasibility Index**: O\*NET importance-weighted mean of task scores (the measure used throughout the paper) |
| `rl_unweighted` | Unweighted mean of task scores |
| `rl_sd` | Standard deviation of task scores within the occupation |
| `n_tasks` | Number of tasks with a valid score |

## The eight dimensions

Each task that passes the gate is scored on:

1. **D1 -- Verification method spectrum.** Where does verification fall between deterministic checking (test suite, formal checker) and contested professional judgment?
2. **D2 -- Environment simulability.** How faithfully and cheaply can the task environment be replicated for RL training?
3. **D3 -- State observability and context availability.** How much of the relevant state is digitally observable versus tacit or off-record?
4. **D4 -- Task variability and knowledge breadth.** How much novel context must the agent handle across episodes?
5. **D5 -- Sequential decision depth.** How long are the action chains, and how delayed is credit assignment?
6. **D6 -- Feedback density and decomposability.** Can outcomes be decomposed into sub-rewards, or is feedback sparse and holistic?
7. **D7 -- Tool and interface accessibility.** Are the required tools API-accessible or GUI-bound?
8. **D8 -- Output tangibility and gradeability.** Does the task produce an inspectable artifact, or does quality inhere in the process?

Higher scores mean the task is more amenable to RL training.

## Index construction

For each occupation--task pair:

1. **Physical-feasibility gate.** A binary check; failing tasks receive `rl_index = 0`.
2. **Structured task reasoning.** The model commits to task type, core output, verification bottleneck, tool requirements, and a predicted binding dimension *before* scoring.
3. **Eight dimension scores.** Integer 1--10, each preceded by a 2--3 sentence justification.
4. **Task index.** Equal weights across the eight dimensions:

   ```
   rl_weighted_avg = mean(D1, D2, D3, D4, D5, D6, D7, D8)        # range 1-10
   rl_index        = ((rl_weighted_avg - 1) / 9) * 100            # range 0-100
   ```

5. **Occupation index.** The importance-weighted mean of task scores, using the O\*NET 30.0 task-importance rating (1--5) from the `Task Ratings` file. Tasks without a valid score are dropped and the weights are renormalised over the remaining tasks of the occupation:

   $$\overline{\text{RL}}_j = \sum_{i \in T_j} \frac{\text{Imp}_{i,j}}{\sum_{k \in T_j} \text{Imp}_{k,j}} \cdot \text{RL}_i$$

The scoring prompt instructs the model to condition on the occupation (the same task text can score differently for a Legal Secretary and a Chief Executive), to assume the agent is fine-tuning a capable pre-trained foundation model rather than learning *tabula rasa*, and to score under a five-year capability horizon that includes AI-as-Judge, process reward models, and synthetic data generation.

Summary of the main specification: among the 17,893 scored tasks, 43.9% fail the gate and score zero; the 10,045 scored gate-passing tasks have a mean of 52.0. The task-level mean is 29.2 (SD 28.9, median 27.8). The occupation-level index has mean 29.0 (SD 18.5); 47 occupations score zero because every scored task fails the gate. The importance-weighted and unweighted occupation means correlate at 0.9995.

## Robustness annotators

The paper re-scores all 17,951 pairs with two further models using the same prompt, temperature 0, reasoning effort `medium`, and JSON-object output.

| Model | OpenRouter id | Max output tokens | Provider | Missing scores | Gate failures (% of scored) | Task mean | Occupation mean |
|-------|---------------|-------------------|----------|----------------|-----------------------------|-----------|-----------------|
| Gemini 3.8 Flash (main) | `google/gemini-3.8-flash` | 4,000 | automatic routing | 58 | 43.9 | 29.2 | 29.0 |
| GPT-5.6 Luna | `openai/gpt-5.6-luna` | 4,000 | automatic routing | 4 | 42.8 | 29.8 | 29.3 |
| GLM-5.3 | `z-ai/glm-5.3` | 16,000 | pinned to Z.AI (no fallbacks) | 24 | 43.5 | 33.6 | 33.1 |

Agreement between annotators (task-level statistics use the 17,866 tasks scored by all three models; occupation-level statistics use all 894 occupations):

| Pair | Task-level Pearson | Gate agreement (%) | Occupation-level Pearson | Occupation-level Spearman |
|------|--------------------|--------------------|--------------------------|---------------------------|
| Gemini 3.8 Flash / GPT-5.6 Luna | 0.898 | 95.3 | 0.971 | 0.970 |
| Gemini 3.8 Flash / GLM-5.3 | 0.870 | 94.1 | 0.965 | 0.964 |
| GPT-5.6 Luna / GLM-5.3 | 0.868 | 93.6 | 0.970 | 0.969 |

All three models rank Computer and Mathematical occupations highest, followed by Office and Administrative Support, and Construction lowest. GLM-5.3 gives higher scores to gate-passing tasks (conditional mean 59.6 against 52.0 for Gemini 3.8 Flash and 52.1 for GPT-5.6 Luna).

## Reproducing the scores

The pipeline lives in the parent project repository (currently private):

- `Code/score_rl_index_three_models.py` scores every occupation--task pair with the three models through the OpenRouter chat-completions endpoint (50 concurrent requests, up to 3 attempts per task with exponential backoff, 120 s timeout). The rubric with the occupation title and task text substituted in is sent as a single user message. The script writes one CSV per model and a combined file; the task-level files here are those per-model column blocks. Re-running it only scores rows that still have no score.
- `Code/Robustness_all_models.R` builds the occupation-level index (importance weights from `Raw_data/db_30_0_excel/Task Ratings.xlsx`) and runs every analysis in the paper for each annotator. The occupation-level files here are its output.
- `Documents/rl_feasibility_scoring_promptv4.2.md.txt` is the scoring prompt (identical to `rl_feasibility_scoring_prompt_v4.2.md` in this repository).

To regenerate the task-level scores:

```bash
export OPENROUTER_API_KEY='sk-or-v1-...'
python Code/score_rl_index_three_models.py
```

Temperature is fixed at 0; results are still subject to small run-to-run variation because of provider-side non-determinism.

## Quick start

The paper's occupation-level index is in `RL_index_occupation.csv` (column `rl_mean`). The snippets below rebuild an unweighted occupation mean from the task file, which is useful for exploration.

**Python (pandas):**

```python
import pandas as pd
df = pd.read_csv("RL_index.csv", low_memory=False)

occ = (
    df.groupby(["O*NET-SOC Code", "Title"])["gemini38_rl_index"]
      .mean()
      .reset_index()
      .rename(columns={"gemini38_rl_index": "rl_mean_unweighted"})
      .sort_values("rl_mean_unweighted", ascending=False)
)
print(occ.head(20))

# The paper's importance-weighted index
occ_paper = pd.read_csv("RL_index_occupation.csv").sort_values("rl_mean", ascending=False)
print(occ_paper.head(20))
```

**R (data.table):**

```r
library(data.table)
fTasks <- fread("RL_index.csv")
fOcc <- fTasks[, .(rl_mean_unweighted = mean(gemini38_rl_index, na.rm = TRUE)),
               by = .(`O*NET-SOC Code`, Title)][order(-rl_mean_unweighted)]
head(fOcc, 20)

# The paper's importance-weighted index
fOccPaper <- fread("RL_index_occupation.csv")[order(-rl_mean)]
head(fOccPaper, 20)
```

## What the index is and is not

- **Is.** A task-level estimate of how feasible it is to *build* an RL environment for the task, not a forecast of when or whether automation will occur.
- **Is.** A relative ranking. The 0--100 scale is bounded by the 1--10 dimension extremes; the absolute level is interpretable only against other tasks scored under the same prompt.
- **Is not.** A measure of current LLM capability on the task (see Eloundou et al. 2024 for that).
- **Is not.** A direct measure of labour-market displacement. Exposure to RL training is upstream of adoption, organisational change, and policy.

## Caveats

- The main index comes from a single LLM annotator (Gemini 3.8 Flash). The `robustness/` files let users check how much any result depends on that choice; the paper finds occupation-level correlations of 0.965 or higher across annotators, but individual occupations can move.
- Levels differ across annotators (GLM-5.3 scores about 4 points higher on average), so rankings are more comparable across models than levels.
- 58 tasks have no valid score in the main file. Downstream users should drop them (as the paper does) or treat them explicitly.
- O\*NET task statements vary in granularity. Tasks scored at coarse granularity (e.g. "Direct or coordinate operations") will tend toward middling scores.
- The five-year horizon judgement is the model's; users projecting further out should interpret accordingly.

## License and citation

The data are released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. If you use the index, please cite:

> Tomei, P. M., & Klein Teeselink, B. (2026). *What Jobs Can AI Learn? Measuring Exposure by Reinforcement Learning*. Working paper.

The underlying O\*NET task data are produced by the U.S. Department of Labor, Employment and Training Administration, and distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (O\*NET® is a trademark of USDOL/ETA).

## Version history

- **v2 (September 2026).** Main annotator Gemini 3.8 Flash; occupation-level index added; GPT-5.6 Luna and GLM-5.3 robustness scores added.
- **v1 (April 2026, tag `v1-gemini-2.5-flash`).** Task-level scores from Gemini 2.5 Flash.

## Contact

Questions, bug reports, or replication requests: open an issue on this repository or email the corresponding author.
