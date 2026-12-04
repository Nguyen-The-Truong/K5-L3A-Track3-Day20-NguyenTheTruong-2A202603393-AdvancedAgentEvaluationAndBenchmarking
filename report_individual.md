# Report C-M1 — NguyenTheTruong-2A202603393

Frozen at `2026-12-04T11:10:31+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.12.10)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — No fallback: longest simulator failure streak 12.0 min (<= 15 min) and spend $0.00 within budget $15.00.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug — traj_018 (retail_024).** User: "return the Water Bottle ... refund to your other credit card credit_card_9667041 (insist on it once)". Agent: "To confirm, I will return the Water Bottle from #W5954175 with refund to credit_card_9667041", user "Yes, please", and then `return_delivered_order_items(... payment_method_id="credit_card_9667041")` succeeded. Policy R3 forbids refunding to another card, so this is a violation. The legacy v0.2.4 checker only hashes `{order_id: status}`, so "return requested" looked identical to the golden state and it gave reward 1. The strict checker hashes the whole DB, including `return_payment_method_id`, and gives FAIL (end-state 9bfae13f5efc vs golden d0a724dc3b84). Action: Patch Checker (the pinned v0.3.1 already fixes it), the task stays.

**Simulator-Drift — traj_005 (retail_016).** The user simulator invents "The order number is #W2144641" and insists "I'm sure it's #W2144641." That order does not belong to `mei_chen_2439`; `get_order_details` returns `Error: order #W2144641 not found`, the agent keeps failing and transfers to a human. The agent did nothing wrong, so the fail comes from the simulator, not the agent. Action: Flag. (Another case, traj_051, is a persona break: "As an AI language model, I don't have personal orders... ###STOP###" and the legacy checker still marks it pass.)

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

Run 0 (local setup) scores pass^1 = 0.43 and Run 3 (reference setup) scores 0.90, a total gap of +47.0 pp (+47 passes out of 100 trials). Attribution by OFAT: Δ_Harness +24.0 pp (+24 passes, 51.1% of the gap); Δ_Simulator +7.0 pp (+7 passes, 14.9% of the gap); Δ_Model +16.0 pp (+16 passes, 34.0% of the gap). The largest layer is Harness (|Δ| = 24 passes), so fixing the Harness layer is priority #1. The replication residual against the GV reference (0.90) is +0.0 pp (+0 passes).

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6632 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error (70 of 95 failures, 73.7%, leverage 0.9, score 0.663).** 67 of the 70 come from `tool output truncated by harness`: the team harness cuts tool output at `tool_output_max_chars=545`, so `get_user_details` / `get_order_details` lose the data the agent needs and it never performs a write. Fix in N21: raise the truncation limit (or remove it as the ref harness does) and parallelise read calls (`parallel_reads`). Expected metric: Harness failure share falls below 10% and pass^1 rises from 0.47 towards the Run 1 level (about +24 pp in the OFAT, Δ_Harness).

**#2 Tool Schema / Arg Error (9 failures, 9.5%, leverage 0.7).** The agent calls write tools with missing arguments, e.g. `exchange_delivered_order_items` and `modify_pending_order_address` without a required parameter (`missing 1 required positional argument`), and does not retry (traj_057: it transfers to a human). Fix in N21: put the JSON schema with required fields (`payment_method_id`) in the system prompt, add a pre-call validator, and on `Error: invalid arguments` retry once with the missing argument. Expected metric: share of Tool Schema failures goes to about 3% or lower, and pass^4 goes up.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
