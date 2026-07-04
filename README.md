
深度学习目标检测算法YOLOV8如何训练无人机搜救人员数据集 如何应用与灾害应急响应、AI智能搜救、无人机自主识别人员检测 无人机航拍行人检测数据集
@[toc]
以下文字及代码仅供参考学习使用
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f178f923cc6547e789fb46b6571f1625.png)

---

### **无人机搜救人员数据集（v1）**

| 项目 | 内容 |
|------|------|
| **数据集名称** | 无人机搜救人员数据集（v1） |
| **数据来源** | 大疆精灵 4A 无人机高分辨率摄像头拍摄 |
| **场景类型** | 灾难或紧急情况下的真实世界搜救场景 |
| **类别数量** | 1 类 |
| **类别标签** | `person`（人类） |
| **总图像数量** | 5,755 张 |
| **训练集（Train）** | 4,041 张 |
| **验证集（Val）** | 1,144 张 |
| **测试集（Test）** | 570 张 |
| **标注格式** | YOLO 格式 `.txt` 文件（每图一标） |
| **适用任务** | 目标检测、人员定位、无人机搜救系统开发 |
| **特点** | 图像为真实搜救场景，支持多模态信息分析，适合训练基础人员检测模型 |

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/28daee17b8bc49bd8fa9a040681f877c.png)

### **无人机搜索与救援目标检测数据集（v2）**

| 项目 | 内容 |
|------|------|
| **数据集名称** | 无人机搜索与救援目标检测数据集（v2） |
| **数据来源** | 大疆精灵 4A 无人机高分辨率摄像头拍摄 |
| **场景类型** | 灾难或紧急情况下的真实世界搜救场景 |
| **类别数量** | 6 类（人体姿态/动作状态） |
| **类别标签** | `Running`（奔跑）、`Walking`（行走）、`Laying down`（躺下）、`Seated`（坐着）、`Stands`（站立）、`Others`（其他） |
| **总图像数量** | 1,980 张 |
| **训练集（Train）** | 1,386 张 |
| **验证集（Val）** | 396 张 |
| **测试集（Test）** | 198 张 |
| **标注格式** | YOLO 格式 `.txt` 文件（每图一标） |
| **适用任务** | 细粒度目标检测、人员行为识别、姿态分析、智能救援决策支持 |
| **特点** | 在检测基础上增加动作状态标注，适用于行为理解与风险评估，提升救援响应智能化水平 |

---![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/17a142342bfa45eba50e00d29510642a.png)


### **对比总结**

| 特性 | 数据集 v1 | 数据集 v2 |
|------|-----------|-----------|
| 图像总数 | 5,755 张 | 1,980 张 |
| 类别数 | 1 类（人） | 6 类（动作状态） |
| 主要用途 | 人员存在性检测 | 人员行为状态识别 |
| 标注粒度 | 基础目标检测 | 细粒度动作分类 |
| 适用模型 | YOLO、Faster R-CNN 等通用检测模型 | YOLO + 行为分析模型、多任务学习 |
| 是否适合联合使用 | ✅ 可作为基础检测 + 动作识别的两阶段训练数据 | ✅ 可用于迁移学习或动作分类微调 |

---

数据集为无人机辅助搜救系统的研发提供了高质量、真实场景的数据支持，适用于科研、应急管理和AI开发等领域。


无人机搜救人员数据集

数据集1：无人机搜救人员数据集(v1)
该该数据集包含从无人机拍摄的真实世界图像中收集的多模态（图像/标签）信息。它旨在支持开发和评估用于在灾难或紧急情况下定位、识别和追踪遇险人员的人工智能模型。图像由大疆精灵 4A 无人机的高分辨率摄像机记录，
数据集仅包含 1 个类（人类），共包含【5755】张图图像，划分为三个部分，其中：
Train集: 4041 张图片
Val集: 1144 张图片
Test集：570张图片
数据集已完成标注，为yolo格式

数据集2：无人机搜索与救援目标检测（v2）
旨在支持开发和评估用于在灾难或紧急情况下定位、识别和追踪遇险人员的人工智能模型。图像由大疆精灵 4A 无人机的高分辨率摄像头拍摄
该数据集对人物动作状态的进行更加细致的标注，分为奔跑（Running）、行走（Walking）、躺下（Laying down）、其他（Others）、坐着（Seated）、站立（Stands）这6种类别，共包含【1980】张图图像，划分为三个部分，其中：
Train集: 1386 张图片
Val集: 396 张图片
Test集： 198 张图片
数据集已完成标注，为yolo格式

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8c2dc114c3f74dc8893985df2e973343.png)
以 **YOLOv8** 为核心框架，提供从 **环境搭建 → 数据准备 → 模型训练/推理/评估 → 多任务联合使用建议** 
代码示例，仅供参考学习使用。

---

## ✅ 总体目标

