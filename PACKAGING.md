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

## Memory checks in 1.2.1

Based on private Registry 1.2.0 (SHA-256 `2a7ceb0a3e3e82e4f6e30ff6b8969129df36a6a019cbd7b790c9227252284be9`). Sigma schedules, preview drawing and encoding, sampler metadata transfers, and clone/multiply paths check additional memory before allocating. The preview omits a redundant copy and loop that were not used to produce its image. The wrapped model preserves ComfyUI’s own model-loading and OOM handling.

Maintenance repository: https://github.com/allenflux/comfyui-detail-daemon-offline
Upstream repository: https://github.com/Jonseed/ComfyUI-Detail-Daemon

## Memory acceptance

- Workflow checks ran without external network on Linux x86_64, Python 3.12 and PyTorch CPU.
- The real ComfyUI RAM guard accepted a request at its estimated budget and rejected a request one byte above the injected available RAM, before the guarded allocation. The next small workflow succeeded in the same service process.
- Probed guard: Detail Daemon sigma schedule (200 bytes).
- Observed service and container metrics: cgroup_limit=2621440000 bytes, cgroup_peak=530612224 bytes, VmHWM:	  560376 kB, oom_kill_delta=0.
- CUDA budget refusal and CUDA OOM recovery were tested by injection. Physical CUDA peak memory and model-dependent inference were outside this test.
- Representative workflow passed: preview manual sigmas with Pillow.
