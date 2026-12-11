# 扩展 Godot MCP 插件

本文档说明如何为 godot-mcp-1 插件新增自定义命令/工具。

## Commands 是基于什么写的？

本插件中的 commands **没有统一的外部标准规范**，完全基于 **Godot 编辑器 API** 和 **常见游戏开发工作流** 自行封装。主要依赖以下 Godot 内部接口：

- `EditorInterface` — 打开场景、获取场景树根节点、运行场景、文件系统扫描等
- `EditorPlugin` / `EditorUndoRedoManager` — Undo/Redo 支持
- `ClassDB` — 动态实例化节点/资源
- `Node` / `Resource` 运行时 API — 属性读写、信号连接、子节点操作
- `ProjectSettings` / `FileAccess` / `DirAccess` — 项目配置与文件 I/O

## 新增功能需要查阅的核心文档

### 1. Godot 编辑器脚本 API（最重要）

MCP 插件是 `@tool` 脚本，运行在编辑器环境下，必须熟悉编辑器 API：

- [EditorInterface](https://docs.godotengine.org/en/stable/classes/class_editorinterface.html)
- [EditorPlugin](https://docs.godotengine.org/en/stable/classes/class_editorplugin.html)
- [EditorUndoRedoManager](https://docs.godotengine.org/en/stable/classes/class_editorundoredomanager.html)
- [EditorSettings](https://docs.godotengine.org/en/stable/classes/class_editorsettings.html)
- [EditorFileSystem](https://docs.godotengine.org/en/stable/classes/class_editorfilesystem.html)

### 2. 具体节点类型的 API

例如要新增灯光、环境、粒子等相关命令，需查阅对应节点文档：

- [Light3D](https://docs.godotengine.org/en/stable/classes/class_light3d.html)
- [WorldEnvironment](https://docs.godotengine.org/en/stable/classes/class_worldenvironment.html)
- [GPUParticles3D](https://docs.godotengine.org/en/stable/classes/class_gpuparticles3d.html)
- 其他节点以此类推

### 3. 项目设置参考

- [ProjectSettings](https://docs.godotengine.org/en/stable/classes/class_projectsettings.html)

### 4. Godot 官方教程

- [Making plugins](https://docs.godotengine.org/en/stable/tutorials/plugins/editor/making_plugins.html)
- [Editor-only features with `@tool`](https://docs.godotengine.org/en/stable/tutorials/plugins/running_code_in_the_editor.html)

---

## 扩展示例

### 在现有类别下新增命令

以在 `node_commands.gd` 中新增 `set_node_visible` 为例：

1. 打开 `addons/godot_mcp/commands/node_commands.gd`
2. 在 `get_commands()` 中注册新方法：

```gdscript
func get_commands() -> Dictionary:
    return {
        # ... 现有命令 ...
        "set_node_visible": _set_node_visible,
    }
```

3. 实现方法：

```gdscript
func _set_node_visible(params: Dictionary) -> Dictionary:
    var result := require_string(params, "node_path")
    if result[1] != null:
        return result[1]
    var node_path: String = result[0]

    var visible: bool = optional_bool(params, "visible", true)

    var root := get_edited_root()
    if root == null:
        return error_no_scene()

    var node := find_node_by_path(node_path)
    if node == null:
        return error_not_found("Node '%s'" % node_path)

    var old_value: bool = node.visible
    var undo_redo := get_undo_redo()
    undo_redo.create_action("MCP: Set %s visible=%s" % [node.name, visible])
    undo_redo.add_do_property(node, "visible", visible)
    undo_redo.add_undo_property(node, "visible", old_value)
    undo_redo.commit_action()

    return success({"node_path": node_path, "visible": visible})
```

**无需修改 `mcp_server.gd`** —— `node_commands.gd` 已在初始化时自动扫描，新命令会自动注册为 `pro_set_node_visible`。

### 新增一个全新的命令类别

以新增 `version_control_commands.gd`（Git 集成）为例：

1. 新建文件 `addons/godot_mcp/commands/version_control_commands.gd`：

```gdscript
@tool
extends "res://addons/godot_mcp/commands/base_command.gd"

func get_commands() -> Dictionary:
    return {
        "git_status": _git_status,
    }

func _git_status(_params: Dictionary) -> Dictionary:
    var output: Array = []
    var exit_code := OS.execute("git", ["status", "--short"], output, true)
    return success({
        "exit_code": exit_code,
        "output": "" if output.is_empty() else str(output[0])
    })
```

2. 在 `addons/godot_mcp/mcp_server.gd` 的 `_register_pro_commands()` 中的 `command_classes` 数组追加：

```gdscript
preload("res://addons/godot_mcp/commands/version_control_commands.gd"),
```

---

## 调试新命令

### 1. 查看 Godot Output 面板
所有 `print("[MCP] ...")` 输出都在 Godot 编辑器底部的 **Output** 标签页中。

### 2. Curl 直接调用
```bash
curl -X POST http://127.0.0.1:3000/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "pro_set_node_visible",
      "arguments": {"node_path": "Player", "visible": false}
    },
    "id": 1
  }'
```

### 3. 浏览器查看工具列表
```bash
curl http://127.0.0.1:3000/api/tools
```

### 4. 利用 `pro_execute_editor_script` 快速验证 API
Pro 已提供 `pro_execute_editor_script` 命令，可直接在编辑器中运行任意 GDScript，适合先验证某个 API 是否可行，再封装成正式命令。

---

## 需要掌握的技能

| 技能 | 说明 |
|------|------|
| GDScript | Godot 内置脚本语言 |
| `@tool` 脚本 | 在编辑器环境下运行的脚本 |
| Godot 节点树 | 场景树、owner、信号、分组等概念 |
| Godot 编辑器插件 | EditorPlugin、EditorInterface 的使用 |
