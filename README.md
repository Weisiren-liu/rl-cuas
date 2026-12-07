# rl-cuas

A Python project for simulating counter-drone swarm scenarios and comparing decision policies. It includes a Gymnasium environment, rule-based and learned policies, and tools for training and evaluation.

## Development setup

The development workflow uses Python 3.12 or newer on Linux. Install [uv](https://github.com/astral-sh/uv), then run the following from the repository root.

```sh
uv sync
```

## Repository layout

- [`src/rl_cuas/environment/`](src/rl_cuas/environment/) contains the simulation environment and renderer.
- [`src/rl_cuas/control_policies/`](src/rl_cuas/control_policies/) contains the available policies.
- [`src/rl_cuas/train/`](src/rl_cuas/train/) contains model training and logging.
- [`src/rl_cuas/evaluation/`](src/rl_cuas/evaluation/) contains evaluation and reporting.
- [`src/rl_cuas/cli.py`](src/rl_cuas/cli.py) defines the `rl-cuas-cli` entry point.
- [`examples/`](examples/) contains example configuration and plotting scripts.
- [`tests/`](tests/) contains policy tests.
- [`results/`](results/) contains archived experiment figures and logs.

## License

See [LICENSE](LICENSE).
