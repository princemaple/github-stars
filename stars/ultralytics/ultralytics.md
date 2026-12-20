---
project: ultralytics
stars: 64383
description: Ultralytics YOLO27, YOLO26, YOLO11, YOLOv8 — object detection, instance segmentation, semantic segmentation, image classification, pose estimation, object tracking
url: https://github.com/ultralytics/ultralytics
---

中文 | 한국어 | 日本語 | Русский | Deutsch | Français | Español | Português | Italiano | Türkçe | Tiếng Việt | العربية  

  

  

  

Ultralytics creates cutting-edge, state-of-the-art (SOTA) YOLO models built on years of foundational research in computer vision and AI. Constantly updated for performance and flexibility, our models are **fast**, **accurate**, and **easy to use**. They excel at object detection, instance segmentation, semantic segmentation, depth estimation, image classification, pose estimation, and oriented object detection tasks, and can track detected objects across video frames.

Find detailed documentation in the Ultralytics Docs. Get support via GitHub Issues. Join discussions on Discord, Reddit, and the Ultralytics Community Forums!

Request an Enterprise License for commercial use at Ultralytics Licensing.

📄 Documentation
----------------

See below for quickstart installation and usage examples. For comprehensive guidance on training, validation, prediction, and deployment, refer to our full Ultralytics Docs.

Install

Install the `ultralytics` package, including all requirements, in a **Python>=3.8** environment with **PyTorch>=1.8**.

pip install ultralytics

For alternative installation methods, including Conda, Docker, and building from source via Git, please consult the Quickstart Guide.

Usage

### CLI

You can use Ultralytics YOLO directly from the Command Line Interface (CLI) with the `yolo` command:

# Predict using a pretrained YOLO model (e.g., YOLO26n) on an image
yolo predict model=yolo26n.pt source='https://ultralytics.com/images/bus.jpg'

The `yolo` command supports various tasks and modes, accepting additional arguments like `imgsz=640`. Explore the YOLO CLI Docs for more examples.

### Python

Ultralytics YOLO can also be integrated directly into your Python projects. It accepts the same configuration arguments as the CLI:

from ultralytics import YOLO

\# Load a pretrained YOLO26n model
model \= YOLO("yolo26n.pt")

\# Train the model on the COCO8 dataset for 100 epochs
train\_results \= model.train(
    data\="coco8.yaml",  \# Path to dataset configuration file
    epochs\=100,  \# Number of training epochs
    imgsz\=640,  \# Image size for training
    device\="cpu",  \# Device to run on (e.g., 'cpu', 0, \[0,1,2,3\])
)

\# Evaluate the model's performance on the validation set
metrics \= model.val()

\# Perform object detection on an image
results \= model("path/to/image.jpg")  \# Predict on an image
results\[0\].show()  \# Display results

\# Export the model to ONNX format for deployment
path \= model.export(format\="onnx")  \# Returns the path to the exported model

Discover more examples in the YOLO Python Docs.

✨ Models
--------

> **YOLO27 — Coming Soon:** Preview the upcoming family, currently undergoing final R&D. Models are not yet available, and no launch date is set.

Ultralytics supports a wide range of YOLO models, from early versions like YOLOv3 to the latest YOLO26. The tables below showcase YOLO26 models for every supported task: Detection and Segmentation models are pretrained on COCO, Semantic Segmentation models on Cityscapes, Depth Estimation models on a broad multi-dataset mix (evaluated on NYU Depth V2), Classification models on ImageNet, Pose Estimation models on COCO-Pose, and OBB models on DOTAv1. Tracking mode is compatible with Detection, Segmentation, Pose, and OBB models. The listed pretrained models download automatically from the latest Ultralytics release on first use.

  
  

Latency is the average time per image. The ± value shows how much it varies between runs (one standard deviation, 1σ). We timed single images after warmup on 8 EPYC 9655 cores (ONNX Runtime 1.32 FP32) and an RTX PRO 6000 (TensorRT 11.5 FP16), excluding preprocessing and external postprocessing such as NMS.

Detection (COCO)

Explore the Detection Docs for usage examples. These models are trained on the COCO dataset, featuring 80 object classes.

Model

size  
(pixels)

mAPval50-95

mAPval50-95  
(e2e)

CPU latency  
(ms)

GPU latency  
(ms)

params  
(M)

FLOPs  
(B)

YOLO26n

640

40.9

40.1

5.49 ± 0.03

0.447 ± 0.001

2.4

5.5

YOLO26s

640

48.6

47.8

15.83 ± 0.06

0.592 ± 0.001

9.5

20.9

YOLO26m

640

53.1

52.5

47.82 ± 0.11

0.924 ± 0.009

20.4

