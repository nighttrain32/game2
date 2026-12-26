# 02 Grok 开发任务书（v0.3）

> 先读 `../AGENTS.md`：目录、坐标约定、环境、硬性规则、交付格式都在那里，本文不重复。
> **一次只做一张卡。** 做完写 `DELIVERY/T0x.md`、提交，然后停下。
> 卡的顺序已经排好：先把数值做对（T01～T03，只有命令行测试），再做画面（T04～T06），最后做材料和窑。

## 总览

| 卡 | 内容 | 能看到什么 | 对应参考 |
|---|---|---|---|
| T01 | 解决方案骨架、数学库、数据加载 | `dotnet test` 通过 | — |
| T02 | 平面全身发力能力 | 测试通过 | `hand_force_demo.html` PHYSICS 段 |
| T03 | 手指运动学和求解器 | 测试通过 | `hand_actions_lab.html` HAND-KIN 段 |
| T04 | Godot 工程 + 手模型渲染 + 姿势查看器 | 一只可调关节的手 | 04 文档第 2 节 |
| T05 | 身体、手臂 IK、镜头、输入 | 第一人称看自己的手，滚轮看全身 | `fp_hand_demo.html` |
| T06 | 九个基本动作 | 和实验台一样能玩 | `hand_actions_lab.html` 其余部分 |
| T07～T14 | 三维发力、物理手、体素、泥、阴干、窑、解释面板 | — | 以后由 Quick 细化后再做 |

---

## T01 解决方案骨架、数学库、数据加载

**目标**：把工程搭起来，后面所有卡都在这个骨架上加东西。

**产出**
```text
GAME/GAME.sln
GAME/.gitignore                      （忽略 bin/ obj/ .godot/ *.user）
src/Embodied.Core/Embodied.Core.csproj          net8.0，Nullable enable，TreatWarningsAsErrors true
src/Embodied.Core/Math/Vec2d.cs  Vec3d.cs  Quatd.cs  Basis3d.cs  MathUtil.cs
src/Embodied.Core/Data/DataRoot.cs   BodyData.cs  GripData.cs  HandData.cs  PoseData.cs
src/Embodied.Core.Tests/Embodied.Core.Tests.csproj  xUnit，复制 ../../data 和 ../../tests/golden 到输出目录
src/Embodied.Core.Tests/MathTests.cs  DataTests.cs
```

**接口**
```csharp
public readonly struct Vec3d { public readonly double X, Y, Z; /* + - * / Dot Cross Length Normalized */ }
public readonly struct Quatd {
    public readonly double X, Y, Z, W;                 // 顺序和演示 [x,y,z,w] 一致
    public static Quatd AxisAngle(Vec3d axis, double rad);
    public static Quatd operator *(Quatd a, Quatd b);  // 等于演示 qMul(a,b)：先 b 后 a
    public Vec3d Rotate(Vec3d v);                      // 等于演示 qRot
    public static Quatd FromBasis(Vec3d x, Vec3d y, Vec3d z); // 等于演示 qFromBasis
    public static Quatd Slerp(Quatd a, Quatd b, double t);
}
public static class MathUtil {
    public const double Deg2Rad = Math.PI / 180;
    public static double Clamp(double v, double lo, double hi);
    public static Quatd BasisQ(Vec3d forward, Vec3d upHint); // 等于演示 basisQ：Z=forward，Y=正交化 up，X=Y×Z
}
public static class DataRoot { public static BodyData LoadBody(string dir); /* LoadGrips LoadHand LoadPoses */ }
```

- `data/*.json` 里以 `_` 开头的字段是注释，忽略。
- `grips.json` 里 `maxForce: null` 表示没有单独上限，C# 里用 `double.PositiveInfinity`。
- `poses.json` 里 `graspOpen.finger` 和 `graspClosed.finger` 是字符串说明，不是数组：四指抓握区间 = `[splay[k], 0, 10, 5]` → `[splay[k], 90, 100, 70]`，写成代码常量即可，并在交付说明里写明。

