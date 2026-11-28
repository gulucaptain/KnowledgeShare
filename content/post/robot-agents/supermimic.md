---
title: "SuperMimic"
date: "2026-11-28T23:43:00+08:00"
lastmod: "2026-11-28T23:43:00+08:00"
summary: "用单个可微世界模型规模化训练人形机器人全身动作跟踪策略。"
tags: ["Robot Agents & Manipulation"]
website: "https://supermimic.github.io/"
paper_title: "SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model"
paper_acronym: "SuperMimic"
project_url: "https://supermimic.github.io/"
paper_url: "https://arxiv.org/abs/2610.28480"
code_url: "https://github.com/HybridRobotics/supermimic"
thumbnail: "images/robot-agents/supermimic.jpg"
thumbnail_alt: "多个人形机器人跟踪翻滚等动作的仿真演示"
thumbnail_caption: "SuperMimic · 官方仿真演示图"
thumbnail_source: "https://supermimic.github.io/media/grid/grid_flips-11x6_FFFFFF-loop_still.jpg"
draft: false
---

世界模型从刚体仿真数据学习共享动力学，并与跟踪策略同步训练。短程预测中的解析梯度帮助减少策略训练开销。论文在 Unitree G1 真机上展示了多种全身动作。

原清单标注为 CoRL 2026 Best Paper，奖项尚待会议或作者官方来源确认。
