# Real-Time Object Detection with YOLOv8

Object detection using **Ultralytics YOLOv8** — the modern successor to YOLOv3. Detects **80 COCO object classes** (people, cars, animals, everyday objects) in static images, video files, and real-time webcam feed.

---

## English

### Features

- **Static image detection** — URL or local file, with bounding boxes, labels, and confidence scores
- **Batch detection** — process multiple images simultaneously
- **Detection statistics** — confidence score bar chart per detected class
- **Real-time webcam detection** — live video feed (requires local Jupyter environment)
- **Model comparison** — YOLOv8n (nano/fast) vs YOLOv8s (small/accurate) benchmark

### COCO Classes (80 total)

Person, bicycle, car, motorcycle, airplane, bus, train, truck, boat, traffic light, fire hydrant, stop sign, parking meter, bench, bird, cat, dog, horse, sheep, cow, elephant, bear, zebra, giraffe, backpack, umbrella, handbag, tie, suitcase, frisbee, skis, snowboard, sports ball, kite, baseball bat, baseball glove, skateboard, surfboard, tennis racket, bottle, wine glass, cup, fork, knife, spoon, bowl, banana, apple, sandwich, orange, broccoli, carrot, hot dog, pizza, donut, cake, chair, couch, potted plant, bed, dining table, toilet, TV, laptop, mouse, remote, keyboard, cell phone, microwave, oven, toaster, sink, refrigerator, book, clock, vase, scissors, teddy bear, hair drier, toothbrush

### Why YOLOv8 (not cvlib/YOLOv3)?

| | cvlib (YOLOv3) | Ultralytics YOLOv8 |
|---|---|---|
| Maintenance | Abandoned | Actively maintained |
| OpenCV 4.11+ | ❌ Broken | ✅ Works |
| Accuracy (mAP) | 33.0 | 37.3–55.1 |
| Ease of use | Manual weights download | Auto-downloads |

### Tech Stack

Python · Ultralytics YOLOv8 · OpenCV · Matplotlib · NumPy

### How to Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/live-object-detection
cd live-object-detection

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook Live_Object_Detection.ipynb
```

> **YOLOv8 model weights** (~6–22 MB) are downloaded automatically on first run. No manual setup needed.

### Project Structure

```
├── Live_Object_Detection.ipynb   # Main notebook
├── requirements.txt
└── README.md
```

### Model Size Guide

| Model | Size | mAP50 | Speed | Use Case |
|-------|------|-------|-------|----------|
| yolov8n | 6 MB | 52.9 | Fastest | Real-time / Raspberry Pi |
| yolov8s | 22 MB | 61.8 | Fast | Balanced |
| yolov8m | 52 MB | 67.2 | Medium | Server |
| yolov8l | 87 MB | 69.8 | Slower | High accuracy |

---

## Türkçe

### Özellikler

- **Statik görüntü tespiti** — URL veya yerel dosya, sınır kutuları, etiketler ve güven skorlarıyla
- **Toplu tespit** — birden fazla görüntüyü aynı anda işleme
- **Tespit istatistikleri** — sınıf başına güven skoru çubuk grafiği
- **Gerçek zamanlı webcam tespiti** — canlı video akışı
- **Model karşılaştırması** — YOLOv8n (hızlı) vs YOLOv8s (daha doğru)

### Nasıl Çalıştırılır

```bash
# 1. Repoyu klonlayın
git clone https://github.com/YOUR_USERNAME/live-object-detection
cd live-object-detection

# 2. Bağımlılıkları yükleyin
pip install -r requirements.txt

# 3. Notebook'u açın
jupyter notebook Live_Object_Detection.ipynb
```

> YOLOv8 model ağırlıkları ilk çalıştırmada otomatik indirilir. Manuel kurulum gerekmez.
