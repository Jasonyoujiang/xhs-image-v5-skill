# xhs-image-v5-skill

Codex skill for turning a local food, drink, cooking, craft, or tutorial video into a complete Xiaohongshu image-note package.

## What It Does

- Extracts subtitles and spoken transcript from a local video.
- Writes Xiaohongshu tutorial copy.
- Extracts and groups keyframes.
- Creates cover, food showcase, and step prompt markdown files.
- Guides final image generation with Codex built-in image generation.
- Verifies the final package structure and generated image outputs.

## Files

- `SKILL.md` - Main Codex skill instructions.
- `agents/openai.yaml` - Skill display metadata.
- `scripts/xhs_image_v5.py` - Deterministic helper CLI for frame extraction, grouping, prompt writing, output copying, resizing, color matching, and verification.

## Usage

Install or copy this folder into your Codex skills directory, then restart Codex.

Example prompt:

```text
用 xhs-image-v5 将当前文件夹中的视频生成小红书图文教程素材和成品图。
```

The helper script can also be inspected directly:

```bash
python3 scripts/xhs_image_v5.py --help
```
