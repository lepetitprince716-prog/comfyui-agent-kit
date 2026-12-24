# ComfyUI Canvas Turbo

工作流有 200 到 500 个节点时，让 ComfyUI 画布不卡。经典画布和 Nodes 2.0 都能用。

## 它做什么

- 缩小画布时，连线改画直线，不画阴影；再缩小，文本框和滑条也不显示。
- 浏览器跳过屏幕外的节点（仅 Nodes 2.0）。
- 浏览器内存里最多留 4 张预览图，优先留屏幕里的；其余的滚动回去时会重新载入。
- 右下角的小面板显示帧率。**Audit** 列出当前工作流里拖慢画布的东西，**Purge UI** 清掉屏幕外的预览图，**Flush VRAM** 还会把模型从显存里卸掉。

另外多两个节点，在 `CanvasTurbo/Performance` 下：

- **VRAM Checkpoint Gate**：工作流跑到这里时释放显存。
- **Lazy Branch Switch**：最多 8 路输入选一路，没选的分支不会运行。

## 安装

把这个文件夹复制到 `ComfyUI/custom_nodes/ComfyUI-Canvas-Turbo`，重启 ComfyUI。不需要另装 Python 包。

想关掉它，在 ComfyUI 设置里取消勾选 **Enable Canvas Turbo Anti-Lag Engine**。每一项功能在那里也有单独的开关。

## 测试

在这个文件夹里用 Node.js 和 Python 3 运行，不需要 ComfyUI。

```bash
node --test tests/test_canvas_turbo_core.mjs
python3 -B -m unittest discover -s tests -v
node tests/benchmark_400_nodes.mjs
```

压测用的是一个[虚构的 400 节点工作流](tests/fixtures/flat_400_nodes.json)，测的是找出屏幕外节点要花多久，不是浏览器里的帧率。
