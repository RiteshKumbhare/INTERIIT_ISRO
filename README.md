# 🛰️ GeoNLI – Satellite Visual Question Answering System  
**ISRO Inter IIT Tech Meet 14.0 Submission**

GeoNLI is a unified multimodal inference system designed for natural language interaction with satellite imagery. The system supports captioning, visual question answering (binary, numeric, semantic), and precise object grounding using oriented bounding boxes (OBBs).

This project was built specifically to address the unique challenges of remote sensing imagery such as small object sizes, dense spatial layouts, and weak spatial reasoning in generic vision-language models.

---

## 🚀 Core Capabilities

### 1️⃣ Caption Generation
Generates concise, domain-aware descriptions of satellite scenes:
- Highlights key objects and spatial layout
- Avoids unnecessary verbosity
- Optimized using metric-aware prompting and supervised fine-tuning

---

### 2️⃣ Binary VQA (Yes / No)
Answers presence-based queries with strict output control:
- Deterministic decoding
- Canonical “yes” or “no” responses only
- Domain-adapted fine-tuning for higher reliability

---

### 3️⃣ Numeric VQA
Supports two categories:

**A. Object Counting**
- Aircraft, buildings, tanks, vehicles, etc.
- Handled via a fine-tuned quantized VLM

**B. Geometric Estimation**
- Area, width, length, perimeter
- Uses grounding + deterministic geometry computation

Hybrid routing ensures correct handling of both query types.

---

### 4️⃣ Semantic VQA
Provides short conceptual interpretations such as:
- Land-use classification
- Functional region identification
- Structural categorization

Outputs are concise and evaluated using semantic similarity metrics.

---

### 5️⃣ Visual Grounding (OBB Output)
Returns oriented bounding boxes for objects described in natural language.

Unlike purely embedding-based grounding systems, GeoNLI:
- Parses structured constraints from text
- Generates candidate masks
- Applies deterministic spatial filtering
- Converts final masks to OBB format

This significantly reduces spatial hallucinations.

---

# 🧠 Architecture Overview

GeoNLI follows a modular orchestration pipeline.

## 🔹 Orchestrator
Central controller that:
- Parses input JSON
- Loads satellite image and metadata
- Routes queries to task-specific modules

---

## 🔹 Vision-Language Backbone

Primary backbone:
- :contentReference[oaicite:0]{index=0}  
Developed by :contentReference[oaicite:1]{index=1}

Features:
- 4-bit quantization (QLoRA)
- Task-specific LoRA adapters
- Efficient inference under GPU constraints

---

## 🔹 Grounding & Segmentation

Spatial localization uses:
- :contentReference[oaicite:2]{index=2} (SAM3)

Pipeline:
1. VLM extracts subject and spatial constraints
2. SAM3 generates candidate masks
3. Deterministic geometric scoring filters candidates
4. Final masks converted to Oriented Bounding Boxes

Confidence scoring:

confidence = 0.3 × VLM_decision + 0.7 × spatial_score


---

# ☁️ Deployment Environment

Designed for high-performance GPU deployment (RunPod):

- 2× NVIDIA A40 GPUs (48GB VRAM each)
- Docker-based containerization
- FastAPI inference server
- vLLM for high-throughput reasoning
- PyTorch + Hugging Face ecosystem

GPU allocation:
- GPU 0 → API + LoRA models + SAM3
- GPU 1 → FP16 reasoning model (vLLM)

---

# 📂 Project Structure


.
├── app/
│ ├── api.py
│ ├── main.py
│ ├── caption.py
│ ├── binary.py
│ ├── numeric.py
│ ├── semantic.py
│ ├── grounding.py
│ ├── spatial_reasoning.py
│ └── config.py
├── models/
├── requirements.txt
└── README.md


---

# 🛠️ Installation

## 1. Install Dependencies

