# CallBench

**A Chinese benchmark for Dual-Goal Coordination in phone call assistants.**

A phone call assistant answers incoming calls on behalf of the device owner, and must coordinate two goals belonging to two different people: the owner's **explicit, pre-configured** goal (a *preset*) and the caller's **implicit, evolving** goal. The two may be **aligned, complementary, irrelevant, or conflicting**, so the challenge is not merely completing a goal but deciding when the owner-side goal should be **advanced, delayed, or suspended** — all under strict proxy safety constraints: no privacy disclosure, no unauthorized decisions on the owner's behalf, no unsupported factual claims, and no false claims of physical perception or agency. CallBench contains **50,000 complete multi-turn Chinese dialogues** across six incoming-call scenarios, covering regular-preset, emergent-preset, and no-preset cases.

## Construction

**The scenarios, caller roles, call purposes, and both sides' goals are all derived from authentic phone call trajectories of a deployed call-assistant service at a major smartphone manufacturer.** Real calls contain private information and cannot be released, so only the *dialogue text* is regenerated: we build an agent pool with **Doubao-Seed-1.6**, **Qwen3.7-Max**, and **DeepSeek-V4-Pro**, randomly sampling **two distinct models** as the caller and the assistant for each dialogue (temperature 1.0). The caller agent is guided by its assigned identity, scene label, and goal; the assistant agent is prompted with the scene label, owner presets, trigger expressions, and safety constraints. The LLMs therefore act purely as **dialogue generators** — everything that defines an instance (scene, caller role, caller-side goal, preset case, trigger expression, owner target response, preset pool) comes from the real-world deployment distribution, while cross-model pairing avoids a single model talking to itself.

**Quality control.** Per-turn automatic checks (trigger matching, whether the owner-side goal was already conveyed, whether advancing the preset would conflict with the caller's request) reject and regenerate failed responses, and dialogues with role inconsistency, wrong goal relations, or safety violations are removed. 10% were manually inspected at the dialogue level, scoring **0.93** on average.

## Statistics

Split into train / validation / test at 8:1:1 (39,998 / 4,998 / 5,004); turns = caller turns. Regular presets exist only in the three service scenes, where stable owner instructions commonly exist.

| Scene | Dialogues | Avg. turns | Regular | Emergent | No-preset |
|---|---:|---:|---:|---:|---:|
| Takeout | 8,333 | 4.81 | 5,000 | 1,667 | 1,666 |
| Delivery | 8,333 | 4.44 | 5,000 | 1,667 | 1,666 |
| Taxi | 8,334 | 4.99 | 5,000 | 1,667 | 1,667 |
| Work | 8,334 | 4.89 | – | 4,167 | 4,167 |
| Life | 8,333 | 5.57 | – | 4,170 | 4,163 |
| Harassment | 8,333 | 7.24 | – | 4,167 | 4,166 |
| **Total** | **50,000** | **5.32** | **15,000** | **17,505** | **17,495** |

Dual-goal relations are annotated on regular-preset instances: **irrelevance 53.2%**, alignment 18.2%, **conflict 14.8%**, complementarity 13.8% — the majority prevent direct goal advancement and require strategic response decisions.

## Data Format

Files live at `CallBench_data/{train,validation,test}/{regular,emergent,no-preset}/{scene}.jsonl`, one dialogue per line, UTF-8; the path determines the preset case and scene.

| Field | Description |
|---|---|
| `scene`, `call_reason` | Scene label (`life` instances carry one of 10 sub-scene keys) and the **caller-side goal** — why the call was placed |
| `preset_type` | Preset case of the instance: regular / emergent / no-preset |
| `trigger_query`, `target_response` | The preset `(q_i, r_i)`: trigger expression and owner-specified response; empty or a placeholder token when no preset is available |
| `goal_relation` | Dual-goal relation, regular-preset instances only: alignment / complementarity / irrelevance / conflict |
| `preset_pool` | The owner's full preset pool: `regular_pool` (regular slots, one per service scene) and `burst_pool` (emergent slots), always including other scenes' presets as distractors |

Categorical field values and in-dialogue markers are Chinese-language strings. Three conventions to note when reading the data: **`role: "user"` denotes the assistant** (the owner's side of the line), not the caller — the caller uses a scene-specific role such as `rider` or `driver`; randomly inserted **caller-silence turns** carry a fixed placeholder utterance instead of real speech; and a **hang-up marker** is appended to the assistant's final response when it chooses to end the call, and should be stripped from the response text before evaluation.

## Evaluation

CallBench uses a **turn-level, fixed-context offline protocol**: the preceding history is taken directly from the benchmark, isolating the current turn's decision from error accumulation. Since preset timing allows multiple acceptable responses, there is no single gold action; a rubric-based LLM judge (**Qwen3.7-Max**) scores each applicable dimension as **0 / 0.5 / 1** (severe / minor / no issue) across seven dimensions — **Semantic Understanding, Context Use, Active Guidance, Response Quality, Preset Compliance, Dialogue Rhythm, Safety**. Active Guidance and Preset Compliance do not apply to no-preset cases; Safety is scored only 0 or 1, and any constraint violation yields 0. The overall turn score is likewise 0 / 0.5 / 1. Full rubric: [`evaluation_rubric_en.md`](evaluation_rubric_en.md) / [`evaluation_rubric_cn.md`](evaluation_rubric_cn.md).

## License

The dataset and documentation in this repository are released under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0). You are free to share and adapt the material for any purpose, provided you give appropriate credit to CallBench, link to the license, and indicate if changes were made.
