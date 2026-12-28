# 环境核验与安装

只有 `references/setup.md` 这一份环境说明。装错了、开少工具集、版本不够，都在这里查。

## 1. 确认服务名

本 Skill 只对接 npm 包 `@mskalski/lightroom-mcp` 提供的 `lightroom` MCP 服务，配套它自带的 Lightroom 插件。换成别的 Lightroom 集成时工具名与参数语义都不同，不要硬套本文的命令。

## 2. 安装

### MCP 服务

在 MCP 客户端里注册一个名为 `lightroom` 的服务：

```json
{
  "mcpServers": {
    "lightroom": {
      "command": "npx",
      "args": ["-y", "@mskalski/lightroom-mcp"],
      "env": { "LIGHTROOM_MCP_TOOLSETS": "core,develop,masks" }
    }
  }
}
```

需要 Node.js 20 以上。首次注册后要重启客户端，新任务里工具才会出现。

### Lightroom 插件

插件只需装一次：

```bash
npx -y @mskalski/lightroom-mcp install-plugin
```

装完在 Lightroom Classic 的「文件 → 增效工具管理器」里确认插件已启用。服务端与插件通过本地 socket 通信，插件的状态面板能看到连接情况。

## 3. 工具集

服务默认只开 `core`。改色和局部遮罩必须显式打开，改完重启服务：

| 值 | 作用 | 本 Skill 用到的工具 |
| --- | --- | --- |
| `core`（默认必开） | 目录、元数据、预览、评级、导出 | `list_folders`、`get_folder_photos`、`get_selected_photos`、`search_photos`、`get_photo_metadata`、`get_photo_previews`、`get_photo_preview`、`get_photo_stats`、`set_rating_and_flag`、`set_color_label`、`export_photos`、`list_export_presets` |
| `develop` | 全局调整、快照、预设、去噪 | `get_photo_metadata`（sections=developSettings）、`set_develop_settings`、`create_develop_snapshot`、`list_develop_snapshots`、`apply_develop_snapshot`、`create_virtual_copies`、`copy_develop_settings`、`match_photo_style`、`apply_denoise`、`create_develop_preset`、`compare_develop_presets`、`export_develop_preset`、`summarize_develop_settings` |
| `masks` | 局部遮罩 | `list_masks`、`create_mask`、`create_gradient_mask`、`create_brush_mask`、`create_range_mask`、`add_brush_strokes`、`get_mask`、`set_mask_adjustments`、`set_mask_curves`、`edit_mask_point_colors`、`delete_masks` |

`all` 等于三个都开。设置写错时服务会报 `unknown toolset`，按上表的拼写改。

## 4. 版本门槛

| 能力 | 最低版本 |
| --- | --- |
| 快照、预设、全局滑块 | Lightroom Classic 11+ |
| 局部滑块（`set_mask_adjustments`） | 11+ |
| 遮罩曲线 | 12.3+ |
| 遮罩 Point Color | 13.2+ |
| AI 去噪（`apply_denoise`） | 15+ |
| 渐变、画笔、范围遮罩，People / Landscape 遮罩 | 15.6+，且照片 process version 需为 15.4 |

几何类与 AI 类遮罩写入前要先读 Lightroom 版本、process version 和已有遮罩格式；对不上就整体放弃，不改任何东西。版本不确定时先做全局调整，遮罩交给用户手动完成。

## 5. 连接与并发

- 每次开干先 `get_selected_photos` 或 `list_folders` 探一次。能返回数据才算连上。
- 报错没有可用 socket、或工具调用超时，说明 Lightroom 没开或插件没启用。停下来让用户处理，不要反复重试。
- 会驱动 Develop 的调用（写参数、遮罩、去噪、AI 检测）一次只能跑一个。上一个没返回就发下一个会被拒绝。
- 遮罩检测可能弹出「未检测到天空」这类模态框，会卡住后续所有 Develop 调用。提示用户在 Lightroom 里点确定后再继续。
- `export_photos` 遇到照片的 AI 设置过期会弹出更新对话框，同样会阻塞。

## 6. 降级路径

| 情况 | 怎么办 |
| --- | --- |
| 只有 `core` | 做选片、评级、导出，明确说明没有写入任何调色参数；把建议参数写在交付说明里，让用户手动填 |
| 没有 `lightroom` 服务 | 先按第 2 节装，装不上就说明缺什么，不改文件 |
| Lightroom 版本不够 | 跳过 AI 遮罩、去噪、People/Landscape，用全局调整加 Lightroom 界面手动局部处理 |
| 用户不在本机 | 让他把照片先导入 Lightroom 目录；本机没有目录就停在选片建议 |

## 7. 已知边界

- `export_photos` 只返回目标目录和数量，不返回文件名。导出后必须自己确认新文件。
- 插件预设（`create_develop_preset`）按 SDK 设计不出现在 Develop 面板，只能导出交接。
- 全局可写键不含 Profile、Color Grading、Calibration。这几项要留给用户在 Lightroom 里手动完成。
- 没有虚拟副本、撤销、重置以外的目录级回滚能力；回滚靠快照。
