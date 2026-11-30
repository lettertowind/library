---
term: ROS
aliases: [ROS, Robot Operating System, 机器人操作系统]
kind: tool
domain: 计算机/AI/机器人
tags: [概念/tool, 领域/计算机]
stage: "P151 · （选修）Andrew Ng 和 Chelsea Finn 谈人工智能和机器人技术"
order: 151
created: 2026-11-30
updated: 2026-11-30
---

# ROS

> 别名：ROS、Robot Operating System、机器人操作系统

**机器人软件中间件，统一硬件驱动、模块通信与控制接口的开发框架。**

## 解释

ROS 不是真正的操作系统，而是一套让传感器、相机、控制器和算法模块互相通信的工具与规范集合。它把「算法怎么接到真实机器人上」这件事标准化，是机器人工程的常见底座。

## 有什么用

- 接入真实机器人硬件与传感器
- 搭建控制栈和数据采集流程
- 复用社区驱动与算法包

## 关键要点

- 提供话题、服务等模块间通信机制
- 有大量驱动与算法包可直接复用
- 是仿真策略部署到真实硬件之间的接口层

## 边界与易混淆

偏工程集成与通信，不解决学习算法本身的问题。

## 关联

- [[端到端机器人学习]] — 组合使用
- [[MuJoCo]] — 对比项

## 自测

ROS 与 MuJoCo 的角色差别是什么？::MuJoCo 提供虚拟物理世界做仿真；ROS 负责把真实或仿真硬件与算法模块连接起来并管理通信。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p151 （选修）Andrew Ng 和 Chelsea Finn 谈人工智能和机器人技术](https://www.bilibili.com/video/BV1Pa411X76s?p=151) · 2026-11-30
