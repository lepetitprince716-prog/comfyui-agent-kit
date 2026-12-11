# ComfyUI agent kit

[English](README.md) · **简体中文**

让任何编程 agent 都能打理 ComfyUI 的技能包，DeepSeek 这类便宜模型也算在内。它们让服务一直能用，按每个模型家族的读法写提示词，检查生成的图，按你的电脑挑能跑的模型。每个技能都带一个脚本，检查由脚本来做，最后给出能照抄运行的下一步命令，agent 只要照着做就行。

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

## 安装

在 Claude Code 里：

```text
/plugin marketplace add lepetitprince716-prog/comfyui-agent-kit
/plugin install comfyui-agent-kit@comfyui-agent-kit
```

Claude Code 也可以换成 DeepSeek 当模型（见 [DeepSeek 的接入说明](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code)）。别的 agent 从一个文件夹里读技能，把四个技能文件夹并排复制进去就行：image-prompt、image-qa 和 model-picker 会读旁边的 comfyui 技能。

```bash
git clone https://github.com/lepetitprince716-prog/comfyui-agent-kit.git
cd comfyui-agent-kit
mkdir -p ~/.agents/skills
cp -R comfyui/skills/comfyui prompt-qa/skills/image-prompt prompt-qa/skills/image-qa \
      hardware/skills/model-picker ~/.agents/skills/
```

用 pi 的话，在克隆下来的文件夹里运行：

```bash
pi --skill comfyui/skills/comfyui --skill prompt-qa/skills/image-prompt \
   --skill prompt-qa/skills/image-qa --skill hardware/skills/model-picker
```

然后直接用大白话提要求，比如「我的 ComfyUI 开在 http://127.0.0.1:8188，看看这个工作流能不能跑」，或者「我是 8G 显卡、16G 内存，想画二次元，下哪个模型好？」。脚本只要 Python 3.10 或更新的版本，别的都不用装。

## 里面有什么

<table>
  <tr><th align="left">文件夹</th><th align="left">做什么</th></tr>
  <tr>
    <td width="120"><a href="comfyui/">comfyui</a></td>
    <td>检查 ComfyUI 服务和工作流，认得 93 种报错和修法，给 71 个模型家族的起步参数，出图、扫参数、重画图的一小块。<br>技能：comfyui。另有一张装下 18 种模型架构积木的 <a href="comfyui/workbench/">workbench 画布</a>，以及让 200 到 500 个节点的大图不卡的 <a href="comfyui/canvas-turbo/">canvas-turbo</a>。</td>
  </tr>
  <tr>
    <td width="120"><a href="prompt-qa/">prompt-qa</a></td>
    <td>按模型家族的读法写提示词，出图前先检查；把成图排进一张审图表，点哪儿就重画哪儿。<br>技能：image-prompt、image-qa。另有做盲选两图对比的 <a href="prompt-qa/visual-2afc-eye/">visual-2afc-eye</a>。</td>
  </tr>
  <tr>
    <td width="120"><a href="hardware/">hardware</a></td>
    <td>按显存和内存说出这台电脑能跑哪些模型，列出每个文件该放的 ComfyUI 文件夹、大小和下载页。<br>技能：model-picker。</td>
  </tr>
</table>

每个技能都有硬规定：用脚本检查，不靠猜；你没挑定之前什么都不下载；图好不好由你来判断。便宜模型可能数错手指，所以 image-qa 把图摆到你面前，只重画你点出来的地方。

## 从哪来

这个技能包就是 [agent-genops](https://github.com/lepetitprince716-prog/agent-genops) 里的 comfyui、prompt-qa、hardware 三个模块，单独发布一份。Issue 和 pull request 请提到那边。agent-genops 另有 lab 模块，放给强模型用的 LoRA 训练和研究技能，以及这一切背后的实战手册。

## 许可

[Apache-2.0](LICENSE)，[`prompt-qa/visual-2afc-eye/`](prompt-qa/visual-2afc-eye/LICENSE) 除外，它是 MIT。
