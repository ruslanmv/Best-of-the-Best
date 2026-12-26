---
title: "mmrotate for rotation angle estimation in computer vision"
date: 2026-12-26T09:00:00+00:00
last_modified_at: 2026-12-26T09:00:00+00:00
topic_kind: "tutorial"
topic_id: "mmrotate"
topic_version: 1
categories:
  - Engineering
  - AI
tags:
  - mmrotate
  - computer-vision
  - rotation-angle
  - object-detection
excerpt: "explore mmrorate, a robust library for weakly-supervised rotation angle estimation. learn how to use it for object detection, image classification, and data augmentation. get started with comprehensive documentation and examples."
header:
  overlay_image: /assets/images/2026-12-26-tutorial-mmrotate/header-ai-abstract.jpg
  overlay_filter: 0.5
  teaser: /assets/images/2026-12-26-tutorial-mmrotate/teaser-ai.jpg
toc: true
toc_label: "Table of Contents"
toc_sticky: true
author: "Ruslanmv"
sidebar:
  nav: "blog"
---

## Introduction

MMRotate is a robust library developed for weakly-supervised rotation angle estimation and learning in computer vision tasks. It supports a variety of datasets and models, making it a versatile tool for researchers and practitioners. MMRotate is crucial for improving the accuracy and efficiency of rotation angle estimation in real-world applications, such as object detection and image classification.

By the end of this article, readers will gain a comprehensive understanding of MMRotate, including its key features, how to install and use it, and practical examples of its application.

## Overview

MMRotate 3.0.0 is a cutting-edge library designed for weakly-supervised rotation angle estimation and learning. It offers extensive documentation and examples, ensuring that users can quickly get started with their projects. The library supports various datasets and models, making it a versatile tool for object detection, image classification, and data augmentation.

### Key Features
- **Weakly-supervised rotation angle estimation**: MMRotate provides robust methods for estimating rotation angles in a weakly-supervised manner.
- **Support for various datasets and models**: The library is compatible with a wide range of datasets and models, making it adaptable to different research and practical needs.
- **Extensive documentation and examples**: MMRotate comes with comprehensive documentation and examples, ensuring users can easily understand and utilize the library.

### Use Cases
- **Object detection**: MMRotate can be used to improve the accuracy of object detection tasks by estimating the rotation angles of objects.
- **Image classification**: The library can enhance image classification tasks by providing more accurate information about the orientation of objects in images.
- **Data augmentation**: MMRotate supports data augmentation techniques, which can be used to enhance the robustness and generalizability of machine learning models.

## Getting Started

To install MMRotate, you can use pip:

```bash
pip install mmrotate
```

Let's walk through a quick example to demonstrate how to train a model using MMRotate.

### Quick Example

```python
from mmrotate.apis import train_detector
from mmrotate.models import RRPN

# Define the configuration file
cfg = './configs/rrpn/rrpn_r50_fpn_1x_coco.py'

# Initialize the model
model = RRPN()

# Train the model
train_detector(model, cfg)
```

This example demonstrates how to train an RRPN model using the specified configuration file. The `train_detector` function is used to initiate the training process, and the `RRPN` class initializes the model.

## Core Concepts

### Main Functionality
MMRotate focuses on weakly-supervised rotation angle estimation and learning. The library employs learning-based methods to predict rotation angles accurately. This is particularly useful in scenarios where only limited or no ground truth rotation information is available.

### API Overview
MMRotate provides several APIs to facilitate the training and evaluation of models. Here are the key functions:
- `train_detector()`: Trains the model using the given configuration.
- `RRPN()`: Initializes the RRPN model.

### Example Usage
Let's walk through the example again to ensure clarity:

```python
from mmrotate.apis import train_detector
from mmrotate.models import RRPN

# Define the configuration file
cfg = './configs/rrpn/rrpn_r50_fpn_1x_coco.py'

# Initialize the model
model = RRPN()

# Train the model
train_detector(model, cfg)
```

This code snippet demonstrates how to train a RRPN model using the specified configuration file.

## Practical Examples

### Example 1: Weakly-supervised Rotation Angle Estimation

```python
from mmrotate.apis import train_detector
from mmrotate.models import RRPN

# Define the configuration file
cfg = './configs/rrpn/rrpn_r50_fpn_1x_coco.py'

# Initialize the model
model = RRPN()

# Train the model
train_detector(model, cfg)
```

### Example 2: Object Detection with Rotated RetinaNet

```python
from mmdet.models import build_detector
from mmdet.datasets import build_dataset
from mmdet.apis import train_detector

# Define the dataset
dataset = build_dataset(dict(
    type='CocoDataset',
    ann_file='path/to/annotations.json',
    img_prefix='path/to/images/',
    pipeline=[
        dict(type='LoadImageFromFile'),
        dict(type='LoadAnnotations', with_bbox=True),
        dict(type='Resize', img_scale=(1333, 800), keep_ratio=True),
        dict(type='RandomFlip', flip_ratio=0.5),
        dict(type='Normalize', mean=[0, 0, 0], std=[255, 255, 255], to_rgb=True),
        dict(type='Pad', size_divisor=32),
        dict(type='DefaultFormatBundle'),
        dict(type='Collect', keys=['img', 'gt_bboxes', 'gt_labels'])
    ]
))

# Define the model
model = build_detector(
    dict(
        type='RotatedRetinaNet',
        backbone=dict(
            type='ResNet',
            depth=50,
            num_stages=4,
            out_indices=(0, 1, 2, 3),
            frozen_stages=1,
            norm_cfg=dict(type='BN', requires_grad=True),
            norm_eval=True,
            style='pytorch',
            init_cfg=dict(type='Pretrained', prefix='backbone.', checkpoint='path/to/resnet50.pth')
        ),
        neck=dict(
            type='FPN',
            in_channels=[256, 512, 1024, 2048],
            out_channels=256,
            start_level=1,
            add_extra_convs='on_input',
            num_outs=5
        ),
        bbox_head=dict(
            type='RotatedRetinaHead',
            num_classes=8,
            in_channels=256,
            stacked_convs=4,
            feat_channels=256,
            anchor_generator=dict(
                type='RotatedAnchorGenerator',
                scales=[4],
                ratios=[1.0],
                strides=[8, 16, 32, 64, 128]
            ),
            bbox_coder=dict(
                type='DeltaXYWHAOBBoxCoder',
                target_means=[.0, .0, .0, .0, .0],
                target_stds=[1.0, 1.0, 1.0, 1.0, 1.0]
            ),
            loss_cls=dict(
                type='FocalLoss',
                use_sigmoid=True,
                gamma=2.0,
                alpha=0.25,
                loss_weight=1.0
            ),
            loss_bbox=dict(type='SmoothL1Loss', beta=1.0, loss_weight=1.0)
        )
    ),
    train_cfg=dict(
        assigner=dict(
            type='MaxIoUAssigner',
            pos_iou_thr=0.5,
            neg_iou_thr=0.4,
            min_pos_iou=0,
            ignore_iof_thr=-1
        ),
        allowed_border=-1,
        pos_weight=-1,
        debug=False
    ),
    test_cfg=dict(
        nms_pre=2000,
        min_bbox_size=0,
        score_thr=0.05,
        nms=dict(type='nms_rotated', iou_threshold=0.1),
        max_per_img=2000
    )
)

# Train the model
train_detector(model, dataset)
```

This example demonstrates how to train a Rotated RetinaNet model using the specified dataset and configuration.

---

<small>Powered by Jekyll & Minimal Mistakes.</small>
