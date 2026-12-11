# Godot MCP Server

[English](./README_EN.md) | 中文

一个为 Godot 引擎设计的 Model Context Protocol (MCP) 服务器插件，让 AI 助手能够直接与 Godot 编辑器交互，实现 AI 驱动的游戏开发。

## 功能特性

### 核心功能（基础工具 + Pro 工具）
插件现集成 **godot-mcp-pro** 命令模块，提供 **170+ 个专业级 MCP 工具**，与原有基础工具共同覆盖完整开发工作流：

- **场景管理** - 创建、打开、保存场景，查看场景树结构
- **节点操作** - 添加、删除、移动节点，修改节点属性
- **脚本编辑** - 创建、读取、修改 GDScript 脚本
- **资源管理** - 加载、创建、修改游戏资源
- **文件系统** - 浏览项目文件，读写文件内容
- **编辑器控制** - 控制编辑器界面，管理选中对象、撤销重做
- **调试工具** - 查看日志，获取运行时信息
- **动画工具** - 创建和编辑动画，状态机管理
- **运行时调试** - 游戏内场景树查看、属性监控、输入模拟、截图录制回放
- **性能分析** - 编辑器性能监控、场景复杂度分析
- **批量操作** - 跨场景批量修改属性、批量查找引用
- **项目分析** - 未使用资源扫描、循环依赖检测、信号流分析
- **自动化测试** - 场景断言、压力测试、录制回放测试

### 视觉效果
- **材质工具** - 创建和配置材质
- **着色器工具** - 管理着色器参数
- **灯光工具** - 配置场景灯光
- **粒子工具** - 创建粒子效果
- **3D 场景** - 网格实例、灯光环境、摄像机配置

### 2D 开发
- **瓦片地图工具** - TileMap 编辑和配置
- **几何体工具** - 2D 几何图形创建

### 游戏玩法
- **物理工具** - 物理体和碰撞配置（2D/3D）
- **导航工具** - 导航网格和寻路
- **音频工具** - 音频播放和配置
- **输入系统** - 输入映射查看/设置、按键/鼠标/动作模拟

### 实用工具
- **UI 工具** - 用户界面组件、主题管理
- **信号工具** - 信号连接管理
- **分组工具** - 节点分组管理
- **导出部署** - 导出预设管理、Android 设备部署

### 扩展开发
- 支持通过 `EXTENDING.md` 自定义新增命令
- 命令自动发现，无需修改服务器核心代码
- 完整的 Undo/Redo 支持
- 异步命令支持（`await`）

### 多语言支持
插件界面支持 9 种语言，自动检测系统语言：
- English (英语)
- 简体中文
- 繁體中文
- 日本語 (日语)
- Русский (俄语)
- Français (法语)
- Português (葡萄牙语)
- Español (西班牙语)
- Deutsch (德语)

## 支持的 AI 客户端

### IDE 编辑器（一键配置）
- **Trae CN** - AI 编辑器中文版
- **Cursor** - AI 代码编辑器
- **Windsurf** - Codeium 的 AI 编辑器

### CLI 命令行工具（命令复制）
- **Claude CLI** - Anthropic Claude 命令行工具
- **Codex CLI** - OpenAI Codex 命令行工具
- **Gemini CLI** - Google Gemini 命令行工具

## 系统要求

- Godot Engine 4.x
- 支持的操作系统：Windows、macOS、Linux

## 安装步骤


1. 下载或克隆本仓库：
   ```bash
   git clone https://github.com/DaxianLee/godot-mcp.git
   ```

2. 将 `addons/godot_mcp` 文件夹复制到你的 Godot 项目的 `addons` 目录下：
   ```
   your_project/
   ├── addons/
   │   └── godot_mcp/
   │       ├── plugin.cfg
   │       ├── plugin.gd
   │       ├── mcp_server.gd
   │       ├── mcp_screenshot_service.gd
   │       ├── mcp_input_service.gd
   │       ├── mcp_game_inspector_service.gd
   │       ├── i18n/
   │       ├── tools/
   │       ├── commands/      # Pro 命令模块（26 个文件，170+ 工具）
   │       └── utils/         # 节点工具、属性解析器
   └── ...
   ```