68.4

YOLO26l

640

55.0

54.4

59.54 ± 0.17

1.251 ± 0.012

24.8

86.8

YOLO26x

640

57.5

56.9

125.82 ± 0.19

1.859 ± 0.022

55.7

194.4

-   **mAPval** values refer to single-model single-scale performance on the COCO val2017 dataset. See YOLO Performance Metrics for details.  
    Reproduce with `yolo detect val data=coco.yaml device=0`. Add `nms=False` to reproduce the e2e column.

Segmentation (COCO)

Refer to the Segmentation Docs for usage examples. These models are trained on COCO-Seg, including 80 classes.

Model

size  
(pixels)

mAPbox50-95

mAPmask50-95

CPU latency  
(ms)

GPU latency  
(ms)

params  
(M)

FLOPs  
(B)

YOLO26n-seg

640

40.6

34.3

8.92 ± 0.24

0.506 ± 0.001

2.7

9.3

YOLO26s-seg

640

48.2

40.4

26.06 ± 0.16

0.669 ± 0.001

10.4

34.5

YOLO26m-seg

640

53.1

44.3

81.33 ± 0.10

1.170 ± 0.023

23.6

121.7

YOLO26l-seg

640

55.2

45.9

92.02 ± 0.36

1.511 ± 0.014

28.0

140.1

YOLO26x-seg

640

57.2

47.3

197.15 ± 0.39

2.274 ± 0.030

62.8

314.0

-   **mAPval** values are for single-model single-scale on the COCO val2017 dataset. See YOLO Performance Metrics for details.  
    Reproduce with `yolo segment val data=coco.yaml device=0`

Semantic Segmentation (Cityscapes)

See the Semantic Segmentation Docs for usage examples. These models are trained on Cityscapes, including 19 classes.

Model

size  
(pixels)

mIoUval

CPU latency  
(ms)

GPU latency  
(ms)

params  
(M)

FLOPs  
(B)

YOLO26n-sem

1024 × 2048

78.3

52.33 ± 0.13

0.672 ± 0.006

1.6

23.8

YOLO26s-sem

1024 × 2048

80.8

112.10 ± 0.16

1.041 ± 0.014

6.5

91.0

YOLO26m-sem

1024 × 2048

82.0

267.82 ± 0.61

1.929 ± 0.020

14.3

305.5

YOLO26l-sem

1024 × 2048

82.9

332.82 ± 0.60

2.567 ± 0.003

17.8

388.2

YOLO26x-sem

1024 × 2048

83.6

695.97 ± 1.52

5.004 ± 0.073

40.1

866.9

-   **mIoUval** values are for single-model single-scale on the Cityscapes validation set.  
    Reproduce with `yolo semantic val data=cityscapes.yaml device=0 imgsz=2048`

Depth Estimation (NYU Depth V2)

See the Depth Estimation Docs for usage examples. These models are pretrained on a broad multi-dataset mix and evaluated on the NYU Depth V2 Eigen test split, predicting per-pixel depth in meters.

Model

size  
(pixels)

δNYU1

abs\_relNYU

rmseNYU

CPU latency  
(ms)

GPU latency  
(ms)

params  
(M)

FLOPs  
(B)

YOLO26n-depth

768

0.882

0.109

0.414

31.70 ± 0.07

0.589 ± 0.001

6.3

46.9

YOLO26s-depth

768

0.896

0.104

0.399

45.31 ± 1.42

0.713 ± 0.001

13.2

68.0

YOLO26m-depth

768

0.921

0.089

0.364

91.81 ± 0.14

0.987 ± 0.001

23.3

130.4

YOLO26l-depth

768

0.930

0.083

0.351

107.12 ± 0.29

1.348 ± 0.019

27.7

157.0

YOLO26x-depth

768

0.933

0.080

0.344

199.62 ± 0.88

2.165 ± 0.003

57.0

301.7

-   **δNYU1** is the fraction of pixels where the predicted depth is within a factor of 1.25 of the ground truth, on the NYU Depth V2 Eigen test split (654 images) with multi-scale + horizontal-flip TTA and log-least-squares alignment.
    
-   Single-scale accuracy without TTA is reproducible with `yolo depth val model=yolo26n-depth.pt data=nyu-depth.yaml imgsz=768 device=0` (substitute `model=` for each size), which uses median (scale-only) alignment and scores lower: δ1 0.783 (n), 0.793 (s), 0.840 (m), 0.853 (l), 0.860 (x).
    
-   **abs\_rel** is the mean absolute relative error between predicted and ground-truth depth values.
    
-   **rmse** is the root mean squared error in meters.
    
-   **params** and **FLOPs** are measured at 768×768, the training resolution of the released weights.
    

