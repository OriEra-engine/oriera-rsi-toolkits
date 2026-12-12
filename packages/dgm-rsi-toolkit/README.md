# dgm-rsi-toolkit

Darwin Gödel Machine ([arXiv:2505.22954](https://arxiv.org/abs/2505.22954), Sakana AI & UBC,
2025) as a PenguinHarness RSI plugin, run the way the paper does.

An archive holds the Target's harness variants. Parents are drawn from it by weighted random over
sigmoid-scaled score and admitted-child count, so every archived variant keeps a non-zero
probability; a case-pass Jaccard distance breaks near-ties. A fresh **Modifier** session edits a
parent's package into one candidate; every candidate is measured on the frozen Benchmark; every
valid child is archived whatever it scored and stays parent-eligible, so a branch that scores
below its parent can still be explored later. The best variant in the archive is restored at the
end.

The paper's coding-agent / SWE-bench loop maps onto this harness as: Target-owned harness package
under a declared editable scope → the archive plus the Target's snapshots → any frozen Benchmark
of the Project evaluated through the family-shared evaluation protocol. Every departure from the
source is a declared adaptation reported with the results — the diversity signal is the one that
matters most (Jaccard distance over case-pass sets, because this harness has no embeddings).

## What it adds

- `PluginLibraryModule.cards` — the card, with a `quickStart` that runs the bundled demo.
- `PluginLibraryModule.skills` — the `dgm-rsi-toolkit` Skill: `SKILL.md` plus
  `references/{initialization,proposer,training,evaluation,demo-task}.md`.

## Demo

`references/demo-task.md` defines the whole Benchmark inline (`precise-summary`, six cases with
their statements and rubric), so the demo needs no other plugin: two generations, 18 Target
executions, 2 Modifier calls, on a fresh `summary_writer` Target.

## Scope of what it touches

Creates and writes Agents under `PROJECT_DIR/agents/<id>/` and the experiment directory under
that Agent's `scratchpad/`; spawns subagent Sessions (`run_subagent`) for the Modifier and for
measurement workers; writes the Benchmark's `scoreboard.yaml` through the shared protocol. No
network calls of its own, no sandbox changes, no reads outside the project root.

## Build

```sh
npm install
npm run build     # penguin-gen-ifaces --project tsconfig.json --out ifaces.json
```

## License

Apache-2.0.
