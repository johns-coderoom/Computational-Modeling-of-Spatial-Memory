# 🧠 Computational Modeling of Spatial Memory  

This repository contains Python implementations of two sub-models from  
**Bicanski & Burgess (2018), *A neural-level model of spatial memory and imagery*, eLife.**  
The models capture how the hippocampus and connected cortical regions support **spatial navigation** and **episodic memory formation**.  

---

## 📌 Models Implemented

### 1. Spatial Navigation Model (`BB_subr_agent_model.py`)
- Simulates **real and imagined trajectories** using head-direction updates, dwell times, and rotations.
- Captures the switch between **perceptual navigation** (real movement) and **mental imagery navigation** (simulated paths).
- Provides a biologically grounded mechanism for trajectory planning and path integration.

### 2. Attention & Encoding Model (`BB_subr_attention_enc.py`)
- Implements **visual attention cycles** to sequentially recognize and encode objects.
- Encodes episodic memories based on **salience, recognition probability, and hippocampal–cortical dynamics**.
- Updates synaptic weights between **place cells, head-direction cells, and boundary vector cells**.

---

## 🧩 Integrated Framework
By combining the two models, this repository provides a computational framework for:
- **Spatial cognition** → navigation, path integration, trajectory planning.  
- **Episodic memory** → attention, object encoding, associative memory storage.  
- Alignment with neurobiological evidence on **hippocampus, entorhinal cortex, and ventral visual stream**.

---

## ⚙️ Installation

Clone this repository:

```bash
git clone https://github.com/your-username/spatial-episodic-memory-model.git
cd spatial-episodic-memory-model
Install dependencies (Python ≥ 3.9 recommended):

bash
Copy code
pip install -r requirements.txt
Typical requirements:

txt
Copy code
numpy
scipy
matplotlib
