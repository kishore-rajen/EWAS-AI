# EWAS AI – Electronic Waste Automated Scanner

EWAS AI looks at a photo of an electronic part, finds the components in it, and explains how each one is recycled: the industrial process, the possible hazards, and the materials that can be recovered.

It uses a custom-trained YOLOv8n object detection model. The model runs right in the web browser, so photos are never uploaded anywhere.

## Model results

Trained for 45 epochs on 23 types of electronic components (640 px images).

| Metric | Score |
|---|---|
| Precision | 96.2% |
| Recall | 93.6% |
| mAP50 | 95.5% |
| mAP50-95 | 73.3% |

## Files

- `index.html` – the website (Scanner, Results, Our Solution, What is E-Waste?)
- `model/ewas.onnx` – the trained model in ONNX format, used by the website
- `ort/` – ONNX Runtime Web, which runs the model in the browser
- `samples/` – example photos from Wikimedia Commons
- `weights/EWAS_v2_best.pt` – the original trained YOLOv8 weights

## Run it on your computer

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.
