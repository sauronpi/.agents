# .NET / xUnit v3 / MTP 提速专项参考

仅在处理 `.NET`（尤其是 `.NET 10/11` + `xUnit v3`）测试套件提速时读取本文件。

## 1. 启用仓库级 MTP 前的适用条件与兼容性检查

**切勿跳过本节直接改根目录 `global.json` 或删除 VSTest 包。**

1. 核对目标环境实际使用的 SDK 版本（仓库级 `global.json` `test.runner` 需要 **.NET 10+ SDK**）与解析到的 Microsoft Testing Platform 版本（需 **MTP >= 1.7**）。
2. 核对同一 `global.json` 作用域内**所有**需要经 `dotnet test` 运行的测试项目：开启 MTP 模式后，`dotnet test` 会拒绝仅支持 VSTest 的测试项目。若仓库内仍有 VSTest-only 项目，不要切换仓库级默认运行器。
3. **直跑编译产物不以切换仓库级 `global.json` 为前提**：如果目标只是给单个 xUnit v3 项目提速，直接启用该项目的 MTP 运行器并直跑其可执行产物即可，不必改动仓库级默认运行器。

## 2. 配置单项目 MTP 与仓库级 `global.json`

1. **测试项目配置（`.csproj`）**：
   - 保持 `<OutputType>Exe</OutputType>`；
   - 增加 `<UseMicrosoftTestingPlatformRunner>true</UseMicrosoftTestingPlatformRunner>`；
   - **仅在确认不再需要 VSTest 入口时**，再移除 `Microsoft.NET.Test.Sdk` 与 `xunit.runner.visualstudio`（若使用 `Directory.Packages.props` 且仓库内无其他项目引用，同步清理）。
2. **根目录 `global.json`**（仅在满足第 1 节全部兼容性前提、需要让 `dotnet test` 默认走 MTP 时配置）：
   - 若仓库**已有** `global.json`，将 `"test": { "runner": "Microsoft.Testing.Platform" }` **合并**进现有文件，保留原有 `sdk` 等字段；
   - 若仓库**新建** `global.json`，仅写入以下内容，不要顺手加入 `sdk.version` 锁死本机 SDK：

   ```json
   {
     "test": {
       "runner": "Microsoft.Testing.Platform"
     }
   }
   ```

## 3. 直跑编译产物 vs `dotnet test`

- **实测对比方法**：在**相同构建产物、相同过滤参数和相同工作目录**下，分别运行 `dotnet test --project <csproj> --no-build` 与直接执行测试产物，对比两者的端到端墙钟差值以估算 CLI/MSBuild 外壳带来的额外开销（在低频或高负载主机上该差值往往可达数秒）。
- **跨平台直跑入口**：
  - Windows 生成 apphost 时：`./MyApp.Tests/bin/Debug/net11.0/MyApp.Tests.exe`
  - Linux / macOS 生成 apphost 时：`./MyApp.Tests/bin/Debug/net11.0/MyApp.Tests`（通常无 `.exe` 后缀）
  - 未生成 apphost 时：`dotnet ./MyApp.Tests/bin/Debug/net11.0/MyApp.Tests.dll`
- **推荐分层用法**：
  - **日常迭代与性能验收**：先增量 `dotnet build <测试项目>`，再直跑上述编译产物，减少 CLI 调度开销；
  - **兼容验证与 CI**：交付前按项目要求运行 `dotnet test --project <csproj> --no-build`（及洁净重建如 `-warnaserror -t:Rebuild`）确认标准入口与零警告构建。
- **xUnit v3 在 MTP 下的常用参数**（注意：`--filter-class` / `--filter-method` 为 xUnit v3 提供的过滤参数，并非所有 MTP 框架通用）：
  - 按类过滤：`--filter-class Full.Namespace.ClassName`
  - 按方法过滤：`--filter-method "*MethodName"`
  - 诊断日志：`--diagnostic`（可查看测试请求级耗时 `TestRequestExecutionTimeInfo`，注意将其与单个测试方法体耗时及整条命令墙钟区分开）

## 4. 多项目拆分与并行（含 Avalonia Headless）

- **典型三项目边界**：
  - `*.Core/Domain.Tests`：脱离 UI 框架，零 XAML 编译，默认多核并行；
  - `*.Tests`：主库 Services / ViewModels / Logging，移除 `Avalonia.Headless.XUnit` 与 `[assembly: CollectionBehavior(DisableTestParallelization = true)]`，恢复默认并行；
  - `*.UiTests`：仅承载 `[AvaloniaFact]` / Headless 视图测试，保留 `TestAppBuilder`、`GenerateTestAppXaml` 与程序集级串行属性。
- **共享资源隔离**：在并行项目中，对读写共享状态或外部资源（静态字段、全局日志、环境变量、临时文件、端口、标准输出等）的测试类标注 `[Collection("NonParallel")]` 并定义 `[CollectionDefinition("NonParallel", DisableParallelization = true)]`。
- **可见性与共享数据**：拆出新测试项目后，同步补充生产项目中的 `InternalsVisibleTo`；多项目共用无测试特性的测试数据文件时，可通过 `<Compile Include="..." Link="..." />` 链接共享而非复制。

## 5. 增量构建真编译核查

验证“改生产代码后的增量反馈”时，直接对无改动工作区跑 `dotnet build --no-restore` 会跳过编译，得出虚假的极速数据。正确做法：

1. 记录测前工作区基线与目标生产源文件的原修改时间，更新该源文件时间戳使其编译输入失效；
2. 立即执行 `dotnet build <测试项目> --no-restore -v:normal`（不加人工等待），在日志中确认**目标生产项目及对应目标框架下**的 `Csc` 编译器任务实际执行（仅看到 `CoreCompile:` 标题不足以证明编译未跳过）；
3. 紧接执行编译产物定向过滤命令，分别记录运行器摘要 `duration` 与两命令总墙钟；
4. 测后立即还原源文件原时间戳，核对工作区与**测前基线**一致（无本次测量引入的残留改动）。
