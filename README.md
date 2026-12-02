# Awesome-AI-Video-Analytics

# Awesome AI Video Analytics [![Awesome](https://awesome.re)](https://awesome.re)

Top AI Video Analytics (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source AI video analytics software, real-time object detection & multi-object tracking frameworks, video understanding & multimodal search foundation models (Twelve Labs alternatives), NVR & smart surveillance AI engines (Frigate / Verkada alternatives), high-throughput GPU video streaming pipelines, and commercial SaaS AI video intelligence platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Real-Time Object Detection, Segmentation & Multi-Object Tracking](#real-time-object-detection-segmentation--multi-object-tracking)
  - [Video Understanding, Multimodal Search & Video-Language Models (Twelve Labs Alternatives)](#video-understanding-multimodal-search--video-language-models-twelve-labs-alternatives)
  - [Open-Source AI NVR, Smart Surveillance & Edge Video Analytics (Verkada / BriefCam Alternatives)](#open-source-ai-nvr-smart-surveillance--edge-video-analytics-verkada--briefcam-alternatives)
  - [High-Throughput Video Streaming, GPU Inference & Vision Pipelines](#high-throughput-video-streaming-gpu-inference--vision-pipelines)
  - [Computer Vision Workflow, Annotation & Zone Analytics Toolkits (Roboflow Alternatives)](#computer-vision-workflow-annotation--zone-analytics-toolkits-roboflow-alternatives)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Real-Time Object Detection, Segmentation & Multi-Object Tracking

* [Ultralytics YOLO (YOLOv8 / YOLO11)](https://ultralytics.com) - Industry-standard open-source computer vision suite for ultra-fast real-time object detection, instance segmentation, pose estimation, and tracking in video streams. ([Source Code](https://github.com))
* [RF-DETR (Roboflow)](https://github.com) - State-of-the-art open-source real-time transformer-based object detection architecture built for low-latency edge and cloud video analytics.
* [SAM 2 (Segment Anything Model 2 - Meta)](https://github.com) - Real-time promptable video object segmentation and tracking foundation model across arbitrary video frames.
* [ByteTrack](https://github.com) - High-accuracy multi-object tracking (MOT) algorithm associating every detection box for robust pedestrian, vehicle, and retail traffic analytics.
* [BoxMOT](https://github.com) - Pluggable collection of state-of-the-art open-source multi-object trackers (BoT-SORT, DeepOCSORT, StrongSORT, ByteTrack) for video pipelines.
* [OpenCV](https://opencv.org) - Foundational open-source computer vision and machine learning library powering real-time video capture, optical flow, and image processing. ([Source Code](https://github.com))

### Video Understanding, Multimodal Search & Video-Language Models (Twelve Labs Alternatives)

* [Qwen2.5-VL / Qwen-VL (Alibaba)](https://github.com) - Frontier open-weights vision-language models capable of hour-long video comprehension, event localization, OCR, and structured JSON extraction.
* [InternVL (OpenGVLab)](https://github.com) - Open-source multimodal large language model family excelling at multi-frame video understanding, action recognition, and visual QA.
* [VideoLLaMA 2 / VideoLLaMA 3](https://github.com) - Open-source multimodal foundation models tailored for spatial-temporal video understanding and audio-visual reasoning.
* [Video-RAG / Videomme-style Open Search Pipelines](https://github.com) - Open-source Retrieval-Augmented Generation frameworks enabling semantic natural-language search and QA over massive video archives.
* [CLIP / SigLIP (OpenCLIP)](https://github.com) - Open-source contrastive vision-language models used to index video keyframes into vector databases for semantic text-to-video search.

### Open-Source AI NVR, Smart Surveillance & Edge Video Analytics (Verkada / BriefCam Alternatives)

* [Frigate NVR](https://frigate.video) - Complete open-source Network Video Recorder (NVR) built around real-time local AI object detection (Coral TPU, OpenVINO, TensorRT), semantic search, and Home Assistant integration. ([Source Code](https://github.com))
* [Viseron](https://netlify.app) - Self-hosted, open-source NVR with AI computer vision for object detection, face recognition, license plate recognition (LPR), and motion recording. ([Source Code](https://github.com))
* [Scrypted NVR](https://scrypted.app) - High-performance home and commercial video integration platform featuring low-latency RTSP streaming and open-source AI object/person/vehicle detection plugins. ([Source Code](https://github.com))
* [Moonfire NVR](https://github.com) - High-efficiency open-source security camera NVR written in Rust for continuous multi-stream H.264/H.265 video ingestion and analytics.
* [OpenALPR](https://github.com) - Open-source Automatic License Plate Recognition library analyzing video streams and images to extract vehicle plate numbers.

### High-Throughput Video Streaming, GPU Inference & Vision Pipelines

* [NVIDIA DeepStream SDK](https://nvidia.com) - Complete streaming analytics toolkit for AI-based multi-sensor processing, video/audio understanding, and multi-stream GPU inference built on GStreamer. ([Source Code](https://github.com))
* [Intel DL Streamer](https://github.com) - Open-source streaming media analytics framework based on GStreamer and OpenVINO for high-density edge video inference on CPUs/GPUs.
* [Savant](https://savant-ai.io) - High-level open-source Python framework built on NVIDIA DeepStream simplifying real-time computer vision and video analytics pipeline development. ([Source Code](https://github.com))
* [MediaMTX](https://github.com) - Zero-dependency, open-source real-time media server and proxy (RTSP, WebRTC, HLS, SRT) serving as the video ingestion backbone for AI analytics pipelines.
* [PyAV / Decord](https://github.com) - High-speed open-source GPU-accelerated video reader designed for fast random frame sampling in deep learning video pipelines.

### Computer Vision Workflow, Annotation & Zone Analytics Toolkits (Roboflow Alternatives)

* [Supervision (Roboflow)](https://roboflow.com) - Essential open-source Python library providing reusable computer vision tools for line-crossing counters, polygon zone analytics, heatmaps, and video annotators. ([Source Code](https://github.com))
* [Roboflow Inference](https://roboflow.com) - Open-source computer vision inference server enabling easy deployment of object detection, segmentation, and VLM workflows via Docker and Python. ([Source Code](https://github.com))
* [CVAT (Computer Vision Annotation Tool)](https://cvat.ai) - Interactive open-source video and image annotation platform with AI-assisted auto-labeling for training custom video analytics models. ([Source Code](https://github.com))
* [FiftyOne (Voxel51)](https://voxel51.com) - Open-source toolkit for curating, visualizing, and evaluating large-scale video and image datasets and model failure modes. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Palantir Video Analytics & AIP](https://palantir.com) - Enterprise multi-modal intelligence and operational decision platform fusing full-motion video (FMV), computer vision models, and live telemetry.
* [Twelve Labs](https://twelvelabs.io) - Video understanding foundation model platform providing APIs for semantic video search, automated video summarization, chaptering, and moment classification.
* [BriefCam (Canon)](https://briefcam.com) - Comprehensive video content analytics platform renowned for Video Synopsis, rapid forensic video review, real-time alerting, and business intelligence dashboards.
* [Verkada](https://verkada.com) - Cloud-managed enterprise physical security platform combining smart cameras with edge AI people/vehicle analytics, license plate recognition, and access control.
* [Rhombus](https://rhombus.com) - Cloud-managed enterprise video security and IoT sensor platform featuring AI-powered facial/license-plate search, anomaly detection, and open APIs.
* [Avigilon (Motorola Solutions)](https://avigilon.com) - Enterprise physical security suite offering AI-powered unusual motion detection, appearance search, focus-of-attention alerts, and edge analytics.
* [Cisco Meraki MV Smart Cameras](https://cisco.com) - Cloud-managed smart camera system featuring built-in edge machine learning for people counting, motion heatmaps, and object detection without external NVRs.
* [Roboflow](https://roboflow.com) - End-to-end computer vision platform offering dataset management, hosted model training, visual Workflows, and edge/cloud deployment for video analytics.
* [Clarifai](https://clarifai.com) - Enterprise AI platform providing full-lifecycle computer vision, multimodal video indexing, automated labeling, and edge-to-cloud inference.
* [Chooch AI](https://chooch.com) - Enterprise computer vision and generative AI platform delivering real-time video analytics for workplace safety, retail, geospatial, and healthcare monitoring.
* [Spot AI](https://spot.ai) - Cloud-connected AI camera and Video AI Agent platform turning security camera feeds into searchable operational intelligence for safety and operations teams.
