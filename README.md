# teaching-from-scratch

面向 AI 编程助手的零基础多方向教学技能。当用户表示"零经验"、"完全不会"、"新手入门"、"从零开始"等需求时激活，以结构化分阶段的方式教授技术主题。

## 覆盖方向

| 方向 | 典型主题 |
|:---|:---|
| 中间件 | Kafka、RabbitMQ、Nginx、Redis、MySQL |
| 编程语言 | Python、Go、Rust、JavaScript、Java |
| 大学课程 | 操作系统、计算机网络、数据结构 |
| 开发工具 | Git、Docker、Vim、tmux |
| 云服务 | 对象存储、云服务器、CDN、云数据库 |
| 兜底通用 | 不属于以上方向的任意技术主题 |

## 目录结构

```
teaching-from-scratch/
├── SKILL.md                           # 入口：元数据 + 方向路由 + 全局协议
├── README.md                          # 本文件
└── references/
    ├── middleware-guide.md             # 中间件：8阶段教学指南
    ├── middleware-deployment.md        # 中间件：部署详细指导
    ├── middleware-commands.md          # 中间件：命令与Demo
    ├── programming-language-guide.md   # 编程语言：8阶段教学指南
    ├── university-course-guide.md      # 大学课程：6阶段教学指南
    ├── dev-tool-guide.md               # 开发工具：6阶段教学指南
    ├── cloud-service-guide.md          # 云服务：6阶段教学指南
    └── default.md                      # 兜底：5阶段通用教学循环
```

## 核心教学原则

- **零知识起点**：默认学生对主题一无所知，从背景讲起
- **同领域类比**：用技术概念对照解释，严禁生活化类比
- **先场景后技术**：先解释"为什么需要"，再深入技术细节
- **目标导向**：让学生理解核心定位 + 完成基础环境搭建和基本使用

## 全局学生类型处理

- **自大型**（"这个我会"）：每阶段追问验证，不信任口头声称，只信任具体输出
- **急躁型**（"别讲理论"）：跳转核心实践 + 最小前置检查 + 效果后补原理
- **沉默型**（"嗯/继续"）：封闭式确认 + 定期检查点摘要

## 兼容性

适用于 Claude Code 及任何支持 agentskills.io 规范的 AI 编程助手。无需外部依赖。