**验收**
1. 四元数：随机 1000 组，`FromBasis` 后再 `Rotate` 三个单位轴，误差 < 1e-12；`(a*b).Rotate(v) == a.Rotate(b.Rotate(v))`。
2. `BasisQ(d, u).Rotate((0,0,1))` 等于 `normalize(d)`；结果的 Y 轴和 u 的夹角小于 90°。
3. 四个 JSON 全部字段读进来；手动删掉一个字段时抛出异常并说明哪个字段（写一个测试，用临时文件）。
4. `dotnet test` 0 警告 0 失败。

**不要做**：Godot 工程、任何物理。

---

## T02 平面全身发力能力

**目标**：把 `hand_force_demo.html` 的 `/*PHYSICS-START*/` 段逐行改成 C#，数值完全一致。

**产出**
```text
src/Embodied.Core/Body/Planar/PlanarConfig.cs     stance, grip, leanDeg, hands
src/Embodied.Core/Body/Planar/PlanarPose.cs       H S E W C, Reachable, ThetaRad, HandAngRad, ElbowFlexDeg, WristExtDeg
src/Embodied.Core/Body/Planar/PlanarBody.cs       TwoLink, SolvePose, BuildConstraints, SRange
src/Embodied.Core/Body/Planar/Constraint.cs       struct { ConstraintId Id; double C0, C1; }
src/Embodied.Core/Body/Planar/CapacityResult.cs   SMin, SMax, Bottleneck, LowerBound, Feasible
src/Embodied.Core/Materials/ClayYield.cs          SigmaY(moisturePercent)
src/Embodied.Core.Tests/PlanarCapacityTests.cs    读 golden_tests.json 的 planarCapacity 和 sigmaY
```

**接口**
```csharp
public enum ConstraintId { ShoulderPos, ShoulderNeg, ElbowPos, ElbowNeg, WristPos, WristNeg,
                           HipPos, HipNeg, Lift, Friction, Heel, Toe, Grip }
// 和演示 id 对应：'shoulder+'→ShoulderPos，'shoulder-'→ShoulderNeg …，'lift' 'fric' 'heel' 'toe' 'grip'
public sealed class PlanarBody {
    public PlanarBody(BodyData body, IReadOnlyDictionary<string, GripData> grips);
    public PlanarPose SolvePose(in PlanarConfig cfg, Vec2d contactTarget);
    public int BuildConstraints(in PlanarConfig cfg, in PlanarPose pose, Vec2d dir, Span<Constraint> output); // 返回条数
    public static CapacityResult SRange(ReadOnlySpan<Constraint> cons);
}
```

**移植要点**
- `twoLink` 选的是"肘在下/后"的解：`q1 = ang − phi`。
- 掌根、全掌（`align = false`）：手保持水平，接触点在腕前 `d`、腕下 0.025 m。拳面、拇指（`align = true`）：前臂延长 `d`，力沿前臂。
- 腕背伸衰减只对 `align = false` 生效：`wristExt ≤ 55° 不衰减；否则 max(0.1, 1 − ((ext − 55)/30)²)`。
- 单手时，另一只手臂按"自然下垂"放在肩下方（演示里的 `idle` 数组），参与重心计算，不参与力矩约束。
- `SRange` 的阈值都是 `1e-9`，可行性判断 `smin <= smax + 1e-6`。

**验收**
1. golden `planarCapacity` 全部 27 条：`sMaxPerHand`、`sMinPerHand` 误差 ±0.5 N；`bottleneck`、`lowerBound`、`feasible`、`reachable` 完全一致；`elbowFlexDeg`、`wristExtDeg` ±0.01°。
2. golden `sigmaY` 全部 8 条，相对误差 < 1e-9。
3. 单调性测试：同一组输入，站立改成弓步，向下方向的 `totalMax` 不减小（取 golden 里的 stand/lunge 对比）。
4. 性能：一次 `SolvePose + BuildConstraints + SRange` 少于 5 μs（Stopwatch 测 10 万次取平均），零内存分配（用 `GC.GetAllocatedBytesForCurrentThread` 测前后差为 0）。

