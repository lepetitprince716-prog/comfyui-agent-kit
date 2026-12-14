<p align="right"><sub><a href="README.md">English</a> · <b>简体中文</b></sub></p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
    <img alt="ComfyUI agent kit" src="assets/wordmark-light.svg" width="275" height="40">
  </picture>
</p>

一组让编程 agent 打理 ComfyUI 的技能（skill），DeepSeek 这类 Flash 性价比模型也能用。每个技能都带一个脚本，检查由脚本来做，最后给出能照抄运行的下一步命令，agent 照着做就行。

<p>
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="assets/ask-zh-narrow-dark.svg">
    <source media="(max-width: 700px)" srcset="assets/ask-zh-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/ask-zh-dark.svg">
    <img alt="你说：我的 ComfyUI 开在 http://127.0.0.1:8188，看看这个工作流能不能跑。脚本检查：OK every node type in the workflow is installed。FAIL node #1 CheckpointLoaderSimple.ckpt_name = 'Illustrious-XL-v2.0.safetensors' is not available。agent 照做：NEXT: download Illustrious-XL-v2.0.safetensors (illustrious-xl-v2, 6.9 GB) from https://huggingface.co/OnomaAIResearch/Illustrious-XL-v2.0/blob/main/Illustrious-XL-v2.0.safetensors into ComfyUI/models/checkpoints/, then press R in the ComfyUI page" src="assets/ask-zh-light.svg" width="830">
  </picture>
</p>

## 安装

先装好 Git 和 Python 3.10 或更新版本。

1. 装技能。用 Codex、Cursor、Grok Build 或 pi 的，在终端里运行：

   ```bash
   git clone https://github.com/lepetitprince716-prog/comfyui-agent-kit.git
   cd comfyui-agent-kit
   mkdir -p ~/.agents/skills
   cp -R comfyui/skills/comfyui prompt-qa/skills/image-prompt \
         prompt-qa/skills/image-qa hardware/skills/model-picker \
         ~/.agents/skills/
   ```

   用 Claude Code 的，在 Claude Code 里先后输入这两行：

   ```
   /plugin marketplace add lepetitprince716-prog/comfyui-agent-kit
   ```

   ```
   /plugin install comfyui-agent-kit@comfyui-agent-kit
   ```

2. 重开 agent，把你的情况告诉它：
   - 没用过 ComfyUI：「我没装过 ComfyUI，显卡 8GB，内存 16GB，帮我装好，出第一张图。」它会先看你的电脑能跑什么，再一步步带你装、下模型。
   - 已经在用：「这个工作流报错了，帮我看看。」再把报错贴给它。

   能自己查的它会自己查；装东西、下载、批量出图、改你的文件之前，都会先问你。

别的 agent 也一样，把这四个文件夹放进它读技能的文件夹就行。想让 Claude Code 用 DeepSeek 当模型，看 [DeepSeek 的接入说明](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code)。

## 模块

每个技能都有硬规定：用脚本检查，不靠猜；你选定之前什么都不下载；图好不好由你来判断。Flash 性价比模型可能数错手指，所以 image-qa 把图摆到你面前，只重画你点出来的地方。

### [comfyui](comfyui/)

检查 ComfyUI 服务和工作流，收录 93 种报错及修法，给出 71 个模型家族的起步参数；能出图、扫参数，也能只重画图上的一小块。

技能：[comfyui](comfyui/skills/comfyui/)。工具：[workbench](comfyui/workbench/)，一张画布装下 18 种模型架构；[canvas-turbo](comfyui/canvas-turbo/)，让 200 到 500 个节点的大工作流不卡。

### [prompt-qa](prompt-qa/)

按各模型家族能读懂的写法写提示词，出图前先检查；把成图排到一张审图页上，点哪儿就重画哪儿。

<p>
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="assets/ask-prompt-qa-zh-narrow-dark.svg">
    <source media="(max-width: 700px)" srcset="assets/ask-prompt-qa-zh-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/ask-prompt-qa-zh-dark.svg">
    <img alt="你说：帮我检查这段 Qwen-Image 提示词：masterpiece, best quality, 1girl, (red scarf:1.3), standing in the rain, no umbrella。脚本检查：WARN this family reads sentences, and the prompt is a tag list: write one to three plain sentences (who, doing what, where, light, style)。FAIL weights (red scarf:1.3): ComfyUI turns weight parsing off for this family's text encoder, so brackets and numbers reach the model as text. Say it in words (a large, bright red scarf)。agent 照做：NEXT: rewrite the prompt so that no FAIL line is left, then run this command again with the new prompt" src="assets/ask-prompt-qa-zh-light.svg" width="830">
  </picture>
</p>

技能：[image-prompt](prompt-qa/skills/image-prompt/)、[image-qa](prompt-qa/skills/image-qa/)。工具：做盲选两图对比的 [visual-2afc-eye](prompt-qa/visual-2afc-eye/)。

### [hardware](hardware/)

按显存和内存说出这台电脑能跑哪些模型，列出每个文件该放的 ComfyUI 文件夹、大小和下载页。

<p>
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="assets/ask-hardware-zh-narrow-dark.svg">
    <source media="(max-width: 700px)" srcset="assets/ask-hardware-zh-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/ask-hardware-zh-dark.svg">
    <img alt="你说：我显卡 8G、内存 16G，想画二次元，下哪个模型好？脚本检查：OK anime: Anima Aesthetic 1.1 (4.2 GB on the GPU, 5.6 GB to download); the official aesthetic version of Anima; tags with spaces or sentences, no quality tags。models/diffusion_models/anima-aesthetic-v1.1.safetensors 4.2 GB https://huggingface.co/circlestone-labs/Anima/blob/main/split_files/diffusion_models/anima-aesthetic-v1.1.safetensors。models/text_encoders/qwen_3_06b_base.safetensors 1.2 GB https://huggingface.co/circlestone-labs/Anima/blob/main/split_files/text_encoders/qwen_3_06b_base.safetensors。models/vae/qwen_image_vae.safetensors 0.3 GB https://huggingface.co/circlestone-labs/Anima/blob/main/split_files/vae/qwen_image_vae.safetensors。also fits: WAI-Illustrious v17, Illustrious XL 2.0。agent 照做：NEXT: show the user these picks; download only the build the user chooses, each file from its page into the ComfyUI models subfolder printed beside it" src="assets/ask-hardware-zh-light.svg" width="830">
  </picture>
</p>

技能：[model-picker](hardware/skills/model-picker/)。

## 从哪来

这个技能包就是 [agent-genops](https://github.com/lepetitprince716-prog/agent-genops) 里的 comfyui、prompt-qa、hardware 三个模块，单独发布一份。Issue 和 pull request 请提到那边。agent-genops 另有 lab 模块，放给强模型用的 LoRA 训练和研究技能，以及这一切背后的实战手册。

## 许可

[Apache-2.0](LICENSE)，[`prompt-qa/visual-2afc-eye/`](prompt-qa/visual-2afc-eye/LICENSE) 除外，它是 MIT。