```bash
pip install -r requirements.txt
2. Download Model Weights

Ensure all required model weights (VLM + SAM3) are downloaded locally.
Model paths can be configured in config.py.

▶️ Usage
🔹 API Mode (Recommended)
bash app/start.sh

Endpoint:

POST /predict
🔹 CLI Mode
python app
just give me readme.md
# 🛰️ GeoNLI – Natural Language Interface for Satellite Imagery  
**ISRO Inter IIT Tech Meet 14.0 Submission**

GeoNLI is a unified multimodal system designed to enable natural language interaction with high-resolution satellite imagery. The system supports captioning, visual question answering (binary, numeric, semantic), and spatial grounding with oriented bounding boxes (OBBs).

This project is specifically optimized for remote sensing challenges such as small object sizes, dense urban layouts, shadow ambiguity, and limited spatial reasoning in general-purpose vision-language models.

---

## 🌍 Problem Motivation

Satellite imagery differs significantly from natural images:

- Top-down (nadir) perspective
- Tiny and densely packed objects
- Visually similar structures (rooftops, shadows, storage tanks)
- Weak spatial reasoning in generic VLMs

GeoNLI addresses these limitations through domain-specific fine-tuning and a hybrid neuro-symbolic grounding pipeline.

---

# 🚀 Features

### 1️⃣ Caption Generation
- Produces concise, domain-aligned scene descriptions  
- Avoids verbose or hallucinated outputs  
- Optimized using metric-aware prompting and supervised fine-tuning  

---

### 2️⃣ Binary VQA (Yes/No)
- Strict “yes” or “no” outputs  
- Deterministic decoding  
- Domain-adapted training for higher exact-match accuracy  

---

### 3️⃣ Numeric VQA
Supports two types of numeric queries:

**A. Object Counting**
- Aircraft, vehicles, tanks, buildings, etc.  
- Handled by a fine-tuned 4-bit VLM  

**B. Geometric Estimation**
- Area, length, width, perimeter  
- Uses grounding + deterministic geometry computation  

Hybrid routing ensures correct task handling.

---

### 4️⃣ Semantic VQA
- Land-use and structure classification  
- Functional interpretation of regions  
- Short, stable free-form answers  
- Evaluated via semantic similarity metrics  

---

### 5️⃣ Visual Grounding
- Returns oriented bounding boxes (OBBs)  
- Parses structured constraints from text  
- Uses segmentation for candidate mask generation  
- Applies deterministic spatial filtering  

This reduces spatial hallucinations common in black-box VLM-only systems.

---

# 🧠 Architecture Overview

## 🔹 Orchestrator
Central pipeline controller that:
- Parses input JSON  
- Loads image + metadata  
- Routes queries to task-specific modules  

---

## 🔹 Vision-Language Backbone

Primary backbone:
- :contentReference[oaicite:0]{index=0}  
Developed by :contentReference[oaicite:1]{index=1}  

Features:
- 4-bit quantization (QLoRA)
- Task-specific LoRA adapters
- Memory-efficient inference

---

## 🔹 Segmentation & Grounding

Spatial localization uses:
- :contentReference[oaicite:2]{index=2} (SAM3)

Grounding flow:
1. VLM extracts subject + constraints  
2. SAM3 generates candidate masks  
3. Deterministic geometric reasoning filters candidates  
4. Masks converted to Oriented Bounding Boxes  

Confidence scoring:

confidence = 0.3 × VLM_decision + 0.7 × spatial_score


---

# ☁️ Deployment Setup

Designed for GPU cloud deployment (RunPod):

- 2× NVIDIA A40 GPUs (48GB VRAM each)
- Docker containerization
- FastAPI server
- PyTorch + Hugging Face ecosystem
- vLLM for high-throughput reasoning

GPU Allocation:
- GPU 0 → API + LoRA models + SAM3  
- GPU 1 → FP16 reasoning model  

---

# 📂 Project Structure


.
├── app/
│ ├── api.py
│ ├── main.py
│ ├── caption.py
│ ├── binary.py
│ ├── numeric.py
│ ├── semantic.py
│ ├── grounding.py
│ ├── spatial_reasoning.py
│ └── config.py
├── models/
├── requirements.txt
└── README.md


---

# 🛠️ Installation

### 1. Install Dependencies

```bash
pip install -r requirements.txt
2. Download Model Weights

Download required weights for:

Qwen VL backbone

SAM3 segmentation model

Paths can be configured in config.py.

▶️ Usage
API Mode
bash app/start.sh

Endpoint:

POST /predict
CLI Mode
python app/main.py --input input.json --output output.json
📝 Input Format
{
  "input_image": {
    "image_id": "sample.png",
    "image_url": "https://...",
    "metadata": {
      "width": 512,
      "height": 512,
      "spatial_resolution_m": 1.5
    }
  },
  "queries": {
    "caption_query": {...},
    "grounding_query": {...},
    "attribute_query": {
      "binary": {...},
      "numeric": {...},
      "semantic": {...}
    }
  }
}
📊 Evaluation Metrics
Task	Metric
Captioning	BERT-BLEU4
Binary	Exact Match
Numeric	Exponential Relative Error
Grounding	Count Penalty × Mean IoU

Evaluation conducted on:

VRSBench validation split only.

⚠️ Limitations

Limited support for SAR / infrared imagery

Segmentation errors in low-contrast regions

No grounded-reasoning RL training (DPO/GRPO)

Concurrency limits under GPU constraints

📜 License

This project uses open-source models including Qwen VL and SAM3 under their respective licenses.
Dataset usage follows VRSBench (CC BY-4.0) terms.

Team_24 – Inter IIT Tech Meet 14.0
GeoNLI | ISRO Challenge Submission 🚀
