# Awesome-Computer-Vision-Video-Intelligence

## Top Computer Vision & Video Intelligence Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Real-Time Object Detection, Multimodal Video Search, Multi-Object Tracking, Vision-Language Models & Edge Video Analytics*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Computer Vision & Video Intelligence**. These tools detect and track objects across live video streams, enable natural-language semantic search over petabytes of video archives, automate visual annotation and dataset curation, moderate unsafe visual content, and deploy high-throughput vision pipelines on edge GPUs and cloud clusters.



**Examples** include Palantir Image and Video Intelligence, Twelve Labs, Roboflow, Clarifai, Hive, Sightengine, BriefCam, Verkada, and Scale AI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for real-time object detection & segmentation (`YOLO`, `RF-DETR`, `SAM 2`), Vision-Language & multimodal video understanding (`Qwen2.5-VL`, `InternVL`, `LLaVA-NeXT`), self-hosted NVR & edge video analytics (`Frigate`, `NVIDIA DeepStream`, `Supervision`), and dataset annotation (`CVAT`, `Label Studio`) — ideal for CV engineers, robotics/defense builders, and AI platform teams creating sovereign visual intelligence systems.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Image and Video Intelligence](https://palantir.com)** | Mission-critical full-motion video (FMV) and satellite imagery intelligence suite integrating real-time computer vision models, automated object tracking, and ontology-backed situational awareness. | Enterprise contracts (G-Cloud pilots from ~$100K+; full deals multi-million $/year) | **Free Developer Tier** (`build.palantir.com`): 1 workspace with capped user seats, dataset sizes & object types (no time limit) | **~$400B+** Market Cap (NYSE: PLTR) |
| **[Scale AI (Nucleus & Donovan)](https://scale.com)** | Enterprise AI data and visual intelligence platform providing high-precision video annotation, dataset curation, and defense/enterprise multimodal model evaluation. | Starts at ~$1,500/mo (Nucleus) or ~$93K/yr avg commercial contract ($0.05/unit light self-serve) | **Free Developer Sandbox** (`api.scale.com`): ~1,000 free labeling units (or ~200 rapid units/mo) for testing | **$29B** Valuation (~$1B–$1.5B ARR) |
| **[BriefCam](https://briefcam.com)** | Enterprise video content analytics platform featuring patented VIDEO SYNOPSIS® technology for rapid forensic video review, multi-camera tracking, and operational intelligence. | Starts at ~$10,000–$25,000+ (base localized camera-tier packages via resellers) | **30-day PoC / Pilot Demo** via authorized partner (no self-serve free tier) | **~$26B–$27B** Market Cap (Parent: Canon Inc., ~$30.9B FY25 revenue; acquired for $90M) |
| **[Verkada](https://verkada.com)** | Cloud-managed physical security and AI video intelligence platform delivering edge-processed people/vehicle analytics, license plate recognition, and natural-language footage search. | Starts at $249/device/year (cloud license) + $699+ one-time camera hardware | **30-day Free Trial**: 1 sample camera + cloud Command platform access for qualified businesses | **$5.8B** Valuation (>$1B ARR) |
| **[Hive (Hive Moderation & Vision)](https://thehive.ai)** | High-throughput cloud vision API for real-time image/video content moderation, AI-generated media detection, logo/brand recognition, and contextual video indexing. | Starts at $6.00 per 1,000 requests/frames (AI Image/Video Detection) | **Free V3 API Tier**: 100 requests/day + $50 free credits on pay-as-you-go signup | **$2B** Valuation |
| **[Roboflow](https://roboflow.com)** | End-to-end computer vision developer platform combining automated image/video labeling, dataset augmentation, cloud model training, and edge inference deployment. | Starts at $39/month (credit packs) | **Free Forever**: 10 credits/month (~80,000 serverless inferences or ~30 cloud training jobs), private projects, unlimited seats | **$677M** Valuation |
| **[Clarifai](https://clarifai.com)** | Full-stack enterprise computer vision and multimodal AI orchestration platform offering pre-trained detection models, visual search, and workflow pipelines. | Starts at $30/month (Essential plan) | **Free Forever (Community)**: 1,000 inputs, 1,000 operations/month, 1 active application | **~$426M** Valuation (acquired/licensed by Nebius in May 2026) |
| **[Twelve Labs](https://twelvelabs.io)** | Multimodal video understanding API powered by foundation models (`Marengo` & `Pegasus`) for semantic video search, automated chaptering, and video-to-text summarization. | Starts at $29/month (Plus plan) | **Free Forever**: ~3 GB processed video storage + daily/minute API rate limits | **~$300M+** Valuation (Series A $300M; raised $100M Series B) |
| **[Sightengine](https://sightengine.com)** | Real-time automated image and video moderation API detecting NSFW content, violence, deepfakes, weapons, and brand safety risks across live streams. | Starts at $29/month (Starter: 10,000 ops/mo; $0.002/extra op) | **Free Forever**: 2,000 operations/month (max 500/day, 1 req/sec; image/text only, no video) | **Bootstrapped** (Private SMB, undisclosed revenue) |



## Open-Source GitHub Projects



- **[Ultralytics YOLO (YOLOv8 / YOLO11)](https://github.com)**  

  Industry-standard real-time object detection, instance segmentation, pose estimation, and oriented bounding box (OBB) framework engineered for low-latency video streams.



- **[Segment Anything 2 (SAM 2 — Meta)](https://github.com)**  

  Foundation model for promptable visual segmentation in both images and videos, enabling real-time zero-shot object tracking and mask propagation across frames.



- **[Supervision (Roboflow)](https://github.com)**  

  Essential open-source Python toolkit providing reusable computer vision utilities—polygon zone counting, ByteTrack integration, bounding-box annotators, and video frame pipelines.



- **[OpenCV](https://github.com)**  

  The foundational cross-platform computer vision and image processing library offering thousands of optimized C++/Python algorithms for video capture, optical flow, and camera calibration.



- **[Frigate NVR](https://github.com)**  

  Complete open-source Network Video Recorder built around real-time local AI object detection (Coral TPU, OpenVINO, TensorRT) for multi-camera security and event automation.



- **[RF-DETR (Roboflow)](https://github.com)**  

  Real-time, Apache 2.0-licensed Detection Transformer architecture achieving state-of-the-art accuracy and latency on edge and cloud video benchmarks.



- **[Qwen2.5-VL](https://github.com)** & **[InternVL](https://github.com)**  

  Leading open-weight Vision-Language Models capable of long-video comprehension, temporal event localization, OCR, and fine-grained visual question answering.



- **[CVAT (Computer Vision Annotation Tool)](https://github.com)**  

  Interactive web-based video and image annotation platform supporting interpolation across video keyframes, semi-automated SAM segmentation, and team labeling workflows.



- **[Label Studio](https://github.com)**  

  Multi-modal open-source data labeling workspace supporting video timeline object tracking, bounding boxes, polygons, and ML-assisted pre-labeling.



- **[ByteTrack](https://github.com)** & **[BoxMOT](https://github.com)**  

  High-performance multi-object tracking (MOT) libraries associating every detection box across consecutive video frames even under heavy occlusion.



- **[GroundingDINO](https://github.com)**  

  Open-set object detector marrying Transformer architectures with grounded pre-training to detect arbitrary objects in video frames using natural-language text prompts.



- **[VGGT / DINOv2 (Meta Research)](https://github.com)**  

  Self-supervised vision foundation models extracting universal visual features for zero-shot video retrieval, frame similarity search, and 3D scene understanding.



- **[FiftyOne (Voxel51)](https://github.com)**  

  Open-source dataset curation and model analysis tool for visualizing video embeddings, diagnosing false positives, and mining edge-case frames.



- **[InsightFace](https://github.com)**  

  Comprehensive 2D and 3D deep face analysis library supporting high-accuracy face detection, recognition, and alignment in video streams.



- **[PaddleOCR](https://github.com)**  

  Ultra-lightweight multilingual OCR and document/scene text extraction toolkit widely used for license plate, container ID, and live broadcast text indexing.



- **[NVIDIA DeepStream Reference Apps](https://github.com)**  

  Hardware-accelerated GStreamer SDK examples for building multi-stream, TensorRT-optimized edge video analytics pipelines on Jetson and data-center GPUs.



- **[Kornia](https://github.com)**  

  Differentiable computer vision library for PyTorch enabling GPU-accelerated geometric image transformations, video augmentation, and spatial AI pipelines.



- **[SAHI (Slicing Aided Hyper Inference)](https://github.com)**  

  Lightweight vision library dramatically improving small-object detection accuracy in high-resolution aerial, drone, and wide-angle surveillance video feeds.



- **[DeepFace](https://github.com)** & **[MediaPipe (Google)](https://github.com)**  

  Cross-platform real-time perception pipelines for hand/body pose landmarks, facial mesh tracking, and on-device mobile/web video intelligence.



### Additional Strong Open-Source Options



- **[FFmpeg](https://github.com)** and **[Decord](https://github.com)** for hardware-accelerated video decoding, keyframe extraction, and fast ML tensor loading.

- **[vLLM](https://github.com)** and **[Ollama](https://github.com)** for high-throughput serving of open-weight Vision-Language Models (`Qwen2.5-VL`, `LLaVA`) over video frames.

- **[Qdrant](https://github.com)** and **[Milvus](https://github.com)** for indexing CLIP/SigLIP frame embeddings to build Twelve Labs-style semantic video search.

- **[Triton Inference Server](https://github.com)** for multi-model GPU batching and concurrent video stream inference in production.

- Many community **CLIP / SigLIP + Whisper** pipelines combining visual frame embeddings with audio transcripts for multimodal video RAG.



**Frameworks for building custom systems**: Combine **RF-DETR / YOLO + Supervision** (real-time detection & tracking), **Qwen2.5-VL** (semantic video understanding), **SigLIP + Qdrant** (natural-language video search), and **Frigate / DeepStream** (multi-stream ingestion) for a complete, sovereign Video Intelligence platform.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer
