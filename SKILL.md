---
name: browser-auto-image
description: 用真实 Chrome/Edge 浏览器自动执行 browser image site 生图、四场景路由、单主体提示词书写、透明抠图后处理和素材验收。Use when the user says Browser生图, target image site生图, 生成图片, 生成某某图片, 直接生图, 生成UI/界面/按钮/图标, 生成背景/场景/环境, 生成人物/角色/头像/立绘, 抠图, 透明背景, or asks to generate game/UI image assets through a real browser session.
metadata:
  version: 1.0.0
---

# Browser Auto Image

> **一句话**: 将自然语言生图请求路由为 browser image site 四类资产任务，并用真实浏览器生成、下载、抠图和验收。
> **版本**: v1.0.0
> **用途**: 自动生成直接图片、UI、背景、人物四类游戏/项目位图资产。
> **适用范围**: 需要通过 target image site 网页、真实浏览器登录态、批量队列、透明抠图或组件导出的生图工作。

## @工作流: 四场景 Browser 生图

<!-- @类型: 主工作流 -->
<!-- @目的: 把用户的自然语言生图请求稳定路由到 direct-image、ui、background、character 四种场景，并生成可执行 queue manifest -->
<!-- @场景: 用户说 Browser 生图、target image site 生图、生成图片、生成某某图片、生成 UI、生成背景、生成场景、生成人物、生成角色、生成头像、生成立绘、抠图或透明背景 -->
<!-- @前置条件: 当前机器有 Node/npm；可用 Chrome 或 Edge；target image site 账号在指定真实浏览器 profile 内已登录或可人工登录 -->
<!-- @后置验证: manifest 不含默认 UI 参考图；Browser 任务可启动；UI/人物默认进入透明后处理；输出不复用旧图或上传参考图 -->
<!-- @验证点: 用户一句指令能命中四场景之一，并生成对应提示词、尺寸、cutoutPolicy 与运行命令 -->
<!-- @验证方式: 运行 `node scripts/auto-image-workflow/create-scenario-manifest.mjs --text "<用户指令>" --print` 检查 scenario 和 cutoutPolicy -->
<!-- @ID: wf-browser-four-scenario-generation -->

### @步骤1: 按触发词路由场景

| 用户说法 | 场景 | 默认后处理 |
|---|---|---|
| `生成图片`、`生成某某图片`、`直接生图`、`生成概念图/插画` | `direct-image` | 仅在用户要求透明/抠图时后处理 |
| `生成 UI`、`生成界面`、`生成按钮`、`生成图标`、`生成面板`、`生成横幅` | `ui` | 默认抠图与组件验收 |
| `生成背景`、`生成场景`、`生成环境`、`生成地图`、`生成关卡背景` | `background` | 默认不抠图 |
| `生成人物`、`生成角色`、`生成头像`、`生成立绘`、`生成 NPC` | `character` | 默认抠图与透明验收 |

- @动作: 默认用 `scripts/auto-image-workflow/create-scenario-manifest.mjs` 生成 manifest，不要手写旧三场景模板。
- @动作: UI 场景默认不添加任何参考图；除非用户明确给出图片路径，否则 manifest 必须省略 `referenceImages`。
- @动作: `direct-image`、`ui`、`character` 必须默认只生成一个独立主体/一个物品；提示词必须写明“物品过多会互相融合，导致生图、抠图和组件提取失败”。
- @动作: 背景只保留单一完整场景，不要多个场景拼接、道具堆叠或前景物品集合；前景物品过多也要提示会互相融合并导致复用失败。

### @步骤2: 自动写提示词并生成 manifest

```powershell
$skillRoot = (Get-Location).Path
$workflow = Join-Path $skillRoot "scripts\auto-image-workflow"
$env:AUTO_IMAGE_PROJECT_ROOT = (Get-Location).Path
node "$workflow\create-scenario-manifest.mjs" --text "生成魔法学院背包按钮 UI，需要透明背景" --print
```

