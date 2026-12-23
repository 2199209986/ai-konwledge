# TECH-COGODOT-001 V1.0 — Godot 协同工具研究
日期：2026-12-23。状态：阶段性研究，非正式采用；未安装、未实测。
## 证据
- https://www.launchindex.net/launches/cogodot.dev ：第三方上线记录，CoGodot 定位为实时协同编辑插件。https://cogodot.dev 本次无法读取。官方仓库、许可证、MCP、版本、安装及资源消耗未知。
- https://github.com/hi-godot/godot-ai ：MIT，文档要求 Godot 4.7+、uv，支持 Antigravity，场景节点脚本、运行测试。商店 https://store.godotengine.org/asset/dlight/godot-ai/ 标记当前版本不稳定。https://pypi.org/project/godot-ai/4.6.0/ 说明本地认证连接及遥测退出设置。
- https://github.com/SrDarkoll/godot-mcp ：文档验证 Windows Godot 4.6.3、Node 22+，支持 godot-mcp init --client antigravity，工作区 .agents/mcp_config.json。许可证与依赖须安装前复核。
- https://github.com/Coding-Solo/godot-mcp ：启动、运行、日志与停止。
- https://gdaimcp.com/docs/installation ：Antigravity 配置说明及 Windows 兼容处理。
阅读深度：公开文档相关章节/检索摘录，未审计完整源码，未运行测试。
## 接入门禁
先确认目标 CoGodot 官方链接及现有引擎版本；不把其他 MCP 冒充 CoGodot。不自动升级引擎。备份配置、固定版本、审查依赖许可与网络访问。独立测试工程验证只读项目路径、场景树、节点创建、保存重开、2D瓦片碰撞、动画、UI、运行日志、截图及回滚。仅绑定本地接口，关闭非必要遥测，不上传源码或凭证。测量基线与接入后的进程树内存、CPU、启动时间及操作延迟；无实测数据不得声称轻量。安装及正式迁移须另获授权。
## Antigravity 执行指令
先只读盘点项目类型、Godot版本、Git状态、现有插件与MCP配置；核实 CoGodot 官方来源及其是否支持机器接口。若不支持则报告，不擅自替换。根据现有版本提出 Godot AI 或其他 MCP 候选，提交安装清单与回滚方案。获授权后在独立工程测试上述门禁，记录版本、命令、日志、截图、性能与失败项；未通过不得接入正式工程。禁止擅自重构、升级引擎、安装未知软件或公开内部资料。