**不要做**：三维、姿势自动搜索（那是 T07）。

---

## T03 手指运动学和求解器

**目标**：把 `hand_actions_lab.html` 的 `/*HAND-KIN-START*/` 段逐行改成 C#。

**产出**
```text
src/Embodied.Core/Hands/Digit.cs              enum Digit { Thumb, Index, Middle, Ring, Little }  （演示 t i m r l）
src/Embodied.Core/Hands/DigitAngles.cs        struct，4 个 double（度）
src/Embodied.Core/Hands/DigitFrame.cs         struct：Vec3d P0..P3，Quatd Q0..Q2
src/Embodied.Core/Hands/HandKinematics.cs     DigitFK, SegRadius, PadPoint, PadNormal, NailPoint, NailNormal
src/Embodied.Core/Hands/Capsule.cs            struct { Vec3d A, B; double R; }   （A==B 即球）
src/Embodied.Core/Hands/HandSolvers.cs        SegSegDist, DigitHits, CurlToContact, ThumbIK
src/Embodied.Core/Hands/Plane.cs              struct { Vec3d N; double D; }
src/Embodied.Core/Hands/HandPoses.cs          读 poses.json，按名字取姿势
src/Embodied.Core.Tests/HandKinematicsTests.cs
```

**接口**
```csharp
public sealed class HandKinematics {
    public HandKinematics(HandData data);
    public DigitFrame DigitFK(Digit d, in DigitAngles a);
    public double SegRadius(Digit d, int seg);
    public Vec3d PadPoint(Digit d, in DigitFrame f);  public Vec3d PadNormal(in DigitFrame f);
    public Vec3d NailPoint(Digit d, in DigitFrame f); public Vec3d NailNormal(in DigitFrame f);
}
public static class HandSolvers {
    public static double SegSegDist(Vec3d p1, Vec3d q1, Vec3d p2, Vec3d q2);
    public static bool DigitHits(HandKinematics k, Digit d, in DigitFrame f, Capsule? col, double squish, Plane? plane);
    public static CurlResult CurlToContact(HandKinematics k, Digit d, in DigitAngles open, in DigitAngles closed, Capsule? col, Plane? plane);
    // CurlResult { double C; DigitAngles Angles; bool Touch; }
    public static ThumbIkResult ThumbIK(HandKinematics k, Vec3d target, in DigitAngles init, in DigitAngles rest);
    // ThumbIkResult { DigitAngles Angles; double Error; }
}
```

**移植要点**
- 四指根节 `Ry(自然张开 + 侧摆) * Rx(掌指)`；中节 `* Rx(近节)`；末节 `* Rx(远节)`。拇指根节 `QT0 * Ry(外展) * Rx(腕掌屈)`。顺序写反，手指会朝错误方向弯，golden 测试会立刻失败。
- `QT0` 用 `hand.json` 里的 `thumbRestQuaternion_xyzw`，同时写一个测试用 `thumbRestBasis` 的说明重新构造，两者误差 < 1e-9。
- `DigitHits`：拇指跳过第 0 节（掌骨在手掌里）；和平面的判断用 `squish × 0.5`。
- `CurlToContact`：先 24 步粗搜，碰到后在 `[prev, c]` 二分 6 次，返回不碰的那一端 `lo`。
- `ThumbIK`：坐标下降，初始步长 6°，每轮 4 个关节 × 正负两个方向，有改进就接受，一轮都没改进就步长减半，最多 40 轮、步长低于 0.15° 停止；代价 = 位置误差² + 2e-7 × Σ((a − rest)/60)²；每一步都夹在限位内。

**验收**
1. golden `digitFK` 6 条：关节坐标、指腹点、指甲点误差 ±0.01 mm（1e-5 m）。
2. golden `curlToContact` 15 条：`c` ±1e-6，`touch` 一致，角度 ±0.001°。
3. golden `thumbIK` 3 条：误差 < 1 mm，所有关节在限位内。参考角度只作对照，不要求一致。
4. 性能：`CurlToContact` 单指 < 20 μs；`ThumbIK` < 200 μs；零内存分配。

