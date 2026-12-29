# Multi-Agent Reinforcement Learning

Research software from the [ULB Machine Learning Group](https://mlg.ulb.ac.be/) for studying how agents cooperate. We ask two questions about a task. Can a team succeed while exhibiting a particular kind of cooperation? Does every successful team have to exhibit it?

## Projects

| Project | What you can do |
| --- | --- |
| [multi-agent-rlenv](https://github.com/ulb-mlg/multi-agent-rlenv) | Use the [MARLEnv Python interface](https://ulb-mlg.github.io/multi-agent-rlenv/marlenv.html) to build environments, record episodes and replay trajectories. |
| [marlcoop](https://github.com/ulb-mlg/marlcoop) | Analyse trajectories with temporal cooperation graphs, certify cooperation requirements within a time horizon and generate pools of tasks. Includes Rust and Python interfaces. |
| [marl-escape](https://github.com/ulb-mlg/marl-escape) | Build and replay cooperative grid puzzles where agents hold buttons to let others pass through doors. Implements the MARLEnv interface and supplies the task encoding for marlcoop. |
| [Overcooked](https://github.com/ulb-mlg/overcooked) | Study how agents coordinate to prepare and deliver meals in a shared kitchen. |

[Browse MARL repositories](https://github.com/orgs/ulb-mlg/repositories?q=topic%3Amarl) · [Research team](https://github.com/orgs/ulb-mlg/teams/multi-agent-reinforcement-learning)

## Try a two-room puzzle

Both agents start on the same side of a door. One holds a button while the other crosses. The first agent can only follow if a teammate holds the far button. Can the team escape in seven steps without reciprocal help?

Install [uv](https://docs.astral.sh/uv/), a Rust toolchain supporting edition 2024 and a C++ compiler. Clone the two repositories side by side so that uv can resolve the local marlcoop dependency. The commands below assume GitHub SSH access.

```sh
git clone git@github.com:ulb-mlg/marlcoop.git
git clone git@github.com:ulb-mlg/marl-escape.git
cd marl-escape
uv sync --locked
uv run python examples/replay.py escape.html
```

Open `escape.html` to step through a solution. To check **all** successful plans within the same horizon, start `uv run python` in the same directory and run the following query.

```python
import marlcoop as coop
from marl_escape import two_rooms

env = two_rooms()
result = coop.certify(env, coop.inter(2), horizon=7)
assert result.requires
assert result.witness is not None
print(env.analyse(result.witness).events)
```

The solver finds a successful plan and rules out any successful plan without reciprocal help within seven steps. The printed events identify who helped whom and when.

## Related software

- [Laser Learning Environment](https://github.com/yamoling/lle) is a gridworld where agents can shield one another from lasers.

For implementation questions or bug reports, open an issue in the relevant project.
