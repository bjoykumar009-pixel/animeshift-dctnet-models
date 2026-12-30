# Stage 3D.1 — DCT-Net CPU Inference Benchmark

- **ONNX Runtime:** `1.20.1` (`CPUExecutionProvider`, CPU-only, ₹0)
- **Python:** `3.11.18` (`Linux-6.6.159+-x86_64-with-glibc2.39`)
- **CPU Threads:** OS `2` threads · ORT `intra_op_num_threads=0`, `inter_op_num_threads=0` (`0` = ORT auto-select)
- **Input Source:** `real_uploaded_image` (`PROMPT BRO.jpeg`, original `736×1307` BGR)
- **Protocol:** 3 warm-up runs (Run #1 reported separately as First-Run) + 10 steady-state repetitions
- **Approx. Overall Peak Process Memory (VmHWM):** `1090.42 MB`
- **Verified ONNX Models Unmodified:** `True`
- **Existing TF↔ONNX Parity Intact:** `{"dctnet_anime_bg_official": "PASS", "dctnet_anime_h_official": "PASS"}`

| Model & Resolution | Load (ms) | 1st Run (ms) | Avg (ms) | Median (ms) | Min (ms) | Max (ms) | RSS / Peak Mem (MB) | Input → Output Shape | Pixel Range | Finite & Valid |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- | :--- | :--- |
| Background (256x256) (`dctnet_anime_bg_official.onnx`) | 53.09 | 515.02 | 348.79 | 346.52 | 337.01 | 365.89 | 146.1 / 146.1 | `256×256×3` → `256×256×3` (`uint8`) | `[34, 254]` | PASS (no NaN/Inf) |
| Background (512x512) (`dctnet_anime_bg_official.onnx`) | 53.09 | 1437.29 | 1528.37 | 1390.95 | 1373.01 | 2019.77 | 263.2 / 263.2 | `512×512×3` → `512×512×3` (`uint8`) | `[33, 254]` | PASS (no NaN/Inf) |
| Background 720p-compat (1280x720) (`dctnet_anime_bg_official.onnx`) | 53.09 | 6678.93 | 5305.99 | 4950.45 | 4799.69 | 6431.81 | 1034.9 / 1034.9 | `1280×720×3` → `1280×720×3` (`uint8`) | `[27, 254]` | PASS (no NaN/Inf) |
| Face/Head Official (288x288) (`dctnet_anime_h_official.onnx`) | 20.82 | 436.27 | 576.80 | 603.45 | 426.85 | 679.92 | 235.0 / 1090.4 | `288×288×3` → `288×288×3` (`uint8`) | `[38, 254]` | PASS (no NaN/Inf) |

> **Scope Notice:** These measurements benchmark **single-frame still-image inference** on CPU only. They do **not** claim real-time video-to-anime capability.
