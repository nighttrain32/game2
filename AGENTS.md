# AGENTS.md：给 Grok 的入口（先读这一份）

你接手的是一个 **Godot 4.4 .NET + C#** 的具身制造模拟游戏。项目根目录：

```text
F:\covert\GPT55PRO\GAME
```

**只在这个目录里工作。** 上一级 `F:\covert\GPT55PRO` 下的其他文件夹（chapters、roadmap、BADUKSOL 等）是上游资料，**只读，不准修改**。

## 1. 分工

| 角色 | 负责 |
|---|---|
| 用户（Mike） | 把任务卡交给你；在本机跑测试和游戏；把结果和截图转给 Quick |
| 你（Grok） | 按任务卡写代码和测试，自己修到全部通过，写交付说明 |
| Quick | 写规格、定外观、审查你的代码、写下一张卡和修改单 |

**规格、数值、外观由 Quick 决定。** 你觉得哪里不对，写进交付说明的"疑问"，不要自己改。

## 2. 阅读顺序

| 顺序 | 文件 | 必读程度 |
|---|---|---|
| 1 | 本文件 | 必读 |
| 2 | `docs/02-Grok开发任务书.md` | 必读：通用规则和任务卡 |
| 3 | `docs/00-总体架构.md` | 必读：模块划分、依赖方向、性能预算 |
| 4 | `docs/04-手部模型与基本动作.md` | 做手部相关卡时必读 |
| 5 | `docs/01-具身操作系统-手与发力.md` | 做身体、发力相关卡时必读 |
| 6 | `docs/03-镜头-第一人称与全身.md` | 做镜头、输入相关卡时必读 |
| 7 | `demo/*.html` | **参考实现，数值的最终标准** |
| 8 | `data/*.json`、`tests/golden/golden_tests.json` | 参数和标准答案，直接读取使用 |

**文档和代码冲突时：以 `demo/*.html` 里的代码为准。** 文档之间冲突时：编号大的覆盖编号小的（04 > 03 > 01 > 00）。

## 3. 参考实现在哪一段

| 文件 | 代码段标记 | 内容 | 移植到 |
|---|---|---|---|
| `demo/hand_force_demo.html` | `/*PHYSICS-START*/ … /*PHYSICS-END*/` | 平面全身发力能力（**发力数值的标准**） | `Embodied.Core/Body/Planar/` |
| `demo/hand_actions_lab.html` | `/*HAND-KIN-START*/ … /*HAND-KIN-END*/` | 手指正运动学、卷曲到接触、拇指 IK、胶囊距离 | `Embodied.Core/Hands/` |
| `demo/hand_actions_lab.html` | 其余部分（`// === 1 拿起` 到 `// === 9 抱`） | 九个动作的状态机 | `Game.Godot/Actions/` |
| `demo/fp_hand_demo.html` | 全部 | 第一人称镜头、准星瞄准、自动前倾 | `Game.Godot/Render/CameraRig.cs` |

注意：`hand_actions_lab.html` 里的 `/*BODY-START*/` 段是简化版（只有全掌和掌根两种手型、固定双手），**以 `hand_force_demo.html` 为准**。

## 4. 目录结构（你要建的部分标了"新建"）

```text
GAME/
├── AGENTS.md                本文件
├── README.md
├── docs/                    规格（只读）
├── demo/                    参考实现（只读）
├── data/                    参数 JSON（只读；要加字段写进"疑问"）
│   ├── body.json  grips.json  hand.json  poses.json
├── tests/golden/            标准答案（只读）
│   └── golden_tests.json
├── src/                     新建
│   ├── Embodied.Core/            类库，netstandard 不要，用 net8.0；禁止引用 Godot
│   ├── Embodied.Core.Tests/      xUnit
│   └── Game.Godot/               Godot 工程（project.godot 在这里）
├── GAME.sln                 新建
└── DELIVERY/                新建：每张卡的交付说明 T01.md、T02.md …
```

