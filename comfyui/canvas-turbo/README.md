# ComfyUI Canvas Turbo

Keeps the ComfyUI canvas responsive when a workflow has 200 to 500 nodes. It works with the classic canvas and with Nodes 2.0.

## What it does

- When you zoom out, it draws links as straight lines and leaves out shadows. Further out, it also hides text boxes and sliders.
- The browser skips nodes that are off screen (Nodes 2.0 only).
- It keeps up to 4 preview pictures in browser memory, those on screen first. The others load again when you scroll back to them.
- A small panel in the corner shows the frame rate. **Audit** lists what slows the open workflow down, **Purge UI** clears previews that are off screen, and **Flush VRAM** also unloads models from the GPU.

It adds two nodes under `CanvasTurbo/Performance`:

- **VRAM Checkpoint Gate** frees GPU memory when the workflow reaches it.
- **Lazy Branch Switch** picks one of up to 8 inputs. The branches you did not pick do not run.

## Install

Copy this folder to `ComfyUI/custom_nodes/ComfyUI-Canvas-Turbo` and restart ComfyUI. It needs no extra Python packages.

To turn it off, untick **Enable Canvas Turbo Anti-Lag Engine** in ComfyUI's settings. Each part has its own switch there.

## Tests

Run these in this folder with Node.js and Python 3. ComfyUI is not needed.

```bash
node --test tests/test_canvas_turbo_core.mjs
python3 -B -m unittest discover -s tests -v
node tests/benchmark_400_nodes.mjs
```

The benchmark uses a [made-up workflow of 400 nodes](tests/fixtures/flat_400_nodes.json). It times how long finding the off-screen nodes takes, not the frame rate in a browser.
