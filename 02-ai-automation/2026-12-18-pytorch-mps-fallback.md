---
title: "PyTorch MPS Device Fallback Pattern บน Apple Silicon"
date: 2026-12-18
track: ai-automation
tags: [python, pytorch, mps, apple-silicon]
summary: "วิธีเขียนตัวเลือก Device ให้รองรับทั้ง Apple Silicon MPS, CUDA และ CPU แบบไม่พังเมื่อรันข้ามเครื่อง"
---

## 1. ปัญหา (Problem)
เวลาเทรนโมเดล RL/AlphaZero บน Mac (M-Series) ถ้าฮาร์ดโค้ด `device = "mps"` โค้ดจะพังทันทีเมื่อเอาไปรันบนเครื่อง Linux/CI ที่ไม่มี GPU

## 2. วิธีแก้ (Solution)
```python
import torch

def get_device() -> torch.device:
    if torch.backends.mps.is_available():
        return torch.device("mps")
    if torch.cuda.is_available():
        return torch.device("cuda")
    return torch.device("cpu")

device = get_device()
print(f"Using device: {device}")
```

## 3. สิ่งที่ได้เรียนรู้ (Key Takeaway)
- แยกฟังก์ชัน `get_device()` ไว้จุดเดียว และคอยตั้ง `PYTORCH_ENABLE_MPS_FALLBACK=1` เผื่อบาง op ยังไม่รองรับบน MPS
