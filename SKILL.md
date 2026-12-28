---
name: lightroom-retoucher
description: 用 Lightroom Classic 和 lightroom MCP 替用户选片、调色、精修 RAW、比较版本并导出成片。用户说帮我修图、挑片、调色、套色或导出这组照片时使用。普通摄影问答、图片生成、手机滤镜和 Capture One 流程不要调用。
compatibility: 需要 Lightroom Classic 桌面版与 lightroom MCP（npm @mskalski/lightroom-mcp）。服务默认只开 core 工具集，改色与局部遮罩要另开 develop 和 masks。AI 遮罩、去噪与 Point Color 有最低版本门槛。
metadata:
  version: "0.2.0"
---

# Lightroom 后期师

交付标准：选片有理由，调整能在 Lightroom 里回看，成片能打开。判断依据是 Lightroom 渲染出来的画面，不是对原始文件的猜测。

## 先定路线

本 Skill 只对接 `lightroom` 这个 MCP 服务（npm `@mskalski/lightroom-mcp`）。换成别的 Lightroom 集成会缺工具、缺参数语义，不要拿它冒充。

| 现场 | 路线 | 能承诺什么 |
| --- | --- | --- |
| Lightroom Classic 已打开，`lightroom` 服务已连上，能看到 develop 与 masks 的工具 | 闭环精修 | 选片、全局与局部调整、导出核验 |
| 只有 core 工具（目录、预览、评级、导出） | 选片交付 | 选片、评级、导出；不承诺真实调色 |
| 没有 `lightroom` 服务，或 Lightroom 没运行 | 停在准备 | 说清缺什么，给出安装与恢复路径 |

装哪个包、开哪些工具集、版本门槛和连接排障都在 `references/setup.md`。第一次在这个环境里干活先读它，核验不过就走降级，不要边猜边写。

## 闭环精修

### 1. 认素材

- `list_folders`、`get_folder_photos`、`get_selected_photos` 定目录、完整文件名和 photo_id。
- 同名 RAW 与 JPG 是两个对象：RAW 决定调色，JPG 只用来判断构图、焦点和神态。
- `get_photo_metadata` 的 `isVirtualCopy` 与 `virtualCopy` 区分副本，别把虚拟副本当另一张片子。
- 已有调整先 `list_develop_snapshots`；要保住用户现有成片，就新建快照或 `create_virtual_copies`，绝不重置原片。

### 2. 选片

- 连拍用 `get_photo_previews` 一批看（单次不超过 20 张，`size` 用 `cull`），比神态、焦点、构图。
- 要看细节再单独 `get_photo_preview`，`size` 用 `detail`；只查某个角落就用 `region` 裁出来看。
- 想量化而不是凭感觉时，`get_photo_stats` 给直方图、平均亮度和锐度，可用来筛欠曝和脱焦。
- 分成交付候选、保留、淘汰三档，每档一句理由；证据不足标待确认，不硬判。
- 评级和旗标只是记录，用户没要求归档就不写；要写先用 `set_rating_and_flag` 报一次计划。

### 3. 定风格

- 先看主体、光线、构图，再定风格，不套用上一组的参数。
- 按光线分组（户外阴影、室内暖光、舞台、逆光、高 ISO），每组一张代表片先走通。
- 单次选片反馈只对本次有效；用户明确说以后都这样，才写成长期偏好。
- 要贴着某张参考片的色调走，用 `match_photo_style`：它先给目标建快照，再复制允许的全局键，事后能回滚。

### 4. 精修

一轮只做一件事，改完立刻回看，不要一次写几十个参数：

1. 技术校正：`WhiteBalance`、`Exposure2012`、`Highlights2012`、`Shadows2012`、`Whites2012`、`Blacks2012`。
2. 明暗结构：`Contrast2012` 加减，黑白场微调，必要时点曲线。
3. 颜色校正：先白平衡，再照画面里的肤色、植被、天空、中性物做有限 HSL。
4. 风格化：只动当前版本能读回、能渲染出来的滑块。
5. 细节与噪点：按 ISO 和 100% 检查决定，高 ISO 才用 `apply_denoise`。

- `set_develop_settings` 写少量键，再 `get_photo_preview` 回看，形成闭环；参数区间见 `references/workflow.md`。
- 会驱动 Develop 的调用要一次一个，等上一个返回再发下一个，否则会被拒绝。
- 要局部处理先读 `references/masks.md`；遮罩单独一轮，不和全局调整混写。
- 画面变差就回滚到快照，不要靠连续盲调试出来。

### 5. 校验

- 主体曝光、肤色、高光是否溢出、阴影是否有细节、过渡是否生硬。
- 100% 看噪点、锐化与遮罩边缘；看不清再看一次。
- 批量应用只复制本轮确认过的字段，别顺手带裁切、镜头校正和局部调整。
- 交付前分清三种状态：预览看过、参数已写入 Lightroom、文件已导出并核验。

### 6. 交付

- `export_photos` 导到新的空目录；只返回目录和数量，不给文件名，必须自己确认新文件。
- 用中文说清关键审美选择：每组一两张代表作，讲为什么选它、动了什么、画面变了什么。
- 告诉用户在 Lightroom 的哪个模块、哪个面板能看到这些改动。
- 给出预览、可打开的成片路径，以及哪些片子还需要局部处理。

## 复用与批量

- 先跑代表片，用户认了再套同组字段；跨场景不套同一组参数。
- 批量复制用 `copy_develop_settings` 并显式给出字段清单，省略字段等于连 AI 遮罩一起搬。
- 看这批片子的参数分布用 `summarize_develop_settings`（默认只统计四星以上），别逐张手抄。
- 存风格用 `create_develop_preset` 从代表片取显式字段，再 `compare_develop_presets` 对齐；插件预设不出现在 Develop 面板，交付时要说明。

## 停止条件

出现下列情况停下来问，不自行决定：

- 要覆盖、删除或重置用户已有的调整与成片。
- 跨场景批量改色，或一次批量超过 20 张。
- 当前 Lightroom 版本不支持要用的能力（AI 遮罩、去噪、People/Landscape）。
- 连续两轮回看都没有可见改善，或改动开始来回震荡。
- 用户要的是合成、换天、AI 生成这类不属于 Lightroom 调整的活。

## 阶段收尾

交付后按当前状态给最多三条下一步，标出推荐项与代价，不复述整套流程：

| 当前状态 | 可选下一步 |
| --- | --- |
| 代表片已通过 | 批量套用到同组；逐张过例外；先导出一版给用户看 |
| 整组已导出 | 做同风格预设；补局部处理；补交付说明 |
| 用户只看了选片 | 继续精修入选片；换一个风格方向重做一轮 |

## 资源导航

| 需要 | 读 |
| --- | --- |
| 装哪个 MCP、开哪些工具集、版本门槛、连不上怎么办 | `references/setup.md` |
| 分组、五轮参数区间、批量、导出与交付格式 | `references/workflow.md` |
| 遮罩、AI 主体与天空、坐标、局部滑块 | `references/masks.md` |