**不要做**：渲染。

---

## T04 Godot 工程、手模型渲染、姿势查看器

**目标**：在 Godot 里把手按 04 文档第 2 节搭出来，并能检查姿势对不对。

**产出**
```text
src/Game.Godot/project.godot  Game.Godot.csproj（引用 ../Embodied.Core）
src/Game.Godot/Bridge/Conv.cs             Vec3d↔Vector3、Quatd↔Quaternion（只在这里转 float）
src/Game.Godot/Render/HandMaterials.cs    04 文档第 2 节的全部材质，集中在一个类里
src/Game.Godot/Render/HandMeshes.cs       掌形挤出、胶囊、椭球等几何生成
src/Game.Godot/Render/HandRig.cs          一只手的节点树 + Apply(DigitAngles[5])
src/Game.Godot/Scenes/HandViewer.tscn     查看器场景
src/Game.Godot/Scenes/HandViewer.cs
```

**节点树（每只手）**
```text
HandRoot (Node3D)              位置 = 腕；朝向 = 手
└── Mirror (Node3D)            右手 Scale(1,1,1)，左手 Scale(-1,1,1)
    ├── Palm、BackPlate、触垫 ×4、Cuff、CuffBand（MeshInstance3D）
    └── 每根手指：Seg0 (Node3D, Position = base) → Seg1 (Position = (0,0,L0)) → Seg2 (Position = (0,0,L1))
        每节下：外壳胶囊、关节球、指腹垫；末节加指甲；四指根部加指根护盖
```

- 掌形轮廓：照演示 `palmShape()` 的点和二次曲线，曲线每段 10 个采样点，自己生成挤出网格（`SurfaceTool`），挤出 24 mm、倒角 4 mm（倒角可以先用"缩小 4 mm 的轮廓 + 侧面斜坡"近似）。
- 胶囊沿 +Z：Godot 的 `CapsuleMesh` 沿 Y，要旋转 90° 并把底端移到原点，和演示 `capGeo` 一致。
- 每节外壳 X 方向乘 `width / thickness`（拇指掌骨乘 1.1）。

**查看器**
- 一只右手、一只左手并排放在桌面上方。
- 右侧 UI：下拉框选姿势（poses.json 里的所有名字），或者 20 个滑块手动调关节角。
- 按钮"抓球"：在掌心下方放一个半径可调（2～6 cm）的球，五指调用 `CurlToContact`。
- 按钮"捏"：食指用 `pinchI`，拇指调 `ThumbIK` 到食指指腹，显示误差（mm）。
- 镜头可以绕手旋转、缩放。

**验收（截图交付）**
1. 右手 `flat` 姿势俯视：拇指在左侧（身体内侧），手背朝上可以看到盖板和指甲。
2. 左手是右手的镜像，拇指在右侧。
3. `open`、`fold`、`tuck` 三个姿势各一张截图。
4. 抓球半径 4.2 cm：五指都碰到球（和 golden 一致），截图里手指不穿进球。
5. 捏：误差 < 1 mm，截图里两指腹相对。
6. RX550 上 60 帧以上。

**不要做**：身体、手臂、镜头切换、动作。

---

## T05 身体、手臂 IK、镜头、输入

**目标**：照 `fp_hand_demo.html` 的行为，在 Godot 里做出第一人称看手、滚轮看全身。

**产出**
```text
src/Game.Godot/Render/BodyRig.cs        躯干、头、腿、上臂、前臂（04 文档第 2 节外观）
src/Game.Godot/Render/ArmIk.cs          照演示 ik3：二骨 IK + 极向量；够不到时手停在最远处
src/Game.Godot/Render/CameraRig.cs      03 文档第 1、2、6 节
src/Game.Godot/Input/InputMapper.cs     03 文档第 5 节 → struct Intent
src/Game.Godot/Scenes/Workbench.tscn    0.85 m 桌子 + 机器人 + 一块泥（可以先用盒子代替）
src/Game.Godot/Scenes/Workbench.cs
```

