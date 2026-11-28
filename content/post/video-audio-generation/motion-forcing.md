---
title: "Motion Forcing"
date: "2026-11-28T23:43:00+08:00"
lastmod: "2026-11-28T23:43:00+08:00"
summary: "通过稀疏运动点、动态深度和外观渲染三个阶段生成可控视频。"
tags: ["Video & Audio"]
website: "https://tianshuo-xu.github.io/Motion-Forcing/"
paper_title: "Motion Forcing: A Decoupled Framework for Robust Video Generation in Motion Dynamics"
paper_acronym: "Motion Forcing"
project_url: "https://tianshuo-xu.github.io/Motion-Forcing/"
paper_url: "https://arxiv.org/abs/2603.10408"
thumbnail: "images/video-audio-generation/motion-forcing.jpg"
thumbnail_alt: "从稀疏运动点到动态深度和视频外观的流程图"
thumbnail_caption: "Motion Forcing · 论文方法图"
thumbnail_source: "https://arxiv.org/html/2603.10408v2/motion_forcing_overview.png"
draft: false
---

模型先用稀疏几何点表示运动，再恢复动态深度图并渲染纹理。训练时随机遮蔽部分运动点，要求模型恢复完整深度，作者在复杂交通场景等自动驾驶基准上评估了这一设计。
