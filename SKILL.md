---
name: xhs-image-v5
description: Use when turning a local food, drink, cooking, craft, or tutorial video into a complete Xiaohongshu image-note package with subtitles, spoken transcript, lively copy, keyframes, cover references, one food showcase reference, step folders, exact prompt markdown files, and final generated images saved into 成品. Trigger on 小红书图文, 视频转图文, xhs-image-v5, 封装生成图文教程, or requests to extract video frames and generate cover/showcase/step images from a local video.
---

# XHS Image V5

## Overview

Create a complete 小红书图文教程 package from one local video in the current folder. Execute strictly in sequence: finish, inspect, and verify one stage before starting the next. Do not skip ahead to image generation before subtitles, copy, keyframes, grouping, and prompt markdown are done.

Use the helper for deterministic file work:

```bash
XHS_IMAGE_V5="${CODEX_HOME:-$HOME/.codex}/skills/xhs-image-v5/scripts/xhs_image_v5.py"
python3 "$XHS_IMAGE_V5" --help
```

Use the built-in `image_gen` tool for final image generation. Treat user requests mentioning `image2`, `image2模型`, or `内置图片生成通道` as this built-in image generation path unless they explicitly ask for another tool.

## Output Contract

Create outputs in the source video folder:

- `字幕.md`
- `视频文字稿.md`
- `视频文案.md`
- `关键帧/` containing numbered JPGs, `00_关键帧总览.jpg`, `关键帧说明.md`, and optionally `文案覆盖说明.md`
- `封面/` containing reference image(s) and `封面提示词.md`
- `美食展示/` containing exactly `展示1.jpg` and `美食提示词.md`
- `步骤1/`, `步骤2/`, ... matching the copy step count, each containing reference images and `步骤提示词.md`
- `成品/封面图.png`
- `成品/美食展示图1.png`
- `成品/步骤1.png`, `成品/步骤2.png`, ...

Do not leave final generated images only under `$HOME/.codex/generated_images`; copy them into `成品/`.

## 1. Extract Subtitles

1. Confirm the target video in the current folder. If multiple videos are present and no target is obvious, ask the user.
2. Inspect embedded subtitles with `ffprobe`.
3. If embedded subtitles exist, extract them first.
4. If no embedded subtitles exist, inspect sampled frames for hard subtitles, recipe cards, and explanatory captions. Use OCR or visual inspection as needed.
5. If the user specifically asks for spoken text too, use available local Whisper tooling, but do not treat low-confidence background-music hallucinations as true narration.
6. Save on-screen text and recipe-card content as `字幕.md`.

Gate:

- `字幕.md` exists.
- Recipe cards or important on-screen instructions are included when present.
- Any low-confidence speech/OCR uncertainty is clearly marked rather than silently treated as fact.

## 2. Create Spoken Transcript

Create `视频文字稿.md` from the audio track.

Rules:

- Keep it in Markdown.
- If there is no clear continuous spoken narration, say so clearly and optionally include low-confidence fragments under a separate section.
- Correct obvious recognition errors, but do not invent ingredients or actions.

Gate:

- `视频文字稿.md` exists.
- It either contains the complete spoken process or explicitly states that no clear continuous narration was detected.

## 3. Write Xiaohongshu Copy

Create `视频文案.md` with exactly these sections:

- `## 标题`
- `## 过程文案`
- `## 话题`

Rules:

- Title should reference the video filename.
- Process copy must be for a future image tutorial, not a video analysis.
- Process copy must have at least 3 explicit step paragraphs, such as `第一步，...`, `第二步，...`.
- Process copy must be at least 300 Chinese characters.
- Topics should be about 8 hashtags.
- Do not use phrases such as `视频中`, `可能`, or `某种`.
- Steps must match `字幕.md`, `视频文字稿.md`, and visible video actions.

Gate:

- `视频文案.md` exists.
- It has the three required sections.
- The step count is known; later `步骤N` folders must match it exactly.

