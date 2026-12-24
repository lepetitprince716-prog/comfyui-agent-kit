# ComfyUI 工作台

一张 ComfyUI 画布，装下 18 个模型家族，还能按需打开修脸修手、放大、调色和生成视频。

![整张画布](dist/omni_ubisoft_workbench_root.svg)

## 怎么用

1. 用 ComfyUI-Manager 装好 [`dist/custom_nodes_manifest.json`](dist/custom_nodes_manifest.json) 里列的 15 个节点包，重启 ComfyUI。
2. 把 [`dist/omni_ubisoft_workbench.ui.json`](dist/omni_ubisoft_workbench.ui.json) 拖进 ComfyUI。
3. 在左边的 **ENGINE RADIO SWITCH** 里打开一个模型，另外 17 个会关掉，缺它们的文件也不报错。刚打开画布时开着的是 `E01`。
4. 在这个模型的方块上选你的模型文件。文本编码器、VAE 等其他文件，双击方块进去选。
5. 在左边写好提示词，运行。
6. 还想做别的，在 **UBISOFT STATION MATRIX** 里打开对应的步骤。

## 模型

| 方块 | 模型 |
| :--- | :--- |
| `E01` | SDXL、Illustrious、iLustMix |
| `E02` | NoobAI 和 Illustrious 的 v-prediction 版 |
| `E03` | Pony V6 XL，会自动在提示词里加上 score 标签 |
| `E04` | Anima 2.9B、3.8B |
| `E05` | SD 1.5，可选 LCM |
| `E06` | Flux.1 Dev、Schnell |
| `E07` | Flux.1 Kontext，用来改图 |
| `E08` | Flux.2 Klein、Dev |
| `E09` | Flux.3 |
| `E10` | Chroma |
| `E11` | MOSS-Image，可选 8 步 LoRA |
| `E12` | Qwen-Image 2.1 |
| `E13` | Krea 2 |
| `E14` | MiniMax-H3 |
| `E15` | SD 3.5 Large、Medium |
| `E16` | HiDream-I1、O1 |
| `E17` | Lumina 2、Z-Image |
| `E18` | 14 个较少见的家族，在方块上把 `type` 设成 `omnigen2`、`hunyuan_image`、`longcat_image`、`ovis`、`pixeldit`、`ideogram4`、`boogu`、`joyimage`、`mage`、`fibo2`、`pan2`、`pixart`、`cosmos` 或 `stable_cascade` |

## 可选步骤

刚打开画布时，`S01` 到 `S06` 都是关着的。

| 步骤 | 做什么 |
| :--- | :--- |
| `S01` | 从图片反推提示词、填通配符、加 LoRA 触发词、扩写短提示词 |
| `S02` | 载入参考图：`E07` 拿它来改，`E01` 可以照着它的线条、姿势或深度画 |
| `S03` | 修脸、眼睛、手和脚 |
| `S04` | 放大 |
| `S05` | 调色、加胶片颗粒、抠掉背景 |
| `S06` | 用 Wan 2.2 或 LTX-V 2 把图变成短视频，逐帧存成图片 |
| `S07` | 在 `S05` 和 `S06` 之前释放显存，默认打开 |

有几项还要双击方块，在里面打开才会用上：`S01` 的反推和扩写、`E01` 的 ControlNet 和 IPAdapter、`S03` 的脚、`S05` 的抠图。

画布卡的话，再装上 [canvas-turbo](../canvas-turbo/)。

## 重新生成和检查

在仓库根目录运行：

```bash
python3 comfyui/workbench/build_workbench.py
python3 comfyui/workbench/validate_workbench.py
python3 comfyui/workbench/render_preview.py
python3 -B -m unittest discover -s comfyui/workbench/tests
```
