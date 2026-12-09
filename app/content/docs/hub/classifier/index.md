---
title: "Classifier"
description: "How the optional Hub classifier detects, tracks and labels objects in recordings, which models it runs, and how its open-source licenses apply."
lead: "An optional, standalone service that detects and tracks objects in every recording, and the licenses that come with it."
date: 2026-12-09T00:00:00+00:00
lastmod: 2026-12-09T00:00:00+00:00
draft: false
images: []
tags: [Classifier, Pipeline, Machine learning, Licensing]
menu:
  hub:
    parent: "hub"
weight: 304.2
toc: true
connects:
  - page: /docs/vault/accounts#hub-pipeline
    title: Hub pipeline toggle
    why: The classifier downloads each recording it analyses from Vault.
---

The **classifier** is the service that finds objects in your recordings. For every recording that reaches the [Hub pipeline](/docs/hub/pipeline/), it detects objects such as people, vehicles and animals, follows each one through the video, and returns what it found. Hub stores that result and uses it to search and filter recordings, trigger [notifications](/docs/hub/notifications/), draw [markers](/docs/hub/markers/) and start [workflows](/docs/hub/workflows/).

The classifier is an **optional, standalone** service. It runs as its own process next to Hub and only talks to the rest of the platform through the message broker. You can run Hub without it, replace it, or run other models next to it.