## 4. Extract Keyframes

Generate candidate frames and inspect the contact sheet:

```bash
python3 "$XHS_IMAGE_V5" candidates --video "<video>" --interval 0.5 --width 180
```

Create `关键帧抽取计划.tsv` with enough rows to cover every visual claim in `视频文案.md`, plus at least 5 non-process frames:

```tsv
01	00:00.500	非制作_成品预览	成品展示，覆盖标题和高颜值感
02	00:07.000	非制作_配方信息卡	画面配方卡，覆盖材料信息
03	00:10.500	步骤1_食材入碗	覆盖第一步动作
```

Extract frames:

```bash
python3 "$XHS_IMAGE_V5" extract --video "<video>" --plan "关键帧抽取计划.tsv" --output-dir "关键帧"
```

Inspect `关键帧/00_关键帧总览.jpg`. If any sentence or step in `视频文案.md` lacks visual support, add more rows and re-extract.

Gate:

- `关键帧/` contains at least 15 numbered JPGs.
- Non-process frames are no fewer than 5.
- `00_关键帧总览.jpg` and `关键帧说明.md` exist.
- Keyframes cover title/intro visuals, recipe cards, every process step, and final food presentation.

## 5. Build Cover, Food Showcase, And Step Folders

Create `图片分组计划.tsv` from `关键帧/`:

```tsv
cover	01_非制作_成品预览.jpg	封面
showcase	03_非制作_早餐桌展示.jpg	展示1
01	10_步骤1_取食材.jpg	取食材
01	11_步骤1_放入容器.jpg	放入容器
02	16_步骤2_调色.jpg	调色
```

Run:

```bash
python3 "$XHS_IMAGE_V5" stage-images --keyframes-dir "关键帧" --plan "图片分组计划.tsv" --replace
```

Rules:

- Create `封面/` and choose one or more strong cover references.
- Create `美食展示/` and choose exactly 1 non-process food display image. Name it `展示1.jpg`.
- The selected cover image must not be reused as a food showcase image.
- Create exactly one folder for each tutorial step: `步骤1`, `步骤2`, `步骤3`, ...
- Each step folder must contain images from `关键帧/` that fully show that step's process.
- Default maximum: 6 images per step.
- Do not put only one image into a step folder merely to satisfy the folder shape when the step has multiple actions or states.

Gate:

- `封面/` has at least one reference image.
- `美食展示/` has exactly 1 reference image named `展示1.jpg`.
- Every `步骤N/` folder exists and no step has more than 6 images by default.
- The cover reference is not the food showcase reference.

## 6. Write Prompt Markdown

Generate prompt markdown from `视频文案.md`:

```bash
python3 "$XHS_IMAGE_V5" write-prompts --copy "视频文案.md"
```

This creates:

- `封面/封面提示词.md`
- `美食展示/美食提示词.md`
- `步骤N/步骤提示词.md`

Fixed cover opening:

```text
根据参考图生成一张小红书封面，要求高清2k，宽高比为3:4，ins 奶油风，暖调自然光，文字使用日系软萌圆体，细体/常规粗细，奶白色/浅咖色，字体柔和圆润，清晰无锯齿，与暖调画面适配。每段文字的位置和文字大小根据情况调整，表现出层次错落感。如果参考图中有影响展示效果的水印、字幕等内容，去掉原图中影响展示效果的水印、字幕等内容。严格保持参考图中食物的原始颜色、色相、明暗关系和表面质感，不要重新设计食物颜色。允许优化背景、光线和构图，但食物主体颜色必须以参考图为准：奶白色酸奶、橙黄色蛋黄、粉色和黄色点缀、深棕色巧克力勾边都要尽量与原始参考图一致，不要整体改成偏黄、偏粉或偏灰。图中文案参考以下：
```

Fixed food showcase prompt:

```text
根据参考图生成一张小红书爆款美食摄影，要求高清2k，宽高比为3:4，日系治愈风，美食静物摄影，柔和阴影，干净背景，生活感，高颜值甜品，高清摄影，真实食物质感，85mm镜头，浅景深。如果参考图中有影响展示效果的水印、字幕等内容，去掉原图中影响展示效果的水印、字幕等内容。严格保持参考图中食物的原始颜色、色相、明暗关系和表面质感，不要重新设计食物颜色。允许优化背景、光线和构图，但食物主体颜色必须以参考图为准：奶白色酸奶、橙黄色蛋黄、粉色和黄色点缀、深棕色巧克力勾边都要尽量与原始参考图一致，不要整体改成偏黄、偏粉或偏灰。
```

Fixed step opening:

```text
根据参考图生成一张图文教程，要求高清2k，宽高比为3:4，ins 奶油风，暖调自然光，文字使用日系软萌圆体，细体/常规粗细，奶白色/浅咖色，字体柔和圆润，清晰无锯齿，与暖调画面适配。每段文字的位置和文字大小根据情况调整，表现出层次错落感。如果参考图中有影响展示效果的水印、字幕等内容，去掉原图中影响展示效果的水印、字幕等内容。严格保持参考图中食物的原始颜色、色相、明暗关系和表面质感，不要重新设计食物颜色。允许优化背景、光线和构图，但食物主体颜色必须以参考图为准：奶白色酸奶、橙黄色蛋黄、粉色和黄色点缀、深棕色巧克力勾边都要尽量与原始参考图一致，不要整体改成偏黄、偏粉或偏灰。图中文案参考以下：
```

Prompt rules:

- `封面提示词.md` contains only the fixed cover opening plus the title from `视频文案.md`.
- `美食提示词.md` contains only the fixed food showcase prompt.
- Each `步骤N/步骤提示词.md` contains only the fixed step opening plus the corresponding step paragraph.
- Do not include other steps, intro copy, reminders, topics, or unrelated text.

Gate:

- All prompt files exist.
- Each prompt file contains only the corresponding content.

## 7. Generate Final Images

Create `成品/` before generating.

Generate in exact order: `封面` first, then `美食展示图1`, then `步骤1`, `步骤2`, `步骤3`, and so on. Do not batch all generations at once.

For each job:

1. List jobs:

   ```bash
   python3 "$XHS_IMAGE_V5" scan-jobs
   ```

2. Open one or more reference images in the job folder with `view_image`. If there are multiple reference images, inspect enough images to understand the complete visual process.
3. Read that folder's prompt markdown.
4. Call `image_gen` using the prompt markdown content exactly as written. Do not rewrite, summarize, translate, or add constraints.
5. Copy the newest generated image into `成品/`:

   ```bash
   python3 "$XHS_IMAGE_V5" copy-latest --dest "成品/封面图.png" --replace
   python3 "$XHS_IMAGE_V5" copy-latest --dest "成品/美食展示图1.png" --replace
   python3 "$XHS_IMAGE_V5" copy-latest --dest "成品/步骤1.png" --replace
   ```

6. Continue to the next job only after the current image has been saved into `成品/`.
7. After all final images are saved, run optional color unification when the food color drifts across outputs:

   ```bash
   python3 "$XHS_IMAGE_V5" color-match-products --reference "封面/封面.jpg" --strength 0.65
   ```

   This creates `成品/颜色校正前备份/` before modifying product PNGs. Use the clearest original food reference as `--reference`; default is `封面/封面.jpg`.

Gate:

- `成品/封面图.png` exists.
- `成品/美食展示图1.png` exists.
- Every `成品/步骤N.png` exists.
- Every generated image under `成品/` is 3:4.
- File names match the corresponding folder names.

## 8. Final Verification

Run:

```bash
python3 "$XHS_IMAGE_V5" verify
```

If verification fails, fix the failed stage first and rerun verification. Report the final folder paths and counts only after verification passes or after clearly explaining any blocker.
