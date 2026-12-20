# Parthiv Godrihal

I build tools for debugging AI agents and testing how reinforcement learning policies behave when conditions change.

## Selected work

**[SpanQuarry](https://github.com/Parthivgod/spanquarry)** · Python, FastAPI, Redis Streams, React<br>
Follow a Python agent run live, then replay the trace to find repeated calls, timeouts, and delegation cycles. [Run the self-hosted release](https://github.com/Parthivgod/spanquarry/releases/tag/v0.1.0) or [explore the architecture](https://github.com/Parthivgod/spanquarry/blob/main/PROJECT_OVERVIEW.md).

**[RLShiftLab](https://github.com/Parthivgod/RLShiftLab)** · Python, Gymnasium<br>
How much does a policy rely on precise observations? In the [CartPole example](https://github.com/Parthivgod/RLShiftLab/blob/main/examples/cartpole_heuristic.py), the angle-and-velocity heuristic averaged 500 points with clean inputs and 267.4 with observation noise at σ = 0.2. Each condition used the same 100 reset seeds. [See the curves](https://github.com/Parthivgod/RLShiftLab/blob/main/docs/cartpole-degradation.png).

**[EnvForge-Bench](https://github.com/Parthivgod/EnvForgeBench)** · LLM evaluation, reinforcement learning<br>
Can a model turn a task description into a playable environment? This [120-task benchmark](https://github.com/Parthivgod/EnvForgeBench/tree/main/benchmark/v1) checks generated environments for solvability, constraint matching, and learning under a fixed training budget.

**[CodeForge](https://github.com/Parthivgod/CodeForge)** · Tree-sitter, FastAPI, React<br>
Explore how a monolith could be split into services. Inspect the dependency graph and review candidate boundaries before changing the code.

## Simulation and games

**[F1TENTH track transfer](https://github.com/Parthivgod/f1tenth-track-transfer)** · A frozen imitation policy completed 80 of 80 simulated laps across four circuits at 2 m/s in one evaluation.

**[Pocket Heist](https://github.com/Parthivgod/pocket-heist)** · A deterministic stealth game with matching results for 100 seeds in Node.js and Chromium.