It is open source: [github.com/uug-ai/hub-pipeline-classifier](https://github.com/uug-ai/hub-pipeline-classifier).

## How it works

1. The [analyser](/docs/hub/pipeline/#analyser) publishes a `classify` message for a new recording on `kcloud-classify-queue.fifo`.
2. The classifier picks up the message and downloads the recording from [Vault](/docs/vault/).
3. It decodes the video and samples frames at `CLASSIFICATION_FPS` (2 frames per second by default).
4. An object-detection model finds the objects in each sampled frame. The model runs either inside the classifier (`local`) or on a shared [NVIDIA Triton](https://github.com/triton-inference-server/server) inference server (`triton`).
5. A tracker (ByteTrack by default, or BoT-SORT) links the detections across frames, so the same person or car keeps one ID through the recording.
6. Filters drop noise: objects seen too few times (`MIN_DETECTIONS`), objects that did not move enough (`MIN_DISTANCE`, `MIN_STATIC_DISTANCE`), and classes you did not ask for (`ALLOWED_CLASSIFICATIONS`).
7. Optionally, it computes the main colours of each object (`FIND_DOMINANT_COLORS`).
8. It sends a `classify` result back over the broker. The analyser stores the classifications and object tracks with the recording.

The classifier has no database access and no direct connection to other Hub services. Everything goes through the broker, which is why it can be scaled, restarted or swapped without touching the rest of Hub.

### What it returns

For each tracked object the result contains the class (for example `person` or `car`), the frames it appears in, its trajectory, whether it was static or moving, and, when enabled, its colours. By default the classifier reports these COCO classes: person, bicycle, car, motorcycle, bus, truck, bird, cat, dog, backpack, handbag and suitcase.

## Models

The classifier is not tied to one model. On Triton it runs **any object-detection model that follows its model contract**, whatever family it comes from. Choose the model with `TRITON_MODEL_URL` (Triton) or `MODEL_NAME` (local inference), and give its class names with `TRITON_DATA_CONFIG`, so custom-trained models with your own classes work too.

### Model contract

A Triton model works with the classifier when it has:

| | Contract |
|---|---|
| **Input** | One image tensor `[batch, 3, height, width]`, RGB, either FP32 scaled to 0..1 or `UINT8` with raw 0..255 values. The classifier letterboxes each frame to `INFERENCE_IMAGE_SIZE`. |
| **Output, end-to-end** (recommended) | `[batch, N, 6]`: one row per detection with `x1, y1, x2, y2` (input-image pixels), `score`, `class`. Non-maximum suppression happens inside the model. |
| **Output, raw** | `[batch, 4 + classes, anchors]`: box centre and size plus one score per class. The classifier runs non-maximum suppression. |

Any detector you can export to ONNX or TensorRT with one of these outputs fits: for example [YOLOX](https://github.com/Megvii-BaseDetection/YOLOX) or [RT-DETR](https://github.com/lyuwenyu/RT-DETR) (both Apache-2.0) with an end-to-end head, or your own model. An `UINT8` input makes requests four times smaller, which matters when workers reach Triton over the network.

Local inference (`INFERENCE_BACKEND=local`) runs Ultralytics models only.

### Model families

| Family | Contract | Status |
|---|---|---|
| [Ultralytics](https://github.com/ultralytics/ultralytics) YOLO26 (`yolo26`, `yolo26_u8`) | end-to-end | Default, tested in production |
| Ultralytics YOLOv8 / YOLO11 (detect or `-seg`) | raw | Tested; segmentation models give cleaner object colours |
| Other detectors (YOLOX, RT-DETR, your own) | end-to-end or raw, once exported | Supported through the contract; validate on your footage |

The Triton model repository and export scripts for the default models are open source in [github.com/uug-ai/triton](https://github.com/uug-ai/triton). Each model keeps its own license; see [Licensing](#licensing).

### Models outside the classifier

Hub itself is model-agnostic, and the classifier is one producer of detections, not the only one. A model that does not fit the contract, or that needs its own pre- or post-processing (pose, segmentation masks, number plates, …), can run as a separate service:

- as a [workflow stage](/docs/hub/workflows/stages/) that returns a [detection block](/docs/hub/workflows/ingest/blocks/detection/), or
- as a custom pipeline service on its own queue (see [Pipeline](/docs/hub/pipeline/)).

Hub stores those detections the same way and uses them for search, alerts and workflows.

> [!NOTE]
> The model and the classifier are licensed separately. Running an Apache-2.0 model such as YOLOX on the classifier avoids the AGPL-3.0 for the model weights, but the classifier itself stays AGPL-3.0, because it uses the Ultralytics library for pre-processing and tracking. To avoid the AGPL-3.0 entirely, run the model as a separate service.

## Licensing

The classifier and the YOLO models it runs are licensed separately from the rest of Hub.

| Component | License | Part of the Hub product? |
|---|---|---|
| Hub core (API, frontend, pipeline services, Helm chart) | Covered by your Hub license | Yes |
| [`hub-pipeline-classifier`](https://github.com/uug-ai/hub-pipeline-classifier) | [AGPL-3.0-only](https://github.com/uug-ai/hub-pipeline-classifier/blob/main/LICENSE) | No, optional add-on |
| [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) library and YOLOv8/YOLO11/YOLO26 weights | AGPL-3.0 (Ultralytics) | No, used by the classifier |
| [`triton`](https://github.com/uug-ai/triton) model bundle and export scripts | AGPL-3.0-only | No, optional add-on |
| [`triton` Go client](https://github.com/uug-ai/triton/tree/main/clients/go) | MIT | No |
| Other models (YOLOX, RT-DETR, your own), on the classifier or as a separate service | their own license | No |

**No Ultralytics code or YOLO weights are part of Hub core.** They are only present where the classifier (and the YOLO models in the Triton bundle) are deployed. Hub core communicates with the classifier through the message broker only, as separate programs; the AGPL-3.0 applies to the classifier, not to the services it talks to.

### Using Hub as a service

If you use Hub in the cloud, there is nothing you need to do. Object detection runs on the classifier behind the scenes. The AGPL-3.0 places obligations on whoever modifies or distributes the software, not on you as a user, and your recordings and results remain yours. The source code of the classifier we run is public at the links above.

### Running Hub yourself

The classifier is **not** included in the Hub Helm chart or covered by your Hub license. If you want object detection on your own installation, you deploy it yourself from the public image:

- **Unmodified image.** Every release is published at `ghcr.io/uug-ai/hub-pipeline-classifier:<tag>` and built from the matching public git tag. Running it unmodified means running exactly that published AGPL-3.0 source, and configuring it with environment variables is not a modification. You keep the license notices in the image (`LICENSE` and `NOTICE`); there is nothing else to publish.
- **Modified image.** If you change the code, or build your own image on top of ours, and let users interact with it over a network, the AGPL-3.0 requires you to offer them the source of your version.
- **Your own software.** Talk to the classifier over the broker, as Hub does. Importing its code, or the Ultralytics library, into your own closed software makes that software subject to the AGPL-3.0.
- **No AGPL at all.** Leave the classifier out, run another detector as a separate service (see [Models outside the classifier](#models-outside-the-classifier)), or obtain an [Ultralytics Enterprise License](https://www.ultralytics.com/license).

#### Verify that you run the published image

Release images are signed with [Sigstore cosign](https://docs.sigstore.dev/). Pin the image by digest and verify the signature to show that it is the unmodified published build:

```bash
cosign verify \
  --certificate-identity-regexp '^https://github\.com/uug-ai/workflows/\.github/workflows/release-create\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository uug-ai/hub-pipeline-classifier \
  ghcr.io/uug-ai/hub-pipeline-classifier@sha256:<digest>
```

The signature certificate also records the exact source commit. The classifier prints its license and source location when it starts.

> [!NOTE]
> The classifier and the Triton bundle are provided under their open-source licenses, "as is" and without warranty. Support or other commitments for them only apply when agreed separately in writing. This page explains how the licenses apply to Hub; it is not legal advice.

## Configuration

The most important settings, all environment variables on the classifier container. The full list is in the [repository README](https://github.com/uug-ai/hub-pipeline-classifier#readme), and [`k8s-deployment.yaml`](https://github.com/uug-ai/hub-pipeline-classifier/blob/main/k8s-deployment.yaml) is a Kubernetes example.

| Variable | Default | Purpose |
|---|---|---|
| `QUEUE_NAME` | | Queue to consume, normally `kcloud-classify-queue.fifo`. |
| `QUEUE_HOST`, `QUEUE_USERNAME`, `QUEUE_PASSWORD` | | Broker connection. |
| `STORAGE_URI`, `STORAGE_ACCESS_KEY`, `STORAGE_SECRET_KEY` | | Vault connection to download recordings. |
| `INFERENCE_BACKEND` | `local` | `local` runs the model in the worker; `triton` calls a Triton server. |
| `MODEL_NAME` | `yolov8n-seg.pt` | Model for local inference. |
| `TRITON_MODEL_URL` | | Triton model, for example `http://triton:8000/yolo26_u8`. |
| `TRITON_MODEL_TASK` | `segment` | Must match the Triton model: `detect` or `segment`. |
| `CLASSIFICATION_FPS` | `2` | Frames per second analysed. Higher catches fast objects, costs more. |
| `ALLOWED_CLASSIFICATIONS` | people, vehicles, animals, bags | COCO class IDs to report. |
| `MIN_DETECTIONS` | | Minimum times an object must be seen before it is reported. |
| `TRACKER_CONFIG` | `bytetrack.yaml` | `botsort.yaml` adds camera-motion compensation. |
| `WORKER_PROCESSES` | `1` | Queue consumers per container. |
| `FIND_DOMINANT_COLORS` | `False` | Compute the main colours of each object. |

## Troubleshooting

- **Recordings have no classifications.** Check that a classifier is consuming `kcloud-classify-queue.fifo` (the queue should not grow), and that `ALLOWED_CLASSIFICATIONS` contains the classes you expect.
- **The classifier fails on start with Triton.** `TRITON_MODEL_URL` must be `http://host:8000/<model-name>`, not the `/v2/models/...` route, and `TRITON_MODEL_TASK` must match the model (`detect` for YOLO26).
- **The queue grows faster than it drains.** Add classifier replicas or `WORKER_PROCESSES`, lower `CLASSIFICATION_FPS`, or move inference to Triton on a GPU.
