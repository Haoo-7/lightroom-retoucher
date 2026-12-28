# lightroom-retoucher

把 Lightroom Classic 变成一个能被 Agent 驱动的后期工作台：选片、调色、精修 RAW、比较版本、导出成片，全部通过 `lightroom` MCP 完成，改动留在 Lightroom 里可以继续调整。

## 有什么用

让 Agent 直接操作 Lightroom Classic：先看 Lightroom 渲染出来的画面，再决定怎么改，改完再看一次。适合把一批照片的选片与后期交给它，而不只是得到一段"建议参数"。

- **选片**：批量看连拍预览，按神态、焦点、构图分成交付候选、保留、淘汰三档，并给出理由。
- **精修**：按「技术校正 → 明暗结构 → 颜色 → 风格 → 细节噪点」五轮走，每轮改少量参数并回看。
- **局部处理**：主体、天空、背景、渐变、画笔、范围遮罩，只在版本支持时使用。
- **批量与预设**：代表片通过后再套用到同组，可存成预设复用，也能贴着参考片的色调走。
- **导出核验**：导出到空目录，确认文件真的生成，再交付路径。

最终得到的是：可在 Lightroom 里回看的调整、可直接打开的成片，以及一份说明入选理由和改动内容的交付说明。

## 安装

### 让 Agent 安装

把这个仓库地址发给你的 Agent，说"装这个 Skill"：

```text
https://github.com/Haoo-7/lightroom-retoucher
```

### 用命令行安装

```bash
npx skills add Haoo-7/lightroom-retoucher
```

也可以直接 clone 到所用宿主的 skills 目录：

```bash
git clone https://github.com/Haoo-7/lightroom-retoucher
```

## 配置

### 1. 注册 lightroom MCP 服务

本 Skill 只对接 npm 包 `@mskalski/lightroom-mcp`：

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

服务默认只开 `core`（目录、预览、评级、导出）。要真正调色必须打开 `develop`，要做局部遮罩再打开 `masks`，改完重启服务。

### 2. 安装 Lightroom 插件

```bash
npx -y @mskalski/lightroom-mcp install-plugin
```

然后在 Lightroom Classic 的「文件 → 增效工具管理器」里确认插件已启用。

### 3. 不需要的东西

- 不需要 API Key、账号或云端配置。
- 不需要额外 Python/Node 脚本，Skill 本体只有文档。

## 使用

对 Agent 说这些就够了：

- "帮我挑一下这组扫街片，选 10 张精修"
- "这批毕业照按上一组的风格调一下，可以先出两张看效果"
- "把这几张的天空压一下，人提亮一点"
- "导出一版 JPG 给我"

**不会触发**：普通摄影知识问答、图片生成、手机滤镜、Capture One 或其它非 Lightroom 的后期流程。

## 兼容与依赖

- **Lightroom Classic** 桌面版，且必须处于运行状态；插件与服务通过本地 socket 通信。
- **Node.js 20+**，仅用于运行 MCP 服务与安装插件。
- **操作系统**：macOS 与 Windows 均可；版本门槛取决于 Lightroom 版本：

| 能力 | 最低版本 |
| --- | --- |
| 快照、全局滑块、局部滑块 | Lightroom Classic 11+ |
| 遮罩曲线 | 12.3+ |
| 遮罩 Point Color | 13.2+ |
| AI 去噪 | 15+ |
| 渐变/画笔/范围遮罩、People/Landscape | 15.6+，且 process version 为 15.4 |

版本不够时 Skill 会降级：只做选片与导出，或把建议参数写进交付说明让你手动填，不会硬写。

## 数据与边界

- 全程在本机进行：照片只在本机 Lightroom 目录与本地 MCP 服务之间流转，不上传任何云端服务。
- 不移动、不改名、不删除原始文件；已有调整先用快照或虚拟副本保住，再动手。
- 覆盖、删除、重置已有成片，跨场景批量改色，以及一次超过 20 张的批量写入，都会先停下来征求同意。
- 插件预设按 Adobe SDK 设计不出现在 Develop 面板，需要面板里能直接点选的预设，请在 Lightroom 里手动另存。
- 全局可写滑块不含 Profile、Color Grading、Calibration，这几项留给手动完成。

## 目录结构

```text
lightroom-retoucher/
├── SKILL.md                  # 主流程：路线判断、六步精修、停止条件
├── references/
│   ├── setup.md              # MCP 安装、工具集、版本门槛、连接排障
│   ├── workflow.md           # 分组、五轮参数区间、批量、导出与交付
│   └── masks.md              # 遮罩类型、局部滑块、坐标、常见故障
└── agents/                   # 宿主界面元数据（可选）
```

## 排查

- **工具里只有 core 相关能力**：`LIGHTROOM_MCP_TOOLSETS` 没开 `develop`，或改完没重启服务。
- **调用报没有可用 socket**：Lightroom 没开，或插件没启用。
- **遮罩检测后所有调用都卡住**：Lightroom 里弹了模态框（例如"未检测到天空"），点确定即可。
- **导出后找不到文件名**：导出工具只返回目录与数量，需要自己列目录确认。

License: 未指定，由仓库所有者决定。
