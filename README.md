# myproj — Godot & Blender MCP Collection + Workflow Notes

本仓库集中归档了用于 **Godot 4 + Blender** AI 辅助 3D 游戏开发工作流的两个 MCP 项目，以及对应的环境搭建、升级验证与 3D 第三人称低模美术管线对话记录。

## 目录结构

```text
myproj/
├── godot-mcp/                    # Godot 纯 GDScript HTTP MCP 插件（已同步集成 godot-mcp-pro v1.18.0）
├── blender-mcp/                  # Blender MCP 插件与服务端（源自 ahujasid/blender-mcp）
└── docs/
    └── conversation-2026-12.md   # 完整脱敏对话归档（工具链部署、MCP 升级、监控插件、Blender 低模工作流规划）
```

## 项目说明

### 1. `godot-mcp/`
- 基于 [`DaxianLee/godot-mcp`](https://github.com/DaxianLee/godot-mcp) 的 HTTP JSON-RPC 2.0 MCP 插件架构，并已同步集成 [`youichi-uda/godot-mcp-pro`](https://github.com/youichi-uda/godot-mcp-pro) **`v1.18.0`** 的全部命令模块、工具类与运行时服务：
  - **27 个 Pro 命令模块**（含新增 `headless_commands.gd`、Godot 4.6/4.7/4.8 支持、写盘校验与串行化、`export_patch_pck`、`get_gridmap_info`、`setup_ik_modifier`、`add_virtual_joystick`、`add_trail_3d`、`set_theme_sound`、`show_editor_dock` 等）。
  - **189 个 `pro_*` 命令 + 21 类原生工具**（合计 **263 个 MCP 工具**）。
  - 已在 **Godot 4.7.2-stable** 无头模式下通过全部 66 个 `.gd` 脚本的解析与注册验证。
- 详细说明见 [`godot-mcp/README.md`](./godot-mcp/README.md) 与 [`godot-mcp/EXTENDING.md`](./godot-mcp/EXTENDING.md)。

### 2. `blender-mcp/`
- 源自 [`ahujasid/blender-mcp`](https://github.com/ahujasid/blender-mcp)（上游提交 `6e99eb5`，2026-06-11），通过 Blender 插件与 MCP Server 实现 AI 驱动的场景建模、材质配置与资产操作。
- 详细安装与使用方式见 [`blender-mcp/README.md`](./blender-mcp/README.md)。

### 3. `docs/conversation-2026-12.md`
- 记录了从工作区二进制工具链（Godot 4.7.2 + Blender 5.3.0）搭建、`godot-mcp` 升级至 `godot-mcp-pro` v1.18.0、Antigravity Context Monitor v1.18.3 安装，到第三人称 3D 低模角色 Blender 工作流与 AI 参考资源规划的完整对话归档。
