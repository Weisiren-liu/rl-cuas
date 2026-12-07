# rl-cuas

`rl-cuas` 是一个面向反无人机集群场景的 Python 仿真项目。它基于 Gymnasium 构建仿真环境，用于在统一的环境接口下比较随机策略、规则策略和深度强化学习策略。

## 仿真、训练与评估

- **仿真** 支持场景渲染，可查看每轮仿真中的状态变化。
- **训练** 使用 Stable-Baselines3 和 sb3-contrib，包含 PPO 与 MaskablePPO 两种训练实现，并记录 TensorBoard 日志。
- **评估** 提供单策略评估和多策略对比。已有训练曲线和评估图表见 [`results/img/`](results/img/)，训练日志见 [`results/tb/`](results/tb/)。

## 开发环境

项目的开发环境为 Linux 和 Python 3.12 或更高版本。安装 [uv](https://github.com/astral-sh/uv) 后，在仓库根目录同步依赖。

```sh
uv sync
```

## 仓库结构

| 路径 | 内容 |
| --- | --- |
| [`src/rl_cuas/environment/`](src/rl_cuas/environment/) | Gymnasium 仿真环境与渲染 |
| [`src/rl_cuas/control_policies/`](src/rl_cuas/control_policies/) | 随机策略、规则策略与强化学习策略 |
| [`src/rl_cuas/train/`](src/rl_cuas/train/) | 训练流程、策略网络与日志 |
| [`src/rl_cuas/evaluation/`](src/rl_cuas/evaluation/) | 策略评估与对比绘图 |
| [`src/rl_cuas/cli.py`](src/rl_cuas/cli.py) | `rl-cuas-cli` 命令行入口 |
| [`examples/`](examples/) | 示例配置与绘图脚本 |
| [`tests/`](tests/) | 策略测试 |

## 开源许可

本项目采用 MIT 许可证，详见 [LICENSE](LICENSE)。
