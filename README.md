# 🚀 Design of Autonomous Aircraft – Ground-to-Air Drone Detection

## 🎯 Project Title
**Camera-Based UAV Detection using YOLOv8 and Custom Dataset**

---

## 📘 Overview

This project presents a **camera-based autonomous drone detection system** developed as part of the **Design of Autonomous Aircraft** course.  
The pipeline leverages **YOLOv8**, trained on a **custom dataset of ~2700 annotated images**, to accurately detect and classify unauthorized drones from aerial or ground-based cameras.

While the broader course also explored **LiDAR-based detection** (ROS + MATLAB), this work focuses exclusively on the **camera-based YOLOv8 implementation** built in **Python** and executed on **Google Colab**.

---

## ⚙️ Tools & Technologies

| Category | Tools / Libraries |
|-----------|------------------|
| **Programming Language** | Python |
| **Frameworks & Libraries** | YOLOv8, Roboflow, OpenCV, NumPy, Pandas |
| **Platform** | Google Colab |
| **Dataset** | ~2700 images annotated via Roboflow (COCO → YOLO format) |

---

## 🔁 Workflow

### 🧩 1. Dataset Preparation
- Annotated approximately **2700 drone images** using **Roboflow**.  
- Exported the dataset in **COCO format** and converted to **YOLO format** for training compatibility.  
- Applied **data augmentation** (scaling, rotation, brightness, and flipping) to enhance model generalization.

### 🧠 2. Model Training
- Employed the **YOLOv8-Large (YOLOv8l)** architecture for a balance between accuracy and inference speed.  
- Trained for **50 epochs** on **Google Colab Pro GPU**.  
- Utilized early-stopping and learning-rate scheduling for stable convergence.  

### 🧪 3. Evaluation
- Model performance assessed on a **20 % validation split** using key metrics:  
  - **Precision:** 96.5 %  
  - **Recall:** 96.9 %  
  - **mAP@50:** 96.2 %  
  - **mAP@50–95:** 50.8 %

### 📸 4. Inference
- The trained model outputs **bounding boxes with confidence scores**.  
- Successfully detects UAVs across diverse altitudes, lighting, and motion scenarios.  

---

## 📈 Results

- ✅ **Accurate real-time detection** of drones across test environments.  
- 🧭 **High precision and recall** confirm the model’s reliability for UAV surveillance.  
- 🔗 Establishes a solid foundation for **multi-sensor fusion (LiDAR + Camera)** in future systems.  

---

## 📊 Performance Metrics

| Metric | Value |
|:-------|:------:|
| **Precision** | 96.5 % |
| **Recall** | 96.9 % |
| **mAP@50** | 96.2 % |
| **mAP@50–95** | 50.8 % |

---

## 🖼️ Sample Output (YOLOv8 Inference)

| Detected Drone Example | Description |
|------------------------:|-------------|
| ![Drone Detection](https://github.com/ultralytics/assets/raw/main/yolov8/examples/drone_detection.jpg) | Example YOLOv8 output showing UAV bounding box and confidence score |

*(Replace with your own detection image from your notebook results.)*

---

## 🧩 Integration Potential

This work can be extended into a **multi-sensor detection pipeline**, combining:
- 🪶 **Camera vision (YOLOv8)** → for real-time visual tracking  
- 🌐 **LiDAR mapping (ROS + MATLAB)** → for 3D localization and altitude estimation  
- 🧭 **Sensor fusion algorithms** → for enhanced UAV position estimation and false-positive reduction  

---

## 👨‍💻 Author

**Kotireddy Syamala**  
*M.Sc. Autonomous Vehicle Engineering*  
*University of Naples Federico II*  

📫 **Email:** [kotireddyr3@gmail.com](mailto:kotireddyr3@gmail.com)  
🔗 **LinkedIn:** [kotireddy-syamala](https://www.linkedin.com/in/kotireddy-syamala)  

---

## ✨ Highlights

- 💡 Comprehensive **end-to-end workflow**: dataset → training → evaluation → visualization  
- 🤖 Expertise in **deep-learning-based UAV object detection**  
- 🛰️ Real-world applicability in **autonomous surveillance and airspace security**  

---

## 🛠️ Future Work

- 🔄 Integration with **LiDAR-based detection** for sensor fusion.  
- 🕹️ Real-time deployment on **embedded platforms (Jetson Nano / Xavier)**.  
- 🌍 Expansion to **multi-class aerial object detection** (e.g., birds, aircraft, obstacles).  

---

⭐ *If you find this project useful, please consider giving it a star on GitHub!*
