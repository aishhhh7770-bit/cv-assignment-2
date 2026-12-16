README
======
Assignment: AI 375 Computer Vision - Assignment 2 (YOLOv8 small-object detection, baseline vs fine-tuned)
Dataset: VisDrone2019-DET (10 classes). Splits: train 6,471 / val 548 / test-dev 1,610 images (full splits used).
Source: https://github.com/VisDrone/VisDrone-Dataset (auto-downloaded by ultralytics VisDrone.yaml)
Preprocessing: ultralytics VisDrone.yaml converts annotations to YOLO format (ignored regions removed). No extra preprocessing; images resized to 640 (letterbox).
Comparison protocol: baseline (COCO) predictions and VisDrone ground truth mapped to 6 shared classes (person, bicycle, car, motorcycle, bus, truck); same test images, imgsz=640, same evaluation code for both models.
Model: yolov8s (baseline: pretrained yolov8s.pt, no fine-tuning; fine-tuned: same architecture trained on VisDrone train split)
Training: epochs=30, batch=16, imgsz=640, optimizer=AdamW, lr0=0.001, seed=42, deterministic=True
Environment: Google Colab, Tesla T4, Python 3, torch 2.14.1+cu130, ultralytics 8.4.239
Libraries: ultralytics, torch, torchmetrics, pycocotools, opencv-python, numpy, pandas, matplotlib
Reproduce: open the notebook in Colab with a GPU runtime, Run all. Webcam demo: python demo_webcam.py (needs best.pt in the same folder).
Files: best.pt, training_config.json, training_args.yaml, comparison_table.csv, loss_curves.png, comparison_graph.png, sample_detections.png, demo video.
GitHub: <PASTE YOUR REPO LINK>
