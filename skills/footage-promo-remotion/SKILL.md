---
name: footage-promo-remotion
description: 用实拍素材（手机视频、录屏、产品演示）制作电影感宣传片的完整工作流：ffprobe体检 → ffmpeg抽帧+contact sheet看片 → 文案分镜 → Remotion代码化编排（帧表卡点、2.5D运镜、字幕图层、音乐包络）→ 静帧预览 → h264渲染。适用于"把实拍素材做成宣传片""产品演示视频""现场录屏宣传片"，参考案例：现场签到制卡宣传片。
---

# footage-promo-remotion：实拍素材宣传片工作流

从实拍素材到 1080p 宣传片的端到端流程。范例项目（已验收成片）：
`D:\code\work\lcbox\docs\功能清单方案与原型\现场签到制卡解决方案\remotion-promo\`
（720帧 / 30fps / 1920x1080，6 段实拍素材，7 个场景）。

## 核心理念

1. **素材静音、音乐驱动**：所有视频素材 `muted`，节奏完全由一条音乐底床（`promo-bed.wav`）驱动，切点对齐音乐节拍。
2. **帧表即分镜**：用 `CUTS` 常量表（帧号 → 场景边界）作为唯一事实源，字幕进度条、场景切换、音乐淡入淡出全部引用它。
3. **文案是图层**：标题/步骤芯片/副标题都是代码组件（spring 入场），不进剪辑软件手排。
4. **引擎版本**：Remotion 4.0.489 + React 19 + Tailwind v4（模板项目可整体复制改造）。

## 六阶段工作流

### 阶段 1：素材体检

对每个源视频跑 ffprobe，汇总为 JSON（范例：`analysis_extracts/video_metadata.json`）：

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate,nb_frames,duration -of json <video>
```

产出：每段素材的分辨率/帧率/时长清单。分辨率混杂（854x480 与 1920x1080）不是问题，渲染层用 `objectFit: 'cover'` 统一。

### 阶段 2：抽帧 + contact sheet 看片

```bash
# 每 3 秒抽一帧
ffmpeg -i <src.mp4> -vf fps=1/3 -q:v 2 video_frames/%03d.jpg
# 拼接触点表（每张 4x5 格）供 AI / 人工一次看完全片
ffmpeg -i <src.mp4> -vf "fps=1/3,scale=320:-1,tile=4x5" analysis_contact_sheets/<name>_contact.jpg
```

AI 逐张 contact sheet 分析：每段素材里哪些时刻可用、画面质量、语义内容，写出选段结论（时间点）。

### 阶段 3：文案与分镜

- 结合需求文档/转写文本，确定影片叙事线（范例：intro → 连接 → 读卡 → 核验 → 制卡 → 交付 → outro，共 7 幕）。
- 每幕写三层文案：Kicker（小标）+ Headline（两行大标，其一强调色）+ Subline（一句副文），流程幕再加 StepChip（01~05 序号芯片）。
- 总时长先定死（范例 24s = 720帧@30fps），再反推每幕帧数。

### 阶段 4：素材精剪与资产准备

- 从源片裁出要用的时间段，**语义化重命名**存入 `public/clips/`（范例：`device-wide / device-status / read-card / face-verify / print-flow / printer-ready`）。
- 准备音乐底床 `public/*.wav`（时长 ≥ 成片，首尾留淡入淡出空间）。
- 代码内还有二次精剪参数：`trimBefore`（帧，跳过开头）和 `playbackRate`（慢放强调，如 0.6）——优先用这两个微调，少一次 ffmpeg 重剪。

### 阶段 5：Remotion 编排

工程结构：`src/index.ts`（注册）、`src/Root.tsx`（Composition：id/durationInFrames/fps/width/height）、`src/<Promo>.tsx`（全部场景）。

关键模式（直接照抄范例 `CheckInCardPromo.tsx`）：

```ts
// 1. 帧表卡点（含 AAC 音频延迟补偿，见"陷阱"）
const CUTS = { intro: 0, connect: 92, read: 185, verify: 301, print: 427, deliver: 550, outro: 652, end: 720 };

// 2. 场景容器：素材铺满 + 调色 + 双层压暗渐变，children 为文案图层
<OffthreadVideo src={staticFile(src)} muted trimBefore={...} playbackRate={...}
  style={{ objectFit: 'cover', filter: 'saturate(0.86) contrast(1.06) brightness(0.92)' }} />
// 之上叠：线性渐变压暗层 + 青色 radial 辉光层

// 3. 入场动画统一用 spring（damping 16~19 / stiffness 120~170），位移用 interpolate(appear,[0,1],[48,0])

// 4. 音乐包络 + 音画对齐
<Audio src={staticFile('promo-bed.wav')} volume={(f) => interpolate(f,[0,25,650,719],[0,0.7,0.7,0],{easing: Easing.inOut(Easing.quad)})} />

// 5. 全局层：进度导轨（CUTS 驱动点亮）、角落品牌、四边暗角 inset boxShadow
```

主题色收敛在 `COLORS` 常量（深底 ink + cyan/lime 强调），字体 `"Microsoft YaHei"/"PingFang SC"` 兜底。

### 阶段 6：预览 → 渲染 → 验证

```bash
npm run typecheck                                # tsc --noEmit
npx remotion still src/index.ts <Id> out/preview-<frame>.png --frame=360   # 关键帧静帧检查
npx remotion render src/index.ts <Id> out/<中文名>.mp4 --codec=h264 --crf=17 --audio-codec=aac
ffprobe out/<成片>.mp4                            # 验证时长/分辨率/音轨
```

## 陷阱（范例中踩过并已解决的）

1. **AAC muxing 约 40ms 延迟**：视觉切点整体后移 1 帧（`CUTS` 注释有记录），否则卡点对不上音乐攻击音。
2. **素材必须 `muted`**：实拍素材的环境音与音乐底床冲突。
3. **中文路径**：输出文件名可中文，但命令行参数整体加引号；`staticFile()` 的 src 用英文路径最稳。
4. **帧率不齐**（29.98 vs 30）：OffthreadVideo 逐帧解码不受影响，直接用 `playbackRate` 校正节奏。
5. **don't**：不要在 Remotion 里做复杂逐帧粒子/3D——重计算场景先用 gallery 现成配方组件改造。

## 交付物清单

- `remotion-promo/`（可复渲染的完整工程，含 out/ 成片与静帧预览）
- `video_frames/`、`analysis_contact_sheets/`（看片证据，可追溯每个选段决策）
- `analysis_extracts/`（素材元数据 + 文案底稿）