3. 在 Godot 编辑器中，打开 `项目 -> 项目设置 -> 插件`

4. 找到 **Godot MCP Server** 并启用它


## 使用教程

### 1. 启动 MCP 服务器

插件启用后，你会在编辑器右侧看到 **GodotMCP** 面板：

- **服务器** - 显示服务器运行状态、端点地址、作者信息
- **工具** - 管理可用的 MCP 工具（按分类显示）
- **配置** - IDE 一键配置和 CLI 命令复制

默认配置：
- 端口：`3000`
- 地址：`http://127.0.0.1:3000/mcp`
- 自动启动：开启

### 2. 配置 AI 客户端

#### IDE 编辑器 - 一键配置

在 GodotMCP 面板中切换到「配置」标签，可以看到支持的 IDE 客户端。

##### Trae CN

1. 点击 Trae CN 下的「一键配置」按钮
2. 重启 Trae CN

配置文件位置：
- **macOS**: `~/Library/Application Support/Trae CN/User/mcp.json`
- **Windows**: `%APPDATA%\Trae CN\User\mcp.json`
- **Linux**: `~/.config/Trae CN/User/mcp.json`

##### Cursor

1. 点击 Cursor 下的「一键配置」按钮
2. 重启 Cursor

配置文件位置：`~/.cursor/mcp.json`

##### Windsurf

1. 点击 Windsurf 下的「一键配置」按钮
2. 重启 Windsurf

配置文件位置：`~/.codeium/windsurf/mcp_config.json`

#### CLI 命令行工具 - 复制命令

CLI 工具需要在终端中执行命令进行配置。在「配置」标签中：

1. 使用「配置范围」下拉框选择 scope：
   - **用户级** - 全局生效，所有项目都可使用
   - **项目级** - 仅当前项目生效

2. 复制对应工具的命令到终端执行

##### Claude CLI (Claude Code)

```bash
claude mcp add --scope <user|project> --transport http godot-mcp http://127.0.0.1:3000/mcp
```

##### Codex CLI

```bash
codex mcp add --scope <user|project> --transport http godot-mcp http://127.0.0.1:3000/mcp
```

##### Gemini CLI

```bash
gemini mcp add --scope <user|project> --transport http godot-mcp http://127.0.0.1:3000/mcp
```

### 3. 开始使用

配置完成后，在 AI 客户端中你可以直接操作 Godot 项目：

```
用户：帮我创建一个新场景，添加一个 Sprite2D 节点

AI：好的，我来为你创建场景...
    [调用 scene_create 创建场景]
    [调用 node_add 添加 Sprite2D 节点]
    完成！已创建包含 Sprite2D 节点的新场景。
```

## 工具列表

插件提供两类工具：
- **基础工具** - 原有核心工具，直接通过名称调用
- **Pro 工具** - 来自 `godot-mcp-pro` 的 170+ 个专业工具，调用时需加上 `pro_` 前缀（如 `pro_add_node`）

> 完整工具列表可通过 `curl http://127.0.0.1:3000/api/tools` 查看。

### 基础工具

| 类别 | 工具名 | 描述 |
|------|--------|------|
| 场景 | `scene_create` / `scene_open` / `scene_save` | 场景的创建、打开、保存 |
| 场景 | `scene_get_tree` / `scene_get_current` | 获取场景树和当前场景信息 |
| 节点 | `node_add` / `node_delete` / `node_get` | 节点的增删查 |
| 节点 | `node_set_property` / `node_get_property` | 节点属性的读写 |
| 节点 | `node_move` / `node_rename` / `node_duplicate` / `node_find` | 节点操作 |
| 脚本 | `script_create` / `script_read` / `script_write` / `script_attach` | 脚本管理 |
| 资源 | `resource_load` / `resource_create` / `resource_save` | 资源管理 |
| 文件系统 | `filesystem_list` / `filesystem_read` / `filesystem_write` / `filesystem_delete` | 文件操作 |
| 项目 | `project_get_info` / `project_get_settings` | 项目信息 |
| 编辑器 | `editor_get_selection` / `editor_select_node` / `editor_undo_redo` | 编辑器控制 |
| 调试 | `debug_get_logs` | 获取调试日志 |
| 动画 | `animation` / `animation_state_machine` | 动画和状态机 |
| 视觉 | `material` / `shader` / `lighting` / `particle` | 材质、着色器、灯光、粒子 |
| 2D | `tilemap` / `geometry` | 瓦片地图和几何体 |
| 物理 | `physics` | 物理体和碰撞 |
| 导航 | `navigation` | 导航网格和寻路 |
| 音频 | `audio` | 音频播放和配置 |
| UI | `ui` | 用户界面组件 |
| 信号 | `signal` | 信号连接管理 |
| 分组 | `group` | 节点分组管理 |

