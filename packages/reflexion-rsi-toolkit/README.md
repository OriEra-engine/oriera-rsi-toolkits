# reflexion-rsi-toolkit

Reflexion ([arXiv:2303.11366](https://arxiv.org/abs/2303.11366), Shinn et al., 2023) as a
PenguinHarness RSI plugin, run the way the paper does.

After every measured trial, a **Reflector** — a fresh subagent session on the Session's own
model — distills the score matrix and the failed cases' public statements into one short written
reflection in the Target's episodic buffer. The Target reads that buffer before its next trial,
and the best-scoring trial is restored at the end.

The paper's feedback is textual self-reflection rather than weight updates; that translation is
direct here. Two adaptations are declared and reported: the Reflector reads the score matrix and
public statements rather than full trajectories (the family's measurement-feedback convention),
and the buffer keeps the last 3 reflections.

## What it adds

- `PluginLibraryModule.cards` — the card, with a `quickStart` that runs the bundled demo.
- `PluginLibraryModule.skills` — the `reflexion-rsi-toolkit` Skill: `SKILL.md` plus
  `references/{initialization,reflector,training,evaluation,demo-task}.md`.

## Demo

`references/demo-task.md` defines the whole Benchmark inline (`precise-summary`, six cases with
their statements and rubric), so the demo needs no other plugin: two trials, 12 Target
executions, 1 Reflector call, on a fresh `summary_writer` Target.

## Scope of what it touches

Creates and writes Agents under `PROJECT_DIR/agents/<id>/` and the experiment directory under
that Agent's `scratchpad/`; spawns one subagent Session (`run_subagent`) for the Reflector and
workers for measurement; writes the Benchmark's `scoreboard.yaml` through the shared protocol.
No network calls of its own, no sandbox changes, no reads outside the project root.

## Build

```sh
npm install
npm run build     # penguin-gen-ifaces --project tsconfig.json --out ifaces.json
```

## License

Apache-2.0.
