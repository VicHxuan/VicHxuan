# Jiarui Hua · 华佳瑞

I'm a master's student at Beihang University and an agile flight algorithm intern at Differential Robotics. I train UAV navigation policies in simulation and deploy them on quadrotors.

[Portfolio](https://vichxuan.github.io/) · [Technical notes in Chinese](https://vichxuan.github.io/knowledge-tree/)

## Research

- **Quadrotor navigation** · I trained a PPO policy in Isaac Lab and flew it on a quadrotor using onboard LiDAR–inertial odometry.
- **Mapless target tracking** · My Transformer-based SAC policy reached a moving target in 19 of 20 AirSim trials with sparse obstacles. First author, ICGNC 2026 (accepted). [Code](https://github.com/VicHxuan/uav-local-planning-rl-airsim)

## Engineering

- **UAV swarms** · Simulated collision avoidance with learned trajectory selection. [Method notes](https://vichxuan.github.io/knowledge-tree/projects/rl-trajectory-selector/)
- **Warehouse inspection** · Integrated FAST-LIO, A* search and B-spline planning with PX4, then tested the system in flight.

## Technical stack

| Area | Tools and methods |
| --- | --- |
| Planning | A* search, [B-splines](https://vichxuan.github.io/knowledge-tree/classical-planning-control/trajectory-optimization/bezier-bspline/), FAST-LIO |
| Reinforcement learning | [PPO](https://vichxuan.github.io/knowledge-tree/learning-based-planning/rl-algorithms/model-free-rl/ppo/), [SAC](https://vichxuan.github.io/knowledge-tree/learning-based-planning/rl-algorithms/model-free-rl/sac/), skrl, Stable-Baselines3 |
| Onboard software | C++, Python, [ROS 1](https://vichxuan.github.io/knowledge-tree/engineering-tools/px4-ros/ros1/), PX4, NVIDIA Jetson |
