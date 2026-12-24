# ComfyUI workbench

One ComfyUI canvas for 18 model families, with optional steps that repair faces and hands, upscale, adjust colour and make a video.

![The whole canvas](dist/omni_ubisoft_workbench_root.svg)

## Use it

1. Install the 15 node packs listed in [`dist/custom_nodes_manifest.json`](dist/custom_nodes_manifest.json) with ComfyUI-Manager and restart ComfyUI.
2. Drag [`dist/omni_ubisoft_workbench.ui.json`](dist/omni_ubisoft_workbench.ui.json) into ComfyUI.
3. On the left, in **ENGINE RADIO SWITCH**, turn on one model. The other 17 turn off, so their missing files cause no errors. `E01` is on at first.
4. Choose your model file on that model's block. Double-click the block to choose the other files it loads, such as the text encoder and VAE.
5. Write your prompt on the left and run.
6. For more, turn on steps in **UBISOFT STATION MATRIX**.

## Models

| Block | Model |
| :--- | :--- |
| `E01` | SDXL, Illustrious, iLustMix |
| `E02` | NoobAI and Illustrious v-prediction |
| `E03` | Pony V6 XL; adds its score tags to your prompt |
| `E04` | Anima 2.9B, 3.8B |
| `E05` | SD 1.5, with optional LCM |
| `E06` | Flux.1 Dev, Schnell |
| `E07` | Flux.1 Kontext, for editing a picture |
| `E08` | Flux.2 Klein, Dev |
| `E09` | Flux.3 |
| `E10` | Chroma |
| `E11` | MOSS-Image, with an optional 8-step LoRA |
| `E12` | Qwen-Image 2.1 |
| `E13` | Krea 2 |
| `E14` | MiniMax-H3 |
| `E15` | SD 3.5 Large, Medium |
| `E16` | HiDream-I1, O1 |
| `E17` | Lumina 2, Z-Image |
| `E18` | 14 less common families: set `type` on the block to `omnigen2`, `hunyuan_image`, `longcat_image`, `ovis`, `pixeldit`, `ideogram4`, `boogu`, `joyimage`, `mage`, `fibo2`, `pan2`, `pixart`, `cosmos` or `stable_cascade` |

## Optional steps

`S01` to `S06` are off when you open the canvas.

| Step | What it does |
| :--- | :--- |
| `S01` | Captions a picture, fills in wildcards, adds LoRA trigger words, expands a short prompt |
| `S02` | Loads a reference picture: `E07` edits it, `E01` can follow its lines, pose or depth |
| `S03` | Fixes faces, eyes, hands and feet |
| `S04` | Upscales |
| `S05` | Adjusts colour, adds film grain, cuts out the background |
| `S06` | Turns the picture into a short video with Wan 2.2 or LTX-V 2, saved as separate frames |
| `S07` | Frees GPU memory before `S05` and `S06`; on by default |

A few parts also have to be turned on inside their block (double-click it): captioning and prompt expansion in `S01`, ControlNet and IPAdapter in `E01`, feet in `S03` and the cutout in `S05`.

If the canvas is slow, add [canvas-turbo](../canvas-turbo/).

## Rebuild and check

From the repository root:

```bash
python3 comfyui/workbench/build_workbench.py
python3 comfyui/workbench/validate_workbench.py
python3 comfyui/workbench/render_preview.py
python3 -B -m unittest discover -s comfyui/workbench/tests
```