### Pro 工具（共 170+，26 个模块）

#### 场景与节点 (`pro_scene_*` / `pro_node_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_get_scene_tree` | 获取场景树（带节点路径） |
| `pro_create_scene` / `pro_open_scene` / `pro_save_scene` / `pro_delete_scene` | 场景的增删改查 |
| `pro_add_scene_instance` / `pro_play_scene` / `pro_stop_scene` | 实例化与运行场景 |
| `pro_add_node` / `pro_delete_node` / `pro_duplicate_node` / `pro_move_node` | 节点增删复制移动 |
| `pro_update_property` / `pro_get_node_properties` / `pro_rename_node` | 属性读写与重命名 |
| `pro_connect_signal` / `pro_disconnect_signal` | 信号连接管理 |
| `pro_set_node_groups` / `pro_get_node_groups` / `pro_find_nodes_in_group` | 分组管理 |
| `pro_set_anchor_preset` / `pro_add_resource` | UI 锚点、资源附加 |

#### 3D 场景 (`pro_scene_3d_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_add_mesh_instance` | 添加 3D 网格实例 |
| `pro_setup_lighting` | 配置灯光（方向光/点光源/聚光灯） |
| `pro_set_material_3d` | 设置 3D 材质 |
| `pro_setup_environment` | 配置环境（天空、雾、环境光） |
| `pro_setup_camera_3d` | 设置 3D 摄像机 |
| `pro_add_gridmap` | 添加 GridMap |

#### 脚本 (`pro_script_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_list_scripts` / `pro_read_script` / `pro_create_script` / `pro_edit_script` | 脚本的列出、读取、创建、编辑 |
| `pro_attach_script` / `pro_get_open_scripts` / `pro_validate_script` | 附加脚本、验证语法 |

#### 动画 (`pro_animation_*` / `pro_animation_tree_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_list_animations` / `pro_create_animation` / `pro_add_animation_track` | 动画列表、创建、轨道 |
| `pro_set_animation_keyframe` / `pro_get_animation_info` / `pro_remove_animation` | 关键帧、信息、删除 |
| `pro_create_animation_tree` / `pro_get_animation_tree_structure` | 动画树创建和结构查看 |
| `pro_add_state_machine_state` / `pro_remove_state_machine_state` | 状态机状态管理 |
| `pro_add_state_machine_transition` / `pro_remove_state_machine_transition` | 状态机过渡管理 |
| `pro_set_blend_tree_node` / `pro_set_tree_parameter` | 混合树和参数 |

#### 物理 (`pro_physics_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_setup_collision` | 配置碰撞形状 |
| `pro_set_physics_layers` / `pro_get_physics_layers` | 物理层读写 |
| `pro_add_raycast` | 添加射线检测 |
| `pro_setup_physics_body` | 设置物理体（RigidBody/CharacterBody 等） |
| `pro_get_collision_info` | 获取碰撞信息 |

#### 音频 (`pro_audio_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_get_audio_bus_layout` / `pro_add_audio_bus` / `pro_set_audio_bus` | 音频总线管理 |
| `pro_add_audio_bus_effect` | 添加音频效果器 |
| `pro_add_audio_player` / `pro_get_audio_info` | 音频播放器和信息 |

#### 粒子 (`pro_particle_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_create_particles` / `pro_set_particle_material` | 创建粒子和材质 |
| `pro_set_particle_color_gradient` / `pro_apply_particle_preset` | 颜色渐变和预设 |
| `pro_get_particle_info` | 获取粒子信息 |

