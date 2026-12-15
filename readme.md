# SCAIL Pose

简体中文 · [English](README.en.md)

## 简介

把 OpenPose 或 ViTPose 的关键点整理为 DWPose 格式，也可使用 NLF 预测姿态。

**主要功能**

- 支持将 OpenPose 和 ViTPose 关键点转为 DWPose 格式
- 三维姿态预测同时返回人物边界框
- 渲染时可分别控制面部和手部细节

<a name="catalog"></a>

[查看全部 6 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>预测并预览三维人体姿态</summary>

从人物动作序列估计三维姿态，先渲染关键点检查运动轨迹，再导出姿态数据。已有二维关键点时，也能转换为下游所需的姿态格式。

相关节点　[NLF Model Loader](docs-cn/ports-01.md#node-1) · [NLF Predict Poses](docs-cn/ports-01.md#node-2) · [Render NLF Poses](docs-cn/ports-01.md#node-5)

![预测并预览三维人体姿态](docs-cn/art/workflow.svg)

![NLF Model Loader 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>归一化姿态坐标</summary>

将 `96 × 64` 画布上单人的 OpenPose 关键点 `(12, 32)` 转为 DWPose 归一化坐标。

示例节点　[Convert OpenPose Keypoints to DWPose](docs-cn/ports-01.md#node-3)

![归一化姿态坐标](docs-cn/art/node-003.svg)

</details>

## ComfyUI 工作流

[归一化姿态坐标 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/154-pose-normalization.json)

预览文本应包含 `0.125`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-scail-pose-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `NLF Predict Poses`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-scail-pose-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-SCAIL-Pose](https://github.com/kijai/ComfyUI-SCAIL-Pose.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