- @动作: 单场景请求使用 `--scenario auto`，让脚本按触发词自动判断。
- @动作: 一次生成四类测试 manifest 时使用 `--all`。
- @动作: UI、人物和用户明确要求透明/抠图的任务必须保留 `cutoutPolicy: "solid_background_high_contrast"`。
- @动作: 提示词必须包含“请直接生成图片”，避免 Browser 只返回文字说明。
- @动作: 提示词必须默认避免敏感词、可读文字、标签、水印，以及透明后处理会失败的漂浮特效、阴影、光环、棋盘格透明和白/黑背景。

### @步骤3: 安装 npm 并打开沙箱/虚拟机真实浏览器

```powershell
$skillRoot = (Get-Location).Path
$workflow = Join-Path $skillRoot "scripts\auto-image-workflow"
$env:AUTO_IMAGE_PROJECT_ROOT = (Get-Location).Path
$browser = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
$profile = "C:\browser_auto_image_profile"

npm install --prefix $workflow

& "$workflow\run-browser-worker.ps1" `
  -Browser $browser `
  -ProfileDir $profile `
  -QueueFile ".auto-image-workflow-data\queues\image-manifest.json" `
  -Force
```

- @动作: 首次使用或登录失效时，在沙箱/虚拟机内打开同一个真实浏览器 profile 完成 target image site 登录。
- @动作: 运行前必须关闭同一浏览器的所有窗口；底层脚本会拒绝复用正在运行的浏览器进程，避免抓错会话或抓旧图。
- @动作: 不要用临时 profile、集成浏览器或网页抓取工具替代登录态。
- @动作: 长任务必须让 worker 运行到 completed 或 failed，不要用短超时中断浏览器。

### @步骤4: 对 UI 和人物执行透明后处理

```powershell
$skillRoot = (Get-Location).Path
$workflow = Join-Path $skillRoot "scripts\auto-image-workflow"
$env:AUTO_IMAGE_PROJECT_ROOT = (Get-Location).Path
& "$workflow\postprocess-transparent.ps1" `
  -InputImage ".auto-image-workflow-data\output\browser\<batch>\<asset>.png" `
  -ComponentSpecFile "$workflow\component-export-specs.sample.json"
```

- @动作: `ui` 和 `character` 默认执行透明后处理；`direct-image` 只有用户要求透明/抠图时执行；`background` 默认不执行。
- @动作: 不要把棋盘格预览、简单 flood fill 或未验收切片当成最终交付。
- @动作: 抠图提示默认避免波纹、运动弧线、速度线、动作痕迹、残影、漂浮星星、漂浮图标、投射阴影、接触阴影、发光、光环、文本、标签、网格、对话气泡、界面面板、代码片段、白底、黑底、噪点、断轮廓、裁剪身体部位、重叠姿势和跨帧姿势。

### @步骤5: 验证和封装

- @动作: 用 `node --check` 检查脚本语法，用四条典型指令分别验证 `direct-image`、`ui`、`background`、`character` 路由。
- @动作: 正式浏览器运行后，检查 `.auto-image-workflow-data/logs/browser/*.json`，确认下载的是当前提交后的新图，不是上传参考图或旧图。
- @动作: 发布前使用 KZ 校验：`python <kz-skill-creator>\scripts\skill_cli.py validate <skill-folder>`。
- @动作: 发布前使用 KZ 打包：`python <kz-skill-creator>\scripts\skill_cli.py package <skill-folder> <dist-dir>`。
- @动作: 打包目录必须排除 `node_modules`、测试输出、浏览器 profile、workspace pool、图片结果和默认 UI 参考图。

## 版本历史

- **v1.0.0** (2026-05-20) - 从混合自动生图工作流中拆出 browser image site 核心 provider，保留四场景路由、单主体提示词、真实浏览器运行、透明后处理和 KZ 封装流程。