#### 着色器 (`pro_shader_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_create_shader` / `pro_read_shader` / `pro_edit_shader` | 着色器的创建、读取、编辑 |
| `pro_assign_shader_material` / `pro_set_shader_param` / `pro_get_shader_params` | 材质分配和参数管理 |

#### 瓦片地图 (`pro_tilemap_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_tilemap_set_cell` / `pro_tilemap_fill_rect` / `pro_tilemap_get_cell` | 单元格操作 |
| `pro_tilemap_clear` / `pro_tilemap_get_info` / `pro_tilemap_get_used_cells` | 清除和信息查询 |

#### 主题 (`pro_theme_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_create_theme` | 创建主题 |
| `pro_set_theme_color` / `pro_set_theme_constant` / `pro_set_theme_font_size` / `pro_set_theme_stylebox` | 主题属性设置 |
| `pro_setup_control` / `pro_get_theme_info` | 控件配置和主题信息 |

#### 导航 (`pro_navigation_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_setup_navigation_region` / `pro_bake_navigation_mesh` | 导航区域和网格烘焙 |
| `pro_setup_navigation_agent` / `pro_set_navigation_layers` / `pro_get_navigation_info` | 导航代理和层管理 |

#### 输入 (`pro_input_*` / `pro_input_map_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_simulate_key` / `pro_simulate_mouse_click` / `pro_simulate_mouse_move` | 按键和鼠标模拟 |
| `pro_simulate_action` / `pro_simulate_sequence` | 动作和序列模拟 |
| `pro_get_input_actions` / `pro_set_input_action` | 输入映射读写 |

#### 项目与资源 (`pro_project_*` / `pro_resource_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_get_project_info` / `pro_get_filesystem_tree` / `pro_search_files` / `pro_search_in_files` | 项目信息和文件搜索 |
| `pro_get_project_settings` / `pro_set_project_setting` | 项目设置读写 |
| `pro_add_autoload` / `pro_remove_autoload` | Autoload 管理 |
| `pro_read_resource` / `pro_edit_resource` / `pro_create_resource` / `pro_get_resource_preview` | 资源管理 |

#### 编辑器 (`pro_editor_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_get_editor_errors` / `pro_get_output_log` / `pro_clear_output` | 错误和日志 |
| `pro_get_editor_screenshot` / `pro_get_game_screenshot` / `pro_compare_screenshots` | 截图对比 |
| `pro_execute_editor_script` | 在编辑器中执行任意 GDScript |
| `pro_reload_plugin` / `pro_reload_project` | 重载插件和项目 |
| `pro_get_signals` | 获取编辑器信号 |
| `pro_get_editor_camera` / `pro_set_editor_camera` | 编辑器摄像机控制 |
| `pro_set_auto_dismiss` | 自动关闭弹窗 |

#### 批量操作 (`pro_batch_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_find_nodes_by_type` / `pro_find_signal_connections` / `pro_find_node_references` | 查找节点、信号、引用 |
| `pro_batch_set_property` / `pro_cross_scene_set_property` | 批量和跨场景修改属性 |
| `pro_batch_add_nodes` | 批量添加节点 |
| `pro_get_scene_dependencies` | 获取场景依赖 |

#### 项目分析 (`pro_analysis_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_find_unused_resources` | 扫描未使用资源 |
| `pro_analyze_signal_flow` | 分析信号流 |
| `pro_analyze_scene_complexity` | 分析场景复杂度 |
| `pro_find_script_references` | 查找脚本引用 |
| `pro_detect_circular_dependencies` | 检测循环依赖 |
| `pro_get_project_statistics` | 获取项目统计 |

#### 运行时调试 (`pro_runtime_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_get_game_scene_tree` / `pro_get_game_node_properties` / `pro_set_game_node_property` | 游戏内节点树和属性 |
| `pro_capture_frames` / `pro_monitor_properties` | 帧捕获和属性监控 |
| `pro_execute_game_script` | 在游戏运行时执行脚本 |
| `pro_start_recording` / `pro_stop_recording` / `pro_replay_recording` | 输入录制和回放 |
| `pro_find_nodes_by_script` / `pro_get_autoload` | 脚本查找和 Autoload 获取 |
| `pro_batch_get_properties` / `pro_find_ui_elements` / `pro_click_button_by_text` | 批量属性和 UI 交互 |
| `pro_wait_for_node` / `pro_find_nearby_nodes` / `pro_navigate_to` / `pro_move_to` | 节点等待和导航 |
| `pro_watch_signals` | 监听信号 |