Classification (ImageNet)

Consult the Classification Docs for usage examples. These models are trained on ImageNet, covering 1000 classes.

Model

size  
(pixels)

acc  
top1

acc  
top5

CPU latency  
(ms)

GPU latency  
(ms)

params  
(M)

FLOPs  
(B) at 224

YOLO26n-cls

224

71.4

90.1

0.53 ± 0.01

0.166 ± 0.000

2.8

0.4

YOLO26s-cls

224

76.0

92.9

1.21 ± 0.05

0.197 ± 0.001

6.7

1.5

YOLO26m-cls

224

78.1

94.2

3.15 ± 0.01

0.265 ± 0.000

11.6

4.8

YOLO26l-cls

224

79.0

94.6

4.46 ± 0.13

0.400 ± 0.001

14.1

6.0

YOLO26x-cls

224

79.9

95.0

9.52 ± 0.02

0.504 ± 0.001

29.6

13.5

-   **acc** values represent model accuracy on the ImageNet dataset validation set.  
    Reproduce with `yolo classify val data=path/to/ImageNet device=0`

Pose (COCO)

See the Pose Estimation Docs for usage examples. These models are trained on COCO-Pose, focusing on the 'person' class.

Model

size  
(pixels)

mAPpose50-95

mAPpose50

CPU latency  
(ms)

GPU latency  
(ms)

params  
(M)

FLOPs  
(B)

YOLO26n-pose

640

56.9

83.1

7.16 ± 0.23

0.448 ± 0.001

2.9

7.6

YOLO26s-pose

640

62.9

86.7

17.67 ± 0.11

0.591 ± 0.004

10.4

24.1

YOLO26m-pose

640

68.8

89.6

48.92 ± 1.66

0.964 ± 0.007

21.5

73.3

YOLO26l-pose

640

70.3

90.6

61.87 ± 0.16

1.298 ± 0.002

25.9

91.7

YOLO26x-pose

640

71.7

91.0

129.20 ± 0.75

1.926 ± 0.015

57.6

202.3

-   **mAPval** values are for single-model single-scale on the COCO Keypoints val2017 dataset. See YOLO Performance Metrics for details.  
    Reproduce with `yolo pose val data=coco-pose.yaml device=0`

Oriented Bounding Boxes (DOTAv1)

Check the OBB Docs for usage examples. These models are trained on DOTAv1, including 15 classes.

Model

size  
(pixels)

mAPval50-95

mAPval50

CPU latency  
(ms)

GPU latency  
(ms)

params  
(M)

FLOPs  
(B)

YOLO26n-obb

1024

34.6

57.2

14.58 ± 0.03

0.549 ± 0.003

2.4

14.8

YOLO26s-obb

1024

38.3

61.5

50.11 ± 0.15

0.884 ± 0.009

9.8

56.7

YOLO26m-obb

1024

40.8

65.1

141.56 ± 0.25

1.498 ± 0.002

21.2

184.9

YOLO26l-obb

1024

41.4

65.3

172.68 ± 0.21

2.014 ± 0.029

25.6

232.4

YOLO26x-obb

1024

42.7

67.2

370.94 ± 0.96

3.397 ± 0.003

57.6

520.1

-   **mAP** uses the 458 original DOTAv1 validation images at a single scale of 1024 px with default NMS. These scores are not directly comparable to multiscale test results.

🧩 Integrations
---------------

Track training metrics and compare runs with Ultralytics Platform or Weights & Biases. See all integrations for dataset labeling with Roboflow and deployment with Intel OpenVINO.

🤝 Contribute
-------------

We thrive on community collaboration! Ultralytics YOLO wouldn't be the SOTA framework it is without contributions from developers like you. Please see our Contributing Guide to get started. We also welcome your feedback—share your experience by completing our Survey. A huge **Thank You** 🙏 to everyone who contributes!

We look forward to your contributions to help make the Ultralytics ecosystem even better!

📜 License
----------

Ultralytics offers two licensing options to suit different needs:

-   **AGPL-3.0 License**: This OSI-approved open-source license is perfect for students, researchers, and enthusiasts. It encourages open collaboration and knowledge sharing. See the LICENSE file for full details.
-   **Ultralytics Enterprise License**: For development and production use, this license enables seamless integration of Ultralytics software and AI models into business products and services, including internal tools, automated workflows, and production deployments, bypassing the open-source requirements of AGPL-3.0. To get started, please contact us via Ultralytics Licensing.

📞 Contact
----------

For bug reports and feature requests related to Ultralytics software, please visit GitHub Issues. For questions, discussions, and community support, join our active communities on Discord, Reddit, and the Ultralytics Community Forums. We're here to help with all things Ultralytics!