| 任务 | 使用数据集 | 目标 |
|------|------------|------|
| **任务1：人员存在性检测** | v1（5755张，1类 `person`） | 快速定位画面中是否有人 |
| **任务2：人员行为状态识别** | v2（1980张，6类动作） | 判断遇险者是“躺下”还是“行走”，辅助救援决策 |
| **进阶：两阶段系统** | v1 + v2 联合使用 | 先检测人 → 再分类动作 |

---

# 🚀 一、环境搭建（CUDA + Anaconda + Python + YOLOv8）

### 1. 检查 CUDA 驱动

```bash
nvidia-smi
```

- 确保 GPU 正常工作
- 推荐 CUDA 11.8 或 12.1

---

### 2. 安装 Anaconda

下载地址：[https://www.anaconda.com/products/distribution](https://www.anaconda.com/products/distribution)

---

### 3. 创建虚拟环境

```bash
# 创建环境
conda create -n rescue_detection python=3.9

# 激活环境
conda activate rescue_detection
```

---

### 4. 安装依赖

```bash
# 安装 PyTorch（以 CUDA 11.8 为例）
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# 安装 Ultralytics YOLOv8
pip install ultralytics

# 安装其他工具
pip install opencv-python numpy matplotlib tqdm pillow pandas seaborn scikit-learn
```

✅ 验证安装：

```python
import torch
print(torch.__version__)
print(torch.cuda.is_available())  # 应输出 True
```

---

# 📂 二、数据集结构（v1 和 v2 分开管理）

建议组织如下：

```
rescue_dataset/
├── v1_person_detection/
│   ├── images/
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   ├── labels/
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   └── data.yaml
│
├── v2_action_recognition/
│   ├── images/
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   ├── labels/
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   └── data.yaml
```

---

# 📄 三、创建 `data.yaml` 文件

### ✅ v1：人员检测（1类）

```yaml
# rescue_dataset/v1_person_detection/data.yaml
train: ../rescue_dataset/v1_person_detection/images/train
val: ../rescue_dataset/v1_person_detection/images/val
test: ../rescue_dataset/v1_person_detection/images/test

nc: 1
names: ['person']
```

---

### ✅ v2：行为识别（6类）

```yaml
# rescue_dataset/v2_action_recognition/data.yaml
train: ../rescue_dataset/v2_action_recognition/images/train
val: ../rescue_dataset/v2_action_recognition/images/val
test: ../rescue_dataset/v2_action_recognition/images/test

nc: 6
names: ['Running', 'Walking', 'Laying_down', 'Seated', 'Stands', 'Others']
```

> ⚠️ 类名中避免空格，用下划线 `_` 替代（YOLO 兼容性更好）

---

# 🚀 四、训练代码（`train_v1.py` 和 `train_v2.py`）

## 🔹 训练 v1：人员存在性检测

```python
# train_v1.py
from ultralytics import YOLO

def train_v1():
    model = YOLO('yolov8m.pt')  # 推荐使用 m 或 x 提升小目标检测能力

    results = model.train(
        data='v1_person_detection/data.yaml',
        epochs=200,
        imgsz=640,
        batch=16,
        name='rescue_v1_yolov8m_640',
        project='runs/rescue/v1',
        device=0,
        workers=4,
        optimizer='AdamW',
        lr0=0.001,
        patience=30,
        augment=True,
        mosaic=1.0,
        mixup=0.2,
        copy_paste=0.3,
        close_mosaic=20,
        cache='disk',
        val=True
    )
    return results

if __name__ == "__main__":
    train_v1()
```

---

## 🔹 训练 v2：人员行为识别

```python
# train_v2.py
from ultralytics import YOLO

def train_v2():
    model = YOLO('yolov8m.pt')  # 可考虑用 v2 数据微调 v1 的模型（迁移学习）

    results = model.train(
        data='v2_action_recognition/data.yaml',
        epochs=300,                    # 小数据集需更多轮次
        imgsz=640,
        batch=16,
        name='rescue_v2_yolov8m_640',
        project='runs/rescue/v2',
        device=0,
        workers=4,
        optimizer='AdamW',
        lr0=0.001,
        patience=40,
        augment=True,
        mosaic=1.0,
        mixup=0.1,
        copy_paste=0.2,
        close_mosaic=30,
        cache='disk',
        val=True
    )
    return results

if __name__ == "__main__":
    train_v2()
```

> 📌 模型保存路径：
> - v1: `runs/rescue/v1/rescue_v1_yolov8m_640/weights/best.pt`
> - v2: `runs/rescue/v2/rescue_v2_yolov8m_640/weights/best.pt`

---

# 🔍 五、推理代码（`infer.py`）

```python
# infer.py
from ultralytics import YOLO
import cv2

class RescueDetector:
    def __init__(self, v1_model_path, v2_model_path):
        self.detector = YOLO(v1_model_path)  # v1 检测人
        self.classifier = YOLO(v2_model_path)  # v2 分类动作

    def detect_person(self, image_path, conf=0.4):
        """阶段1：检测是否有人员"""
        results = self.detector(image_path, conf=conf, imgsz=640)
        return results[0]

    def classify_action(self, cropped_img, conf=0.3):
        """阶段2：对裁剪后的人体图像进行动作分类"""
        results = self.classifier(cropped_img, conf=conf, imgsz=640)
        return results[0].boxes.cls.cpu().numpy(), results[0].boxes.conf.cpu().numpy()

    def pipeline(self, image_path):
        """完整两阶段推理流程"""
        result = self.detect_person(image_path)
        annotated_frame = result.plot()

        for box in result.boxes:
            x1, y1, x2, y2 = map(int, box.xyxy[0].cpu().numpy())
            conf = box.conf.cpu().numpy()
            cls = box.cls.cpu().numpy()

            if cls == 0:  # person
                # 裁剪人体区域
                crop = annotated_frame[y1:y2, x1:x2]
                if crop.size == 0:
                    continue

                # 动作分类
                action_ids, action_conf = self.classify_action(crop)
                if len(action_ids) > 0:
                    action_name = self.classifier.names[int(action_ids[0])]
                    label = f"{action_name} ({action_conf[0]:.2f})"
                    cv2.putText(annotated_frame, label, (x1, y1 - 10),
                                cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)

        cv2.imshow('Rescue Detection', annotated_frame)
        cv2.waitKey(0)
        cv2.imwrite('rescue_result.jpg', annotated_frame)

if __name__ == "__main__":
    detector = RescueDetector(
        v1_model_path='runs/rescue/v1/rescue_v1_yolov8m_640/weights/best.pt',
        v2_model_path='runs/rescue/v2/rescue_v2_yolov8m_640/weights/best.pt'
    )
    detector.pipeline('test.jpg')
```

---

# 📊 六、评估代码（`evaluate.py`）

```python
# evaluate.py
from ultralytics import YOLO

def evaluate_model(model_path, data_yaml, split='val'):
    model = YOLO(model_path)
    metrics = model.val(
        data=data_yaml,
        split=split,
        batch=16,
        imgsz=640,
        device=0,
        save_json=True,
        conf=0.001
    )

    print(f"mAP@50: {metrics.box.map50:.4f}")
    print(f"mAP@50-95: {metrics.box.map:.4f}")
    print(f"Precision: {metrics.box.p:.4f}")
    print(f"Recall: {metrics.box.r:.4f}")
    print(f"F1-score: {metrics.box.f1.mean():.4f}")

    # 输出各类别 AP（对 v2 特别有用）
    for i, name in enumerate(metrics.names):
        print(f"AP {name}: {metrics.box.ap[i]:.4f}")

    return metrics

if __name__ == "__main__":
    # 评估 v1
    print("📊 评估 v1：人员检测")
    evaluate_model(
        model_path='runs/rescue/v1/rescue_v1_yolov8m_640/weights/best.pt',
        data_yaml='v1_person_detection/data.yaml'
    )

    # 评估 v2
    print("📊 评估 v2：行为识别")
    evaluate_model(
        model_path='runs/rescue/v2/rescue_v2_yolov8m_640/weights/best.pt',
        data_yaml='v2_action_recognition/data.yaml'
    )
```

---

# 🏁 七、主流程脚本（`main.py`）

```python
# main.py
import os

def main():
    print("🚁 无人机搜救系统启动...")

    print("🏋️ 训练 v1：人员检测")
    os.system("python train_v1.py")

    print("🏋️ 训练 v2：行为识别")
    os.system("python train_v2.py")

    print("📊 评估两个模型")
    os.system("python evaluate.py")

    print("🔍 推理测试")
    os.system("python infer.py")

    print("✅ 全流程完成！")

if __name__ == "__main__":
    main()
```

---

# 🎯 八、进阶建议与优化策略

| 问题 | 建议 |
|------|------|
| **小目标问题（远处人员）** | 使用 `imgsz=1280`，启用 `copy_paste` 增强 |
| **遮挡/复杂背景** | 使用 Mosaic、MixUp、HSV 增强 |
| **类别不平衡（如“Others”样本少）** | 对 v2 使用 `copy_paste` 平衡动作类别 |
| **实时性要求高** | 使用 `yolov8n` 或 `yolov8s`，导出为 TensorRT |
| **部署到无人机** | 导出为 ONNX + NCNN / DJI SDK 集成 |
| **两阶段延迟高** | 微调 v2 模型在 v1 权重上，实现端到端动作识别 |

---

# 📦 模型导出（ONNX / TensorRT）

```python
# export.py
from ultralytics import YOLO

model = YOLO('runs/rescue/v1/rescue_v1_yolov8m_640/weights/best.pt')
model.export(
    format='onnx',
    dynamic=True,
    simplify=True,
    imgsz=640
)
print("✅ 已导出为 ONNX 模型")
```

---

以上文字及代码仅供参考学习使用。
