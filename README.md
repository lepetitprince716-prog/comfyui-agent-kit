# ComfyUI agent kit

**English** · [简体中文](README.zh-CN.md)

Agent skills for running ComfyUI with any coding agent, a low-cost model such as DeepSeek included.
They keep the server working, write each prompt the way its model family reads it, check the finished
pictures and pick the models your computer can run. Each skill comes with a script that does the
checking and ends in complete next commands, so the agent only has to follow them.

```text
$ python3 comfy.py --url http://127.0.0.1:8188 doctor --workflow illustrious.json
== comfy.py doctor
OK   ComfyUI 0.45.0 at http://127.0.0.1:8188
     python 3.12.4, pytorch 2.9.0+cu128, os posix
     system RAM 32.0 GB total, 20.0 GB free
     launch flags: --lowvram
     device cuda:0 NVIDIA GeForce RTX 4060 Ti (cuda): VRAM 16.0 GB total, 15.0 GB free
OK   queue idle
OK   15 node types loaded
     models visible: 2 checkpoints, 1 diffusion models, 0 VAEs, 0 text encoders, 1 LoRAs
OK   every node type in the workflow is installed
FAIL node #1 CheckpointLoaderSimple.ckpt_name = 'Illustrious-XL-v2.0.safetensors' is not available
NEXT: download Illustrious-XL-v2.0.safetensors (illustrious-xl-v2, 6.9 GB) from https://huggingface.co/OnomaAIResearch/Illustrious-XL-v2.0/blob/main/Illustrious-XL-v2.0.safetensors into ComfyUI/models/checkpoints/, then press R in the ComfyUI page
```

## Install

In Claude Code:

```text
/plugin marketplace add lepetitprince716-prog/comfyui-agent-kit
/plugin install comfyui-agent-kit@comfyui-agent-kit
```

Claude Code also runs with DeepSeek as its model ([DeepSeek's guide](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code)).
Other agents load skills from a folder. Copy the four skill folders side by side into it: image-prompt,
image-qa and model-picker read the comfyui skill next to them.

```bash
git clone https://github.com/lepetitprince716-prog/comfyui-agent-kit.git
cd comfyui-agent-kit
mkdir -p ~/.agents/skills
cp -R comfyui/skills/comfyui prompt-qa/skills/image-prompt prompt-qa/skills/image-qa \
      hardware/skills/model-picker ~/.agents/skills/
```

With pi, from the clone:

```bash
pi --skill comfyui/skills/comfyui --skill prompt-qa/skills/image-prompt \
   --skill prompt-qa/skills/image-qa --skill hardware/skills/model-picker
```

Then ask in plain words: "My ComfyUI is at http://127.0.0.1:8188. Check that it can run this
workflow." or "I have an 8 GB graphics card and 16 GB of RAM. Which model should I download for anime
pictures?" The scripts need Python 3.10 or newer and nothing else.

## What is inside

<table>
  <tr><th align="left">Folder</th><th align="left">What it does</th></tr>
  <tr>
    <td width="120"><a href="comfyui/">comfyui</a></td>
    <td>Checks a ComfyUI server and its workflows, knows 93 errors and their fixes, gives starting settings for 71 model families, renders, sweeps settings and repaints one part of a picture.<br>Skill: comfyui. Also a <a href="comfyui/workbench/">workbench canvas</a> with blocks for 18 model architectures and <a href="comfyui/canvas-turbo/">canvas-turbo</a>, which keeps graphs of 200 to 500 nodes responsive.</td>
  </tr>
  <tr>
    <td width="120"><a href="prompt-qa/">prompt-qa</a></td>
    <td>Writes prompts in the form each model family reads and checks them before rendering; puts finished pictures on a sheet where you click what to repaint.<br>Skills: image-prompt, image-qa. Also <a href="prompt-qa/visual-2afc-eye/">visual-2afc-eye</a> for blind side-by-side comparison.</td>
  </tr>
  <tr>
    <td width="120"><a href="hardware/">hardware</a></td>
    <td>Names the models that fit a computer's GPU memory and RAM, with each file's ComfyUI folder, size and download page.<br>Skill: model-picker.</td>
  </tr>
</table>

Each skill has hard rules: the agent checks with the scripts instead of guessing, downloads nothing
until you pick, and leaves picture judgments to you. Low-cost models can miscount fingers, so image-qa puts
the pictures in front of you and repaints only the points you click.

## Where it comes from

This kit is the comfyui, prompt-qa and hardware modules of
[agent-genops](https://github.com/lepetitprince716-prog/agent-genops), published on their own.
Issues and pull requests go there. agent-genops also holds lab, with LoRA training and research
skills for strong agents, and the field manual behind all of it.

## License

[Apache-2.0](LICENSE), except [`prompt-qa/visual-2afc-eye/`](prompt-qa/visual-2afc-eye/LICENSE), which is MIT.
