# GAME：具身制造模拟

用一具有力量极限的身体去揉泥、搭窑、打铁，结果由物理和化学公式算出，并且能解释为什么。没有配方表，可以自由组合，也允许自动化。

**Grok 接手请先读 [AGENTS.md](AGENTS.md)。**

## 目录

```text
GAME/
├── AGENTS.md                Grok 入口：分工、阅读顺序、坐标约定、环境、硬性规则、交付格式
├── docs/
│   ├── 00-总体架构.md        设计原则、技术栈、尺度分层、模块、RX550 预算
│   ├── 01-具身操作系统-手与发力.md   身体、手型、接触、发力公式、动作原语
│   ├── 02-Grok开发任务书.md  T01～T06 详细任务卡（接口、移植要点、验收），T07～T14 概要
│   ├── 03-镜头-第一人称与全身.md     MC 式第一人称 ↔ 全身
│   └── 04-手部模型与基本动作.md      手的尺寸、外观、求解器、姿势库、九个动作
├── demo/                    参考实现（浏览器打开；数值的最终标准）
│   ├── hand_force_demo.html      侧视：姿势决定压力
│   ├── fp_hand_demo.html         第一人称看手、滚轮看全身
│   └── hand_actions_lab.html     手部动作实验台：九个动作
├── data/                    参数（从参考代码自动导出）
│   ├── body.json  grips.json  hand.json  poses.json
├── tests/golden/
│   └── golden_tests.json    标准答案：发力 27 条、手指 FK 6 条、卷曲 15 条、拇指 IK 3 条、泥屈服 8 条
├── src/                     Grok 写代码的地方（目前为空）
└── DELIVERY/                Grok 每张卡的交付说明（Grok 新建）
```

上游资料（只读）：`../chapters/`（50 章工艺）、`../human-Re/`（手上动作手记）、`../GEMINI/RULE.txt`（世界设定）。
