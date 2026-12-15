# SCAIL Pose · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [NLF Model Loader](#node-1) | `NLFModelLoader` | 1 / 0 | `NLF_MODEL` |
| [NLF Predict Poses](#node-2) | `NLFPredictPoses` | 2 / 3 | `NLFPRED` · `BBOX` |
| [Convert OpenPose Keypoints to DWPose](#node-3) | `ConvertOpenPoseKeypointsToDWPose` | 2 / 0 | `DWPOSES` |
| [Pose Detection VitPose to DWPose](#node-4) | `PoseDetectionVitPoseToDWPose` | 2 / 0 | `DWPOSES` |
| [Render NLF Poses](#node-5) | `RenderNLFPoses` | 3 / 7 | `IMAGE` · `MASK` |
| [Save NLF Poses as 3D Animation](#node-6) | `SaveNLFPosesAs3D` | 4 / 0 | `STRING` |

<a name="node-1"></a>

### NLF Model Loader

Workflow ID `NLFModelLoader` · Menu `SCAIL-Pose`

![NLF Model Loader · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `nlf_model` | `COMBO` | Dropdown |
| Output 1 | `nlf_model` | `NLF_MODEL` | — |

<a name="node-2"></a>

### NLF Predict Poses

Workflow ID `NLFPredictPoses` · Menu `SCAIL-Pose`

![NLF Predict Poses · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `nlf_model` | `NLF_MODEL` | — |
| Required | `images` | `IMAGE` | Image batch |
| Optional | `per_batch` | `INT` | -1 to 10000 |
| Optional | `num_aug` | `INT` | 1 to 20 |
| Optional | `detector_threshold` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `pose_results` | `NLFPRED` | — |
| Output 2 | `bboxes` | `BBOX` | — |

<a name="node-3"></a>

### Convert OpenPose Keypoints to DWPose

Workflow ID `ConvertOpenPoseKeypointsToDWPose` · Menu `WanAnimatePreprocess`

![Convert OpenPose Keypoints to DWPose · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `keypoints` | `POSE_KEYPOINT` | — |
| Required | `max_people` | `INT` | 1 to 100 |
| Output 1 | `dw_poses` | `DWPOSES` | — |

<a name="node-4"></a>

### Pose Detection VitPose to DWPose

Workflow ID `PoseDetectionVitPoseToDWPose` · Menu `WanAnimatePreprocess`

![Pose Detection VitPose to DWPose · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vitpose_model` | `POSEMODEL` | — |
| Required | `images` | `IMAGE` | Image batch |
| Output 1 | `dw_poses` | `DWPOSES` | — |

<a name="node-5"></a>

### Render NLF Poses

Workflow ID `RenderNLFPoses` · Menu `WanVideoWrapper`

![Render NLF Poses · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `nlf_poses` | `NLFPRED` | — |
| Required | `width` | `INT` | Integer |
| Required | `height` | `INT` | Integer |
| Optional | `dw_poses` | `DWPOSES` | — |
| Optional | `ref_dw_pose` | `DWPOSES` | — |
| Optional | `draw_face` | `BOOLEAN` | Boolean |
| Optional | `draw_hands` | `BOOLEAN` | Boolean |
| Optional | `render_device` | `COMBO` | Dropdown |
| Optional | `scale_hands` | `BOOLEAN` | Boolean |
| Optional | `render_backend` | `COMBO` | Dropdown |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `mask` | `MASK` | Mask |

<a name="node-6"></a>

### Save NLF Poses as 3D Animation

Workflow ID `SaveNLFPosesAs3D` · Menu `WanVideoWrapper`

![Save NLF Poses as 3D Animation · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `nlf_poses` | `NLFPRED` | — |
| Required | `filename_prefix` | `STRING` | Text |
| Required | `fps` | `FLOAT` | 1.0 to 300.0 |
| Required | `cylinder_radius` | `FLOAT` | Float |
| Output 1 | `output_path` | `STRING` | Text |

This node can serve as a workflow output.

[Node index](nodes.md)