## 5. 坐标和单位（最容易出错，务必看完）

- **单位**：米、千克、秒、牛、牛·米；角度在数据和接口里用**度**，计算内部转弧度。
- **世界坐标**：右手系，**+Y 向上**。three.js 和 Godot 都是右手系 Y 向上，**坐标值可以直接照搬，不用转换**。
- **身体朝向 +Z**（演示里身体面朝 +Z，桌子在 +Z 方向）。Core 层一律这样约定。Godot 里不要用"前方 = −Z"的习惯来摆身体。
- **陷阱：LookAt 方向相反。** three.js 的 `mesh.lookAt(target)` 让物体 **+Z** 指向目标；Godot 的 `Node3D.LookAt(target)` 让 **−Z** 指向目标。所以**不要用 LookAt**，一律用演示里 `basisQ(d, u)` 的做法自己构造 Basis：`Z = d`、`Y = 正交化(u)`、`X = Y × Z`，然后 `new Basis(X, Y, Z)`。
- **四元数**：演示里是 `[x, y, z, w]`，和 Godot `Quaternion(x, y, z, w)` 的参数顺序一致。乘法 `qMul(a, b)` = 先 b 后 a（和 Godot `a * b` 一致）。
- **手的局部坐标**：原点腕关节中心，+Z 指尖，+Y 手背，+X 拇指侧（右手）。左手 = 父节点 `Scale = (-1, 1, 1)`。
- Core 层用 `double`；Godot 层用 `float`，只在 `Bridge/` 里转换。

## 6. 环境（Windows，DESKTOP-64KRRUF）

- **git 不在 PATH 里**，必须写完整路径：`"C:\Program Files\Git\cmd\git.exe"`。每张卡结束时提交一次，提交信息写 `T0x: 标题`。
- .NET 8 SDK；Godot 4.4 以上 **.NET 版**。
- Godot 项目设置：渲染器 **Mobile**；物理引擎 **Jolt Physics**；物理帧率 **120**。
- 显卡 **RX550 2G**：不准开 SDFGI、VoxelGI、SSAO、SSR、体积雾、MSAA。
- 命令行测试：在 `GAME` 目录下跑 `dotnet test src/Embodied.Core.Tests`。

## 7. 硬性规则

1. `Embodied.Core` 不准 `using Godot`。
2. 先写测试再写实现；**golden_tests.json 里和本卡相关的条目必须全部写成测试并通过**。
3. 每帧代码不准分配内存：用 struct、Span、预分配数组；不准用 LINQ。
4. 固定步长，随机数一律带种子。
5. 参数从 `data/*.json` 读，缺字段直接抛异常，不准静默用默认值。
6. 外观照 `docs/04` 第 2 节，不准自己发挥颜色、尺寸、特效。
7. 不准做任务卡以外的功能；不准"顺手重构"别的卡的代码。
8. 拿不准就写"疑问"，不要猜。

## 8. 每张卡的交付说明（写到 `DELIVERY/T0x.md`）

```markdown
# T0x 交付说明
## 新增 / 修改的文件
## 怎么运行（命令、Godot 里打开哪个场景）
## 测试结果（dotnet test 的汇总行，原样粘贴）
## golden 测试覆盖（哪些条目、全部通过 / 哪些没过及原因）
## 已知问题
## 疑问（需要 Quick 决定的）
```

## 9. 给用户：第一次交给 Grok 时贴这段

```text
你接手 F:\covert\GPT55PRO\GAME 这个项目。
先完整读 AGENTS.md 和 docs/02-Grok开发任务书.md，再读任务卡里指定的文档和参考代码。
现在只做任务卡 T01。做完写 DELIVERY/T01.md，用完整路径的 git 提交，然后停下来等我。
不要开始下一张卡。
```

之后每次只需要说："读 AGENTS.md，做 T0x。"
