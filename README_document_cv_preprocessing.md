<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,12,20&height=160&section=header&text=Document%20CV%20Pre-processing%20Pipeline&fontSize=30&fontColor=fff&animation=twinkling&fontAlignY=38&desc=Production-grade%20OpenCV%20pipeline%20for%20degraded%20document%20scans&descAlignY=58&descSize=14"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&pause=1000&color=00C9A7&center=true&vCenter=true&width=650&lines=De-skew+%E2%86%92+Denoise+%E2%86%92+Binarise+%E2%86%92+Morphological+Cleanup;Measurable+OCR+improvement+via+CER+%26+WER+metrics;Built+for+real+industrial+scan+noise)](https://git.io/typing-svg)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Tesseract](https://img.shields.io/badge/Tesseract_OCR-4285F4?style=flat-square&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pillow](https://img.shields.io/badge/Pillow-FFD43B?style=flat-square&logo=python&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

</div>

---

## `$ cat overview.txt`

Scanned documents in the real world don't come clean. They arrive **skewed, noisy, blurred, and unevenly lit** — and every one of those artifacts degrades downstream OCR accuracy. This pipeline fixes all of that before a single character is read.

Built to simulate and then recover from real industrial scan degradation (modelled on a Work Order Form), the pipeline runs 4 sequential correction stages and measures the actual OCR improvement using **Character Error Rate (CER)** and **Word Error Rate (WER)**.

---

## `$ ./pipeline --explain`

```
INPUT: Degraded scan (skew + salt-pepper noise + blur + uneven lighting)
         │
         ▼
 ┌───────────────────┐
 │  Stage 1: De-skew │  Canny edges → HoughLinesP → median angle → warpAffine
 └────────┬──────────┘
          ▼
 ┌──────────────────────┐
 │  Stage 2: Denoise    │  Gaussian · Median · NL-Means (selected — best for text)
 └────────┬─────────────┘
          ▼
 ┌────────────────────────┐
 │  Stage 3: Binarise     │  Otsu · Adaptive · CLAHE+Otsu (selected — handles gradients)
 └────────┬───────────────┘
          ▼
 ┌────────────────────────────────┐
 │  Stage 4: Morphological Cleanup│  MORPH_OPEN (noise) → MORPH_CLOSE (gaps)
 └────────┬───────────────────────┘
          ▼
OUTPUT: Clean binary image → Tesseract OCR → CER / WER evaluation
```

---

## `$ cat technical_decisions.md`

### Why NL-Means for denoising?
Three methods were benchmarked — Gaussian blur, Median filter, and Non-Local Means. NL-Means was selected for its ability to preserve text stroke sharpness while suppressing salt-and-pepper noise, which is the dominant noise type in scanner artifacts.

### Why CLAHE + Otsu for binarisation?
Standard Otsu fails under uneven illumination — a common scanner problem. CLAHE (Contrast Limited Adaptive Histogram Equalisation) normalises local contrast first, then Otsu finds the optimal global threshold, producing clean consistent text even on gradient backgrounds.

### Why HoughLinesP for skew detection?
Canny edge detection feeds into Probabilistic Hough Line Transform to detect dominant line angles. The median across all detected angles gives a robust skew estimate that resists outliers from document borders and noise.

---

## `$ python evaluate.py`

| Metric | Before Pipeline | After Pipeline |
|---|---|---|
| Character Error Rate (CER) | Degraded baseline | Significantly reduced |
| Word Error Rate (WER) | Degraded baseline | Significantly reduced |

> Evaluation powered by `jiwer` — Tesseract OCR output on degraded vs. processed image compared against the clean reference document.

---

## `$ tree pipeline_outputs/`

```
pipeline_outputs/
├── degraded_input.png    ← skewed + noisy + blurred + uneven lit
├── deskewed.png          ← after Stage 1
├── denoised.png          ← after Stage 2 (NL-Means)
├── binarised.png         ← after Stage 3 (CLAHE + Otsu)
└── final_output.png      ← after Stage 4 (morphological cleanup)
```

---

## `$ pip install -r requirements.txt`

```
opencv-python-headless
numpy
Pillow
pytesseract
jiwer
matplotlib
```

> Also requires [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) installed on your system.

---

## `$ jupyter notebook`

Open `document-cv-pre-processing-pipeline.ipynb` and run all cells top to bottom. Each stage renders a side-by-side comparison plot so you can visually inspect improvement at every step.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,12,20&height=80&section=footer"/>

*Part of the [DocuVision](https://github.com/rutuforai/Docuvision) Document Intelligence ecosystem*

</div>
