<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="SCAIL Pose · 从人物动作序列提取并渲染三维姿态"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/154-pose-normalization.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

把 OpenPose 或 ViTPose 的关键点整理为 DWPose 格式，也可使用 NLF 预测姿态。渲染结果用于检查动作，三维姿态可另行导出。

## 使用示例

![加载姿态估计模型 → 输入人物动作序列 → 预测三维姿态 → 渲染并检查动作轨迹](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.5**　·　**6** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-scail-pose-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **NLF Model Loader**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NLF Model Loader](docs-cn/ports-01.md#node-1) | `NLFModelLoader` | 1 / 0 | `NLF_MODEL` |
| [NLF Predict Poses](docs-cn/ports-01.md#node-2) | `NLFPredictPoses` | 2 / 3 | `NLFPRED` · `BBOX` |
| [Convert OpenPose Keypoints to DWPose](docs-cn/ports-01.md#node-3) | `ConvertOpenPoseKeypointsToDWPose` | 2 / 0 | `DWPOSES` |
| [Pose Detection VitPose to DWPose](docs-cn/ports-01.md#node-4) | `PoseDetectionVitPoseToDWPose` | 2 / 0 | `DWPOSES` |
| [Render NLF Poses](docs-cn/ports-01.md#node-5) | `RenderNLFPoses` | 3 / 7 | `IMAGE` · `MASK` |
| [Save NLF Poses as 3D Animation](docs-cn/ports-01.md#node-6) | `SaveNLFPosesAs3D` | 4 / 0 | `STRING` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