- 身体前倾：每帧在 0～65°（每 5°）里用 T02 的 `PlanarBody` 搜索，规则照演示 `solveLean`（不用力：够得着、不需要撑、最接近 15°；用力：上限最大，减去 3 × 角度变化）。
- 镜头：位置平滑跟随头（时间常数 80 ms），朝向只由鼠标决定；d < 0.15 m 时头部 `CastShadow = ShadowsOnly`。
- 瞄准：屏幕中心射线；手悬空 3 cm，按住左键落下；落点框悬空灰、接触变橙红。

**验收**：03 文档第 7 节全部 6 条。

**不要做**：九个动作（T06）、物理手（T08）。

---

## T06 九个基本动作

**目标**：在 Godot 里做出和 `hand_actions_lab.html` 一样的九个动作。

**产出**
```text
src/Game.Godot/Actions/IHandAction.cs      Enter() Exit() Reset() Update(double dt, in Intent) Why() Stats()
src/Game.Godot/Actions/HandTargets.cs      placeHand、settle、wrap、guardTable、restFlat（照演示同名函数）
src/Game.Godot/Actions/PickAction.cs  PinchAction.cs  FlickAction.cs  KneadAction.cs  RubAction.cs
                       SmashAction.cs  PushAction.cs  PullAction.cs  HugAction.cs
src/Game.Godot/Actions/HandSmoother.cs     04 文档第 3.4 节的平滑参数
src/Game.Godot/UI/ActionPanel.cs           左侧动作列表、右侧数值、底部"为什么"文字
src/Game.Godot/Scenes/HandLab.tscn         九个工位一字排开（工位 x 坐标照演示 STATION）
```

**移植要点**
- 每个动作的状态机、时长、公式照演示同名对象逐行改写，**数值不准改**。
- 每帧顺序：动作 Update → guardTable（两只手）→ 身体前倾 → 平滑 → 手臂 IK → 写入骨骼 → 镜头。顺序错了会抖。
- 揉泥的泥面先用 56×56、5 mm 的高度场网格（照演示 `KN`），不用体素。
- 搓的泥条用胶囊参数（半径、长度、压扁系数），不用体素。
- 砸的碎块用简单的弹跳模拟（照演示 `FR`），不用 Jolt。
- "为什么"文字照演示 `why()` 的内容，HTML 标签换成 Godot RichTextLabel 的 BBCode。

**验收**：04 文档第 6 节表格逐行复现（误差 ±3%），每个动作一张截图 + 一段 10 秒录屏。

---

## T07～T14（暂不做，Quick 会在 T06 完成后细化）

| 卡 | 内容 | 依据 |
|---|---|---|
| T07 | 三维骨架、三维发力能力、平衡、姿势自动配合 | 01 文档第 5.1～5.4 节 |
| T08 | 物理手（Jolt 刚体 + 受限弹簧阻尼）、接触读取 | 01 文档第 4.1 节 |
| T09 | 2.5 mm 工件体素、贪心网格、16³ 子块增量重建 | 00 文档第 3、7 节 |
| T10 | 三维塑性泥 | 01 文档第 9 节 |
| T11 | 搓泥条、盘筑、接缝强度 | — |
| T12 | 阴干：含水率扩散、收缩、开裂 | 第一章 |
| T13 | 窑：燃料、烟囱抽力、温度场、火色、烧结、热震 | 第一章、human-Re 手记 |
| T14 | 为什么面板、实验笔记、属性识别 | 00 文档第 1 节原则 3 |

## 审查流程

1. Grok 交付后，用户在 Quick 对话里说"T0x 做完了"。
2. Quick 直接读 `GAME/src` 和 `DELIVERY/T0x.md`，对照规格检查数值、单位、性能、外观，写修改单到 `DELIVERY/T0x-review.md`。
3. 用户把修改单交给 Grok。测试全过 + 用户试玩确认，这张卡才关闭。
