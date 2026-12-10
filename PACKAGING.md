# Private Registry packaging

This package is based on ComfyUI-Detail-Daemon 1.2.0 by Jonseed.
The upstream [source](https://github.com/Jonseed/ComfyUI-Detail-Daemon)
and [MIT license](LICENSE) are retained. The official
[source artifact](https://cdn.comfy.org/jonseed/comfyui-detail-daemon/1.2.0/node.zip)
has SHA-256 `cf8c5c73cfc491e7a705b107f178ae8e8f7675e7b638fdc940f22a9def6772a7`.

The private package ID is `comfyui-detail-daemon-offline` and publisher is
`thirdparty`. The schedule PNG preview is drawn with Pillow instead of
Matplotlib. Labels, scale and 600×400 output dimensions are retained.
Sampler behavior, schedules, node IDs, inputs, outputs and web assets are
unchanged. Runtime dependencies are the host's ComfyUI, Python, PyTorch,
NumPy and Pillow.

Exact upstream Git commit: [3394e44afea04ed0188fb37b21f0d9952469766b](https://github.com/Jonseed/ComfyUI-Detail-Daemon/commit/3394e44afea04ed0188fb37b21f0d9952469766b). The official source ZIP files match this commit's Git blobs.

## Offline acceptance

- Platform: Linux x86_64 (Ubuntu 24.04), 3.12.3 (main, Nov 25 2026, 18:13:16) [GCC 13.3.0] 2.14.1+cpu glibc 2.39.
- Manager 4.6 and comfy-cli 1.29.0 rejected an incorrect ZIP digest and installed the validated artifact without pip, uv or node install hooks. The tool and application Python distributions were unchanged.
- ComfyUI registered the expected node IDs with external networking disabled.
- Representative workflow passed: preview manual sigmas with Pillow.
