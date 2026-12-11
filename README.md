<p align="right"><sub><b>English</b> · <a href="README.zh-CN.md">简体中文</a></sub></p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
    <img alt="ComfyUI agent kit" src="assets/wordmark-light.svg" width="275" height="40">
  </picture>
</p>

Agent skills for running ComfyUI with any coding agent, a low-cost model such as DeepSeek included. Each skill's script does the checking and ends in complete next commands, so the agent only has to follow them.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="assets/ask-narrow-dark.svg">
    <source media="(max-width: 700px)" srcset="assets/ask-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/ask-dark.svg">
    <img alt="You ask: My ComfyUI is at http://127.0.0.1:8188. Check that it can run this workflow. Script checks: OK every node type in the workflow is installed. FAIL node #1 CheckpointLoaderSimple.ckpt_name = 'Illustrious-XL-v2.0.safetensors' is not available. Agent follows: NEXT: download Illustrious-XL-v2.0.safetensors (illustrious-xl-v2, 6.9 GB) from https://huggingface.co/OnomaAIResearch/Illustrious-XL-v2.0/blob/main/Illustrious-XL-v2.0.safetensors into ComfyUI/models/checkpoints/, then press R in the ComfyUI page" src="assets/ask-light.svg" width="830">
  </picture>
</p>

## Install in Claude Code

```
/plugin marketplace add lepetitprince716-prog/comfyui-agent-kit
```

```
/plugin install comfyui-agent-kit@comfyui-agent-kit
```

One plugin holds the four skills. The scripts need Python 3.10 or newer and nothing else. Claude Code also runs with DeepSeek as its model ([DeepSeek's guide](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code)).

## Other agents

Other agents load skills from a folder. Copy the four skill folders side by side into it: image-prompt, image-qa and model-picker read the comfyui skill next to them. Codex and Cursor read `~/.agents/skills/`:

```bash
git clone https://github.com/lepetitprince716-prog/comfyui-agent-kit.git
cd comfyui-agent-kit
mkdir -p ~/.agents/skills
cp -R comfyui/skills/comfyui prompt-qa/skills/image-prompt \
      prompt-qa/skills/image-qa hardware/skills/model-picker \
      ~/.agents/skills/
```

<details>
<summary>Skills folders for Claude Code, Codex, Cursor and Grok Build</summary>

<br>

| Agent | Skills folder |
| :--- | :--- |
| Claude Code | `~/.claude/skills/`, or `.claude/skills/` in a project |
| Codex | `~/.agents/skills/`, or `.agents/skills/` in a project |
| Cursor | `~/.cursor/skills/` or `~/.agents/skills/` |
| Grok Build | `~/.grok/skills/`, or `.grok/skills/` in a project |

</details>

With pi, from the clone:

```bash
pi --skill comfyui/skills/comfyui \
   --skill prompt-qa/skills/image-prompt \
   --skill prompt-qa/skills/image-qa \
   --skill hardware/skills/model-picker
```

## Modules

Each skill has hard rules: the agent checks with the scripts instead of guessing, downloads nothing until you pick, and leaves picture judgments to you. Low-cost models can miscount fingers, so image-qa puts the pictures in front of you and repaints only the points you click.

### [comfyui](comfyui/)

Checks a ComfyUI server and its workflows, knows 93 errors and their fixes, gives starting settings for 71 model families, renders, sweeps settings and repaints one part of a picture.

Skill: [comfyui](comfyui/skills/comfyui/). Tools: [workbench](comfyui/workbench/), a canvas with blocks for 18 model architectures, and [canvas-turbo](comfyui/canvas-turbo/), which keeps workflows of 200 to 500 nodes responsive.

### [prompt-qa](prompt-qa/)

Writes prompts in the form each model family reads and checks them before rendering; puts finished pictures on a sheet where you click what to repaint.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="assets/ask-prompt-qa-narrow-dark.svg">
    <source media="(max-width: 700px)" srcset="assets/ask-prompt-qa-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/ask-prompt-qa-dark.svg">
    <img alt="You ask: Check this prompt for Qwen-Image: masterpiece, best quality, 1girl, (red scarf:1.3), standing in the rain, no umbrella. Script checks: WARN this family reads sentences, and the prompt is a tag list: write one to three plain sentences (who, doing what, where, light, style). FAIL weights (red scarf:1.3): ComfyUI turns weight parsing off for this family's text encoder, so brackets and numbers reach the model as text. Say it in words (a large, bright red scarf). Agent follows: NEXT: rewrite the prompt so that no FAIL line is left, then run this command again with the new prompt" src="assets/ask-prompt-qa-light.svg" width="830">
  </picture>
</p>

Skills: [image-prompt](prompt-qa/skills/image-prompt/), [image-qa](prompt-qa/skills/image-qa/). Tool: [visual-2afc-eye](prompt-qa/visual-2afc-eye/), for blind side-by-side comparison.

### [hardware](hardware/)

Names the models that fit a computer's GPU memory and RAM, with each file's ComfyUI folder, size and download page.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="assets/ask-hardware-narrow-dark.svg">
    <source media="(max-width: 700px)" srcset="assets/ask-hardware-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/ask-hardware-dark.svg">
    <img alt="You ask: I have an 8 GB graphics card and 16 GB of RAM. Which model should I download for anime pictures? Script checks: OK anime: Anima Aesthetic 1.1 (4.2 GB on the GPU, 5.6 GB to download); the official aesthetic version of Anima; tags with spaces or sentences, no quality tags. models/diffusion_models/anima-aesthetic-v1.1.safetensors 4.2 GB https://huggingface.co/circlestone-labs/Anima/blob/main/split_files/diffusion_models/anima-aesthetic-v1.1.safetensors. models/text_encoders/qwen_3_06b_base.safetensors 1.2 GB https://huggingface.co/circlestone-labs/Anima/blob/main/split_files/text_encoders/qwen_3_06b_base.safetensors. models/vae/qwen_image_vae.safetensors 0.3 GB https://huggingface.co/circlestone-labs/Anima/blob/main/split_files/vae/qwen_image_vae.safetensors. also fits: WAI-Illustrious v17, Illustrious XL 2.0. Agent follows: NEXT: show the user these picks; download only the build the user chooses, each file from its page into the ComfyUI models subfolder printed beside it" src="assets/ask-hardware-light.svg" width="830">
  </picture>
</p>

Skill: [model-picker](hardware/skills/model-picker/).

## Where it comes from

This kit is the comfyui, prompt-qa and hardware modules of [agent-genops](https://github.com/lepetitprince716-prog/agent-genops), published on their own. Issues and pull requests go there. agent-genops also holds lab, with LoRA training and research skills for strong agents, and the field manual behind all of it.

## License

[Apache-2.0](LICENSE), except [`prompt-qa/visual-2afc-eye/`](prompt-qa/visual-2afc-eye/LICENSE), which is MIT.
