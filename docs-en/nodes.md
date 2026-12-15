# SCAIL Pose · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### SCAIL-Pose

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [NLF Model Loader](ports-01.md#node-1) | `NLFModelLoader` | 1 / 0 | `NLF_MODEL` |
| [NLF Predict Poses](ports-01.md#node-2) | `NLFPredictPoses` | 2 / 3 | `NLFPRED` · `BBOX` |

<a name="group-2"></a>

### WanAnimatePreprocess

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Convert OpenPose Keypoints to DWPose](ports-01.md#node-3) | `ConvertOpenPoseKeypointsToDWPose` | 2 / 0 | `DWPOSES` |
| [Pose Detection VitPose to DWPose](ports-01.md#node-4) | `PoseDetectionVitPoseToDWPose` | 2 / 0 | `DWPOSES` |

<a name="group-3"></a>

### WanVideoWrapper

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Render NLF Poses](ports-01.md#node-5) | `RenderNLFPoses` | 3 / 7 | `IMAGE` · `MASK` |
| [Save NLF Poses as 3D Animation](ports-01.md#node-6) | `SaveNLFPosesAs3D` | 4 / 0 | `STRING` |
