# ComfyUI-SCAIL-Pose · 接线图册

[返回节点索引](../readme.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NLF Model Loader](#node-1) | `NLFModelLoader` | 1 / 0 | `NLF_MODEL` |
| [NLF Predict Poses](#node-2) | `NLFPredictPoses` | 2 / 3 | `NLFPRED` · `BBOX` |
| [Convert OpenPose Keypoints to DWPose](#node-3) | `ConvertOpenPoseKeypointsToDWPose` | 2 / 0 | `DWPOSES` |
| [Pose Detection VitPose to DWPose](#node-4) | `PoseDetectionVitPoseToDWPose` | 2 / 0 | `DWPOSES` |
| [Render NLF Poses](#node-5) | `RenderNLFPoses` | 3 / 7 | `IMAGE` · `MASK` |
| [Save NLF Poses as 3D Animation](#node-6) | `SaveNLFPosesAs3D` | 4 / 0 | `STRING` |

<a name="node-1"></a>

### NLF Model Loader

工作流标识 `NLFModelLoader`　·　菜单 `SCAIL-Pose`

```mermaid
flowchart LR
    N["NLF Model Loader"]
    A["nlf_model · COMBO"] -->|必填| N
    N -->|输出| Z["nlf_model · NLF_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `nlf_model` | `COMBO` | 下拉选项 |
| 输出 1 | `nlf_model` | `NLF_MODEL` | — |

<a name="node-2"></a>

### NLF Predict Poses

工作流标识 `NLFPredictPoses`　·　菜单 `SCAIL-Pose`

```mermaid
flowchart LR
    N["NLF Predict Poses"]
    A["nlf_model · NLF_MODEL<br/>images · IMAGE"] -->|必填| N
    B["per_batch · INT<br/>num_aug · INT<br/>detector_threshold · FLOAT"] -->|可选| N
    N -->|输出| Z["pose_results · NLFPRED<br/>bboxes · BBOX"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `nlf_model` | `NLF_MODEL` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `per_batch` | `INT` | -1 ～ 10000 |
| 可选 | `num_aug` | `INT` | 1 ～ 20 |
| 可选 | `detector_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `pose_results` | `NLFPRED` | — |
| 输出 2 | `bboxes` | `BBOX` | — |

<a name="node-3"></a>

### Convert OpenPose Keypoints to DWPose

工作流标识 `ConvertOpenPoseKeypointsToDWPose`　·　菜单 `WanAnimatePreprocess`

```mermaid
flowchart LR
    N["Convert OpenPose Keypoints to DWPose"]
    A["keypoints · POSE_KEYPOINT<br/>max_people · INT"] -->|必填| N
    N -->|输出| Z["dw_poses · DWPOSES"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `keypoints` | `POSE_KEYPOINT` | — |
| 必填 | `max_people` | `INT` | 1 ～ 100 |
| 输出 1 | `dw_poses` | `DWPOSES` | — |

<a name="node-4"></a>

### Pose Detection VitPose to DWPose

工作流标识 `PoseDetectionVitPoseToDWPose`　·　菜单 `WanAnimatePreprocess`

```mermaid
flowchart LR
    N["Pose Detection VitPose to DWPose"]
    A["vitpose_model · POSEMODEL<br/>images · IMAGE"] -->|必填| N
    N -->|输出| Z["dw_poses · DWPOSES"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vitpose_model` | `POSEMODEL` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 输出 1 | `dw_poses` | `DWPOSES` | — |

<a name="node-5"></a>

### Render NLF Poses

工作流标识 `RenderNLFPoses`　·　菜单 `WanVideoWrapper`

```mermaid
flowchart LR
    N["Render NLF Poses"]
    A["nlf_poses · NLFPRED<br/>width · INT<br/>height · INT"] -->|必填| N
    B["dw_poses · DWPOSES<br/>ref_dw_pose · DWPOSES<br/>draw_face · BOOLEAN<br/>draw_hands · BOOLEAN<br/>另有 3 项"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `nlf_poses` | `NLFPRED` | — |
| 必填 | `width` | `INT` | 整数 |
| 必填 | `height` | `INT` | 整数 |
| 可选 | `dw_poses` | `DWPOSES` | — |
| 可选 | `ref_dw_pose` | `DWPOSES` | — |
| 可选 | `draw_face` | `BOOLEAN` | 布尔值 |
| 可选 | `draw_hands` | `BOOLEAN` | 布尔值 |
| 可选 | `render_device` | `COMBO` | 下拉选项 |
| 可选 | `scale_hands` | `BOOLEAN` | 布尔值 |
| 可选 | `render_backend` | `COMBO` | 下拉选项 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `mask` | `MASK` | 遮罩 |

<a name="node-6"></a>

### Save NLF Poses as 3D Animation

工作流标识 `SaveNLFPosesAs3D`　·　菜单 `WanVideoWrapper`

```mermaid
flowchart LR
    N["Save NLF Poses as 3D Animation"]
    A["nlf_poses · NLFPRED<br/>filename_prefix · STRING<br/>fps · FLOAT<br/>cylinder_radius · FLOAT"] -->|必填| N
    N -->|输出| Z["output_path · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `nlf_poses` | `NLFPRED` | — |
| 必填 | `filename_prefix` | `STRING` | 文本 |
| 必填 | `fps` | `FLOAT` | 1.0 ～ 300.0 |
| 必填 | `cylinder_radius` | `FLOAT` | 浮点数 |
| 输出 1 | `output_path` | `STRING` | 文本 |

可作为工作流执行终点。

[返回节点索引](../readme.md#catalog)
