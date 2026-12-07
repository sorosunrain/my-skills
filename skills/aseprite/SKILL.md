---
name: aseprite
description: 当用户要求用 Aseprite 绘制像素图标、制作逐帧动画、编辑 .aseprite 精灵，或将精灵导出为透明 PNG、GIF、精灵图集时使用。
---

# Aseprite 像素美术

通过 Aseprite MCP 操作精灵文件。下表使用工具短名，例如 `create_canvas` 对应 `mcp__aseprite__create_canvas`。若当前工具列表未展示所需操作，按 `aseprite` 和操作名搜索，并以客户端返回的参数定义为准。若找不到 Aseprite 工具，提示用户在当前客户端连接并启用 Aseprite MCP 服务。

| 用户要做什么 | 调用哪些工具 |
| --- | --- |
| 新建图标 | 用 `create_canvas` 指定画布像素尺寸和 `.aseprite` 文件路径。绘制轮廓、色块时用 `draw_line`、`draw_rectangle` 或 `draw_circle`，局部修像素用 `draw_pixels`。 |
| 修改已有精灵 | 先用 `get_sprite_info` 读取尺寸、图层、帧和标签，用 `view_sprite` 查看目标帧。需要另存变体时，先用 `copy_sprite` 创建副本，再编辑副本。 |
| 制作逐帧动画 | 用 `add_frames` 增加所需帧数，`duration_ms` 指定新增帧的时长。选择支持目标图层和帧的绘制工具，帧号从 1 开始。用 `view_sprite` 并排检查关键帧，需要核对脚底位置或位移时用 `get_bounds`。 |
| 导出交付物 | 单帧 PNG 用 `export_frame` 指定 `frame_index`；GIF 用 `export_animation`；图集用 `export_spritesheet`，需要帧坐标时一并指定 JSON 的 `data_filename`。 |

每轮绘制后用 `view_sprite` 检查轮廓、透明区域和像素对齐。用户要透明 PNG 时，保留源图的透明区域；要放大预览时，设置导出工具的整数 `scale`。按用户要求交付源文件和导出文件的实际路径。

优先使用专用 MCP 工具。只有它们无法表达所需操作时才用 `run_lua_script`；脚本修改精灵后须显式保存，再读取结果确认。