#### 性能分析 (`pro_profiling_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_get_performance_monitors` / `pro_get_editor_performance` | 性能监控和编辑器性能 |

#### 测试 (`pro_test_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_run_test_scenario` / `pro_assert_node_state` / `pro_assert_screen_text` | 运行测试和断言 |
| `pro_run_stress_test` / `pro_get_test_report` | 压力测试和报告 |

#### 导出部署 (`pro_export_*` / `pro_android_*`)
| 工具名 | 描述 |
|--------|------|
| `pro_list_export_presets` / `pro_export_project` / `pro_get_export_info` | 导出预设和打包 |
| `pro_list_android_devices` / `pro_get_android_preset_info` / `pro_deploy_to_android` | Android 设备管理和部署 |

## 扩展开发

插件支持自定义命令扩展，详见 [`EXTENDING.md`](./EXTENDING.md)。

- 在现有命令模块中新增方法，命令会自动注册（带 `pro_` 前缀）
- 新增完整命令类别只需创建文件并在 `mcp_server.gd` 中注册
- 支持 Undo/Redo、异步执行和参数校验
- 可利用 `pro_execute_editor_script` 快速验证 Godot API

## 常见问题

### Q: 服务器无法启动？
A: 请检查端口是否被占用，尝试更换端口后重启。

### Q: AI 客户端无法连接？
A:
1. 确保 MCP 服务器正在运行（状态显示为绿色）
2. 检查配置文件中的端口号是否正确
3. 重启 AI 客户端

### Q: 修改了端口后需要做什么？
A: 需要同时更新 AI 客户端的配置文件中的端口号，然后重启客户端。

### Q: 如何切换界面语言？
A: 在「服务器」标签的设置区域，使用「语言」下拉框选择你需要的语言。

### Q: Pro 工具和基础工具有什么区别？
A: **基础工具**是插件原生提供的一组通用工具；**Pro 工具**来自 `godot-mcp-pro` 模块，数量更多（170+）、粒度更细、覆盖场景更丰富（如运行时调试、性能分析、批量操作、Android 部署等）。Pro 工具调用时需加上 `pro_` 前缀。

### Q: 如何查看完整的工具列表？
A: 插件运行后，在终端执行：
```bash
curl http://127.0.0.1:3000/api/tools
```
即可返回服务器注册的所有工具及其描述。

### Q: 如何测试某个 Pro 命令是否正常工作？
A: 可直接使用 curl 调用，例如：
```bash
curl -X POST http://127.0.0.1:3000/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "pro_get_scene_tree",
      "arguments": {}
    },
    "id": 1
  }'
```
也可以在 Godot 编辑器中使用 `pro_execute_editor_script` 命令直接运行 GDScript 代码验证 API。

### Q: 基础工具和 Pro 工具名称冲突怎么办？
A: 所有 Pro 工具在注册时自动添加 `pro_` 前缀，不会与基础工具冲突。例如 Pro 模块中的 `add_node` 注册为 `pro_add_node`。

## 许可证

本项目采用 **非商业使用许可证**。

### 允许：
- 个人学习和研究使用
- 非商业性质的开源项目使用
- 教育和教学目的使用

### 禁止：
- 商业用途（包括但不限于销售、集成到商业产品中）
- 未经授权的再分发

如需商业使用授权，请联系作者。

## 作者

**LIDAXIAN**

- GitHub: [https://github.com/DaxianLee/godot-mcp](https://github.com/DaxianLee/godot-mcp)
- 微信: `lidaxian-AI`

## 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建你的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个 Pull Request

## 致谢

- [Godot Engine](https://godotengine.org/) - 开源游戏引擎
- [Model Context Protocol](https://modelcontextprotocol.io/) - AI 交互协议规范

---

如果这个项目对你有帮助，请给一个 Star！
