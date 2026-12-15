# SCAIL Pose

[简体中文](readme.md) · English

## About

Convert OpenPose or ViTPose keypoints to DWPose, or estimate 3D poses with NLF for rendering and export.

**Features**

- Convert OpenPose and ViTPose keypoints to DWPose
- Retrieve bounding boxes alongside 3D pose estimates
- Toggle face and hand details independently when rendering

<a name="catalog"></a>

[Browse all 6 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Estimate and preview 3D body poses</summary>

1. Load the pose estimation model.
2. Connect a human motion sequence.
3. Estimate the 3D poses.
4. Render and inspect the motion.

Nodes · [NLF Model Loader](docs-en/ports-01.md#node-1) · [NLF Predict Poses](docs-en/ports-01.md#node-2) · [Render NLF Poses](docs-en/ports-01.md#node-5)

![Estimate and preview 3D body poses (Chinese diagram)](docs-cn/art/workflow.svg)

![NLF Model Loader wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Normalize pose coordinates</summary>

The OpenPose point `(12, 32)` on a `96 × 64` canvas is normalized to DWPose coordinates for one person.

Example node · [Convert OpenPose Keypoints to DWPose](docs-en/ports-01.md#node-3)

![Normalize pose coordinates](docs-cn/art/node-003.svg)

</details>

## ComfyUI workflow

[Normalize pose coordinates · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/154-pose-normalization.json)

The preview should contain `0.125`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-scail-pose-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `NLF Predict Poses`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](readme.md#original)
