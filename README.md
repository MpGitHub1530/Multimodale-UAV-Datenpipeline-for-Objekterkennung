# -Multimodale-UAV-Datenpipeline-f-r-Objekterkennung
Professionelles Projekt

• Acquisition and processing of multimodal datasets using multispectral UAV imagery from DJI Mavic 3M, along with LiDAR point cloud data and radar data from YellowScan sensors.

• Data preprocessing and augmentation using GPU-accelerated pipelines to efficiently process high-resolution images and large point cloud datasets.

• Dataset annotation management using CVAT version 2.55, deployed on a GPU workstation and accessed via a cloud environment. Augmentation and data processing workflows were executed on dedicated GPUs, including NVIDIA Tesla V100
32 GB and Quadro P2000, which were also used for data augmentation, preprocessing, and model training tasks.

• Development of pipelines to generate synthetic data using GANs and diffusion models to augment limited real-world training data and improve model performance. Application of domain alignment techniques to reduce the gap
between synthetic and real world sensor data.

Design and training of YOLOv9-based detection models for object identification using multimodal sensor inputs.

Evaluation of model performance using quantitative metrics and visual validation, with a focus on real-world conditions.
