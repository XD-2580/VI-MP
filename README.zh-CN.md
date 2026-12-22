# VI:MP

[English](README.md) · [下载](https://github.com/VI-MP/VI-MP/releases) · [官网](https://vimp.app) · [文档](docs/README.md)

![VI:MP 多人联机](design/screenshots/banner.png)

VI:MP 是一个受 FiveM 和 alt:V 启发的 GTA VI 社区多人联机项目。它支持在 Windows 上通过 larp 等运行层运行的 GTA VI Xbox Series 1.0.2.1，让玩家加入专用服务器一起游玩。

服务器支持 FiveM 风格的资源组织方式，包括 `fxmanifest.lua`、`server.cfg`、事件、导出函数和 State Bags。现有资源的移植取决于所用 API 的支持情况。[FiveM 兼容性说明](docs/FIVEM-COMPAT.md)

项目仍处于早期实验阶段，游玩前请备份存档。VI:MP 与 Rockstar Games 或 Take-Two Interactive 无官方关联。项目不包含游戏文件，使用时需自行准备游戏。

## 目前支持的功能

- 同步玩家走路、驾驶、瞄准、射击和附近的 NPC。
- 提供玩家名牌、玩家列表、文字聊天和语音聊天。相关功能由服务器加载对应资源后启用。
- 支持乘坐其他玩家驾驶的车辆、通过资源生成车辆、配置 PvP 规则和丢下武器。
- 支持 Lua、JavaScript 和 C# 资源，以及 ACE 权限、踢出与封禁。
- 启动器可浏览公开和本地服务器、保存服务器、开服，并通过稳定版或测试版渠道更新。

## 开始游玩

1. 准备 64 位 Windows 10 或 11、GTA VI 1.0.2.1 和能正常启动游戏的运行层。项目已测试 larp。[运行层说明](docs/RUNTIMES.md)
2. 从 [GitHub Releases](https://github.com/VI-MP/VI-MP/releases) 下载并运行 Windows x64 安装程序，或下载 ZIP 后解压。
3. 打开 VI:MP，在快速设置中选择运行层和游戏文件夹，填写玩家昵称。
4. 选择服务器，或用“直接连接”输入服务器的 `IP:端口`。点击“连接”后，启动器会安装客户端并启动游戏。

| 按键 | 功能 |
| --- | --- |
| Enter | 文字聊天 |
| N（按住） | 语音发言 |
| G | 作为乘客上车 |
| F2 | 游戏内设置 |
| F3 | 玩家列表 |
| F8 | 控制台 |

[完整游玩指南](docs/PLAYING.md) · [更新说明](docs/UPDATES.md)

## 开设服务器

在启动器中选择“开服”即可生成 `server.cfg` 并运行服务器。也可以在电脑、VPS 或托管面板中运行 `vimp-server --bind 0.0.0.0:7788 --cfg server.cfg`。默认端口为 **7788**，需要开放 **UDP 和 TCP**。

[开服指南](docs/HOSTING.md) · [配置示例](packaging/server.cfg.example) · [默认服务器资源](https://github.com/VI-MP/server-data)

## 源码结构

| 目录 | 用途 |
| --- | --- |
| [client/](client/) | C++ 游戏内客户端，构建为 ViceHook 插件 `vimp.asi`。 |
| [server/](server/) | Rust 专用服务器和资源脚本运行环境。 |
| [proto/](proto/) | 客户端与服务端共用的网络协议。 |
| [cli/](cli/) | Rust 启动器 `vimp.exe`、命令行入口和更新程序。 |
| [launcher/](launcher/) | 启动器的网页界面，包含 HTML、JavaScript 和语言文件。 |
| [bot/](bot/) | 用于联机测试的模拟玩家程序。 |
| [dotnet/](dotnet/) | 面向资源开发者的 C# API。 |
| [tools/](tools/) | 构建、安装和测试脚本。 |

[构建与测试指南](docs/BUILDING.md) · [资源开发文档](docs/RESOURCES.md) · [完整文档索引](docs/README.md)

## 参与贡献

向上游贡献时，请从 `develop` 建立分支，并将拉取请求提交到 `develop`。上游要求使用英文和 Conventional Commits，普通改动请保留原版本号。启动器翻译可以按项目的语言文件格式提交。

[贡献指南](CONTRIBUTING.md) · [启动器翻译指南](docs/TRANSLATING.md) · [报告问题](https://github.com/VI-MP/VI-MP/issues)

## 社区与许可

[Discord](https://discord.gg/PAAVfqVw6M) · [Fluxer](https://fluxer.gg/d1mOVKb1) · [资源中心](https://resources.vimp.app)

VI:MP 采用 GNU GPL v3 或更高版本许可，较早以 MIT 许可发布的版本仍适用原许可。版权归 VI:MP 贡献者所有。

[完整许可证](LICENSE) · [第三方声明](THIRD_PARTY.md) · [上游项目与贡献者名单](README.md#credits)
