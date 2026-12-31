# Computer Vision and Object Detection

## Define the vision task

Distinguish:
- Image classification: one or more labels for an image.
- Object detection: class labels and bounding boxes.
- Semantic segmentation: class per pixel.
- Instance segmentation: separate masks for individual objects.
- Tracking: consistent identities across video frames.
- Pose estimation: keypoints or articulated structure.

Specify camera, lens, resolution, frame rate, exposure, lighting, distance, viewpoint, motion blur, occlusion, and environmental variation. Define the target classes and annotation conventions precisely.

## Dataset and annotation

Review class definitions, bounding-box conventions, truncated objects, difficult/occluded examples, empty images, duplicates, and annotation consistency. Split by source video, scene, camera, site, or capture session when nearby frames would otherwise leak across sets. Include realistic negative examples and rare but important conditions.

Apply augmentations only to training data and verify that geometric transforms preserve labels. Avoid augmentations that create unrealistic deployment samples or alter class meaning.

## Detection evaluation

Use metrics appropriate to the task and specify the exact evaluation settings:
- Precision and recall at a stated confidence threshold.
- Intersection over Union (IoU) threshold(s).
- Average Precision (AP) and mean Average Precision (mAP), including the IoU range and class aggregation convention.
- Per-class metrics and confusion analysis.
- Inference latency, throughput, memory, and power on the target hardware.

A single mAP value is incomplete without dataset, split, class list, image size, confidence/IoU settings, and evaluation implementation. Examine missed detections, false detections, poor localization, duplicate boxes, and performance by lighting, distance, scale, and occlusion.

## YOLO-family workflow

YOLO refers to multiple model families, repositories, package releases, and export pipelines. Before giving commands or code, identify the exact implementation and version. Verify:
- Official repository or package and release documentation.
- Model architecture/variant and pretrained weight source.
- License and usage restrictions for code and weights.
- Dataset format, class-index mapping, and preprocessing.
- Training, validation, inference, and export interfaces.
- Supported runtime, precision, operators, and target hardware.

Do not reuse a command from one YOLO implementation as if it were valid for another. Do not infer model quality from parameter count or model size alone.

## Video inference

Measure end-to-end frame processing, not just neural-network execution. Include decoding, resizing, preprocessing, inference, postprocessing, tracking, rendering, and transport. Define frame dropping, buffering, timestamp handling, and behavior when the model cannot keep up with the camera.

For tracking, evaluate identity switches, track fragmentation, and persistence behavior in addition to per-frame detection scores.

## Deployment parity

Compare training and production preprocessing: color order, resize/letterbox behavior, normalization, channel layout, quantization, and class ordering. Evaluate exported artifacts on representative target inputs and inspect numerical differences. A successful export or runtime load is not proof of equivalent accuracy or real-time performance.

## Camera and privacy

Avoid collecting identifiable imagery beyond the stated purpose. Establish retention, access, signage/notice, and deletion policies where applicable. Consider privacy-preserving processing, on-device inference, and limiting stored frames. Do not claim that face or identity analysis is harmless simply because it is automated.
