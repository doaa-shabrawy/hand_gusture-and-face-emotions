# Hand Gesture & Face Emotion Recognition

A real-time system that detects facial emotions and hand gestures simultaneously
using an ensemble of three CNN architectures (ResNet-50, EfficientNet-B2, MobileNetV3-Large)
and fuses them into a behavior label.

---

## Setup

### 1. Clone the repository
```bash
git clone https://github.com/doaa-shabrawy/hand_gusture-and-face-emotions.git
cd hand_gusture-and-face-emotions
```

### 2. Install requirements
```bash
pip install -r requirements.txt
```

### 3. Download the trained weights ⚠️
The `checkpoints/` folder is not included in this repository due to file size.

Download the weights from Google Drive:
👉 **[Download checkpoints folder]((https://drive.google.com/drive/folders/1dv_SJpVlrzOby225StO9ZUs79Ot5x3Ya?usp=sharing))**

After downloading, place the folder inside the project so it looks like this:
hand_gusture-and-face-emotions/
└── checkpoints/
├── emotion_resnet50_best.pth
├── emotion_efficientnet_b2_best.pth
├── emotion_mobilenet_v3_large_best.pth
├── gesture_resnet50_best.pth
├── gesture_efficientnet_b2_best.pth
└── gesture_mobilenet_v3_large_best.pth


### 4. Run the demo
```bash
python run_demo.py
```

---

## Controls
| Key | Action |
|-----|--------|
| `q` | Quit |
| `s` | Save screenshot |

---

## Model Performance
| Task | Best accuracy |
|------|--------------|
| Gesture | 99.9% |
| Emotion | 65.0% |

