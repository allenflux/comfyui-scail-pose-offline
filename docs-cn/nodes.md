# SCAIL Pose · 节点索引

[返回项目首页](../readme.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### SCAIL-Pose

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NLF Model Loader](ports-01.md#node-1) | `NLFModelLoader` | 1 / 0 | `NLF_MODEL` |
| [NLF Predict Poses](ports-01.md#node-2) | `NLFPredictPoses` | 2 / 3 | `NLFPRED` · `BBOX` |

<a name="group-2"></a>

### WanAnimatePreprocess

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Convert OpenPose Keypoints to DWPose](ports-01.md#node-3) | `ConvertOpenPoseKeypointsToDWPose` | 2 / 0 | `DWPOSES` |
| [Pose Detection VitPose to DWPose](ports-01.md#node-4) | `PoseDetectionVitPoseToDWPose` | 2 / 0 | `DWPOSES` |

<a name="group-3"></a>

### WanVideoWrapper

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Render NLF Poses](ports-01.md#node-5) | `RenderNLFPoses` | 3 / 7 | `IMAGE` · `MASK` |
| [Save NLF Poses as 3D Animation](ports-01.md#node-6) | `SaveNLFPosesAs3D` | 4 / 0 | `STRING` |
