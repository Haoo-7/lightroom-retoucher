# 局部遮罩

只有遮罩工具集打开时才读本文。遮罩单独一轮，不和全局调整混在同一个调用计划里。

## 1. 先看清现状

- `list_masks` 读当前片的全部遮罩：id、类型、名称。写之前先读，避免重复建同一块区域。
- 新遮罩默认是中性的，写完不改变画面。必须再调 `set_mask_adjustments` 才会看见变化。反过来，只建了遮罩没调参数，交付时要说清楚。
- 已有遮罩先 `get_mask` 读回（滑块、曲线、Point Color 可分项读），别默认它是空的。

## 2. 选哪种遮罩

| 需求 | 工具 | 门槛 |
| --- | --- | --- |
| 压天空、提主体、背景分离 | `create_mask`（`subject` / `sky` / `background`） | Lightroom Classic 11+ |
| 具体人物、天空分层 | `create_mask`（`people` / `landscape`） | 15.6+，process version 15.4 |
| 渐变压边、径向提亮 | `create_gradient_mask` | 15.6+ |
| 局部涂抹 | `create_brush_mask`、`add_brush_strokes` | 15.6+ |
| 按亮度或颜色范围选 | `create_range_mask` | 15.6+ |
| 组合、反选、删除 | `combine_mask`、`invert_mask`、`delete_masks` | 组合 11+，删除 11+ |

版本或 process version 不满足时，几何与 AI 类遮罩会整体失败并且不改动照片。先核验再写，不要写完才发现不支持。

## 3. 局部滑块

`set_mask_adjustments` 用 Lightroom SDK 的局部键名，一次只改需要的那几个：

`local_Exposure`、`local_Contrast`、`local_Highlights`、`local_Shadows`、`local_Whites`、`local_Blacks`、`local_Texture`、`local_Clarity`、`local_Dehaze`、`local_Temperature`、`local_Tint`、`local_Saturation`、`local_Sharpness`、`local_LuminanceNoise`、`local_Moire`、`local_Defringe`。

- `local_Exposure` 是 -4 到 4，其余按 Lightroom 实际滑杆范围（通常 -100 到 100）。超出范围会在写入前被拒。
- 遮罩曲线用 `set_mask_curves`，主通道与红绿蓝各最多 32 对 0–255 的点。
- 遮罩内的 Point Color 用 `edit_mask_point_colors`，改完会回读，粘不住就回滚那一个色块。

## 4. 坐标规则

渐变、画笔、范围遮罩的坐标都是 0–1 归一化，原点是**未裁切原图**的左上角，y 向下增长。

- 画面已裁切时，先把可见位置换算回原图坐标，不要直接按预览里的像素比例填。
- 旋转或镜像的照片按 Lightroom 显示方向填，工具会自己换算；换算不了的方向会被拒。
- 渐变宽高是相对原图宽高的比例，测量发生在旋转之前。
- 画笔半径是相对长边的比例。

## 5. 执行顺序

1. `list_masks` 看现状，`get_mask` 读已有关键遮罩的值。
2. 建遮罩，先不加参数；需要多个部件就复用同一个 `mask_id` 追加组件。
3. 回看一张小预览，确认选中的区域对。
4. `set_mask_adjustments` 只写本轮需要的滑块。
5. 再回看，检查边缘、光晕、肤色和过渡。
6. 不满意就 `delete_masks` 删掉本轮新建的遮罩重来，不要在一个错选的遮罩上反复加参数。

## 6. 常见故障

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 检测超时并弹出「未检测到天空」 | AI 检测失败留下模态框，会卡住后续所有 Develop 调用 | 让用户在 Lightroom 里点确定，再继续 |
| 遮罩建好了但画面没变 | 新遮罩没有参数 | 调 `set_mask_adjustments` |
| 几何遮罩直接失败 | 版本低于 15.6 或 process version 不是 15.4 | 改用全局调整或让用户手动涂抹 |
| People / Landscape 卡很久 | 计算本身要几十秒到两分钟 | 等它返回，别并发再发一个 |
| 遮罩 id 不存在 | 照片被切换或遮罩被删 | 重新 `list_masks` 取当前 id |

`delete_masks` 只传 `photo_ids` 可以批量清空空遮罩；要精确删某几个，给 `mask_ids` 或 `tool_ids`，不要和 `all` 混用。
