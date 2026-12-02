# 贡献指南

感谢你对 RimMind 项目的兴趣！本指南将帮助你顺利参与贡献。

## 如何贡献

### 报告问题

在提交 Issue 之前，请先搜索现有 Issue 列表，确认问题未被报告过。

提交 Bug 报告时，请包含以下信息：
- RimWorld 版本和 RimMind 版本
- 问题描述和复现步骤
- 预期行为与实际行为
- 相关日志文件（`Player.log`）
- 截图（如适用）

### 请求功能

功能请求请使用 Issue 模板，并说明：
- 功能的用途和目标
- 建议的实现方案（如有）
- 是否愿意自行实现

### 提交代码

1. **Fork 仓库** 并创建功能分支
2. **遵循开发规范**（见下方）
3. **编写测试**（如适用）
4. **提交 Pull Request** 并使用提供的 PR 模板

## 开发规范

### 代码风格

- 语言：C# + XML
- 遵循项目现有代码风格
- Harmony PostFix 优先于 Prefix/Transpiler
- 所有字符串 UI 文本通过 Keyed/XML 本地化，禁止硬编码中文
- 日志前缀格式：`[RimMind-XXX]`
- Harmony ID 格式：`mcocdaa.RimMindXXX`

### 技术约束

- **线程安全**：所有 AI 调用必须异步，结果通过 `ConcurrentQueue` 传回主线程。严禁在后台线程调用任何 RimWorld/Unity API。
- **任务打断**：使用 `TryTakeOrderedJob` 打断小人任务，禁止仅用 `StartJob`
- **性能**：禁止在 Tick 方法中直接遍历地图所有小人，使用 `IsHashIntervalTick(N)` 节流高频检查
- **存档兼容**：AI 生成的数据通过 `ExposeData` / `PostExposeData` 序列化，正确区分 `GameComponent` 与 `WorldComponent`

### 提交信息格式

遵循 Conventional Commits：

```
<type>: <description>

<optional body>
```

类型：
- `feat` — 新功能
- `fix` — 修复
- `refactor` — 重构
- `docs` — 文档
- `test` — 测试
- `chore` — 构建/工具
- `perf` — 性能优化
- `ci` — CI/CD

## 开发环境

### 前置要求

- Visual Studio 2022+、JetBrains Rider 或 VS Code + C# Dev Kit
- .NET Framework 4.8 开发者包（RimWorld 1.6 目标 `net48`）与 .NET 10 SDK（RimWorld 1.7 目标 `net10.0` 及测试工程）
- RimWorld 1.6 / 1.7（仅实机测试需要；编译与单元测试通过 NuGet `Krafs.Rimworld.Ref` / `Lib.Harmony.Ref` 自动解析）

### 克隆与构建单个模组仓库

各模组作为独立仓库维护在 [RimWorld-RimMind-Mod](https://github.com/RimWorld-RimMind-Mod) 组织下，可直接克隆对应仓库进行开发。

#### 1. 构建与测试 RimMind-Core

```bash
git clone https://github.com/RimWorld-RimMind-Mod/RimWorld-RimMind-Mod-Core.git RimMind-Core
cd RimMind-Core

# 构建 1.6 与 1.7 双版本程序集（输出至 1.6/Assemblies 与 1.7/Assemblies）
dotnet build Source/RimMindCore.csproj -c Release -p:GameVersion=1.6
dotnet build Source/RimMindCore.csproj -c Release -p:GameVersion=1.7

# 运行单元测试、架构测试与集成测试
dotnet test Tests/RimMindCore.Tests.csproj -c Release
dotnet test ArchTests/RimMindCore.ArchTests.csproj -c Release
dotnet test IntegrationTests/RimMindCore.Integration.Tests.csproj -c Release
```

#### 2. 构建与测试子模组（以 RimMind-Advisor 为例）

子模组在编译期通过同级目录 `../RimMind-Core/$(GameVersion)/Assemblies/` 引用 Core 的三个公共程序集。请先将 `RimWorld-RimMind-Mod-Core` 克隆到同级目录 `RimMind-Core` 并完成构建：

```bash
# 与 RimMind-Core 置于同一父目录下
git clone https://github.com/RimWorld-RimMind-Mod/RimWorld-RimMind-Mod-Advisor.git
cd RimWorld-RimMind-Mod-Advisor

# 构建 1.6 与 1.7 双版本
dotnet build Source/RimMindAdvisor.csproj -c Release -p:GameVersion=1.6
dotnet build Source/RimMindAdvisor.csproj -c Release -p:GameVersion=1.7

# 运行该模组的单元测试（若仓库包含 Tests/）
dotnet test Tests/RimMindAdvisor.Tests.csproj -c Release
```

#### 3. 本地实机测试

编译产物会自动输出至仓库内的 `1.6/Assemblies/` 与 `1.7/Assemblies/`。进行本地实机测试时，可将模组目录（包含 `About/`、`LoadFolders.xml`、`1.6/`、`1.7/`、`Defs/`、`Languages/`、`Textures/` 等运行时文件）复制或软链接到 RimWorld 的 `Mods/` 目录，并在游戏中按顺序启用 `Harmony`、`RimMind - Core` 及待测子模组。

## 模组开发指南

### 架构与反硬编码原则（Water Dispenser Principle）

- 通用基类、底座与工具链只刻画稳定不变的本质抽象与统一输入/输出契约，禁止在通用代码中硬编码具体子模组、模型/服务商、Tool ID 或 Scenario 的 `switch`/`if-else` 分支。
- 子模组在编译期仅引用 Core 三个公共程序集（`0_RimMindDomain.dll`、`1_RimMindApplication.dll`、`2_RimMindCore.dll`，`<Private>false</Private>`），通过 `RimMindAPI` 公共门面可插拔接入。

### 添加新子模组

1. 创建类库项目，按 `GameVersion` 条件双目标编译 `net48`（1.6）与 `net10.0`（1.7）
2. 通过 `<Reference>`（`<Private>false</Private>`）引用 Core 的三个公共 DLL，添加 `LoadFolders.xml`（`1.6` & `1.7`）
3. 继承 `RimMindSubmodBase<TSettings>` 并在 `RimMindAPI` 注册扩展/上下文提供器
4. 遵循现有模组的目录结构、Keyed XML 双语对等与命名约定

### 核心 API 使用（v2.0）

```csharp
// 注册 Context Provider（通过 Core 公共边界）
RimMindAPI.Context.ContextKeys.Register(new ContextProviderDef(
    key: "my_mod_context",
    layer: ContextLayer.L3_State,
    priority: 0.5f,
    provider: async (ctx, ct) => await RimMindAPI.MainThreadSnapshot.GetAsync(() => BuildContext(ctx.PawnId), null, ct: ct),
    ownerMod: "MyMod",
    stalenessTicks: 1500));

// 发起异步 AI 请求（通过 RimMindAPI.Request）
var request = RimMindAPI.Request.Create(scenarioId, "MyMod")
    .ForPawn(pawn)
    .OnCompleted(result => { /* 在主线程安全消费回调 */ })
    .Build();
RimMindAPI.Request.Enqueue(request);
```

## 社区

- 有疑问？在 [Discussions](https://github.com/RimWorld-RimMind-Mod/RimWorld-RimMind-Mod-Core/discussions) 发起讨论

## 许可

通过提交代码，你同意你的贡献将采用与项目相同的许可证（MIT）。
