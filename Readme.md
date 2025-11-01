## Interpretable, Constraint-Aware LLM Reasoning via Transition Algebra over EAR Triplets

**Authors:**  
- Pan Liu (Shanghai Business School)  
- Yihao Li (Ludong University)  
- William Cheng-Chung Chu (Fuyao University of Science and Technology)  

**Corresponding authors:** panl008@163.com · yihao.li@ldu.edu.cn · cchu.william@gmail.com  
**Paper:** _Interpretable, Constraint-Aware LLM Reasoning via Transition Algebra over EAR Triplets_ (submitted to *Science China Information Sciences*, 2025)

---

## 🧩 Overview
This dataset supports the comparative evaluation of **symbolic–neural reasoning** with large language models (LLMs).  
It includes structured algebraic inputs derived from **Entity–Attribute–Relation (EAR)** knowledge graphs, standard LLM prompts, Chain-of-Thought (CoT) prompts, and ground-truth answers.  
The benchmark covers **576 tasks** spanning five reasoning types.

We propose a **symbolic–neural reasoning framework** that:
1. Converts multimodal inputs into EAR triplets.  
2. Composes them via a **Transition Algebra** to form verified symbolic traces (τ) with constraints (Γ).  
3. Embeds these traces as structured prompt preambles for **symbolic conditioning** during decoding.

This framework enables **interpretable and constraint-consistent reasoning** without external execution or model retraining.

---

## 📁 Repository Structure
```text
📁 /data
│
├── Generated_EAR_vs_LLM_Prompts.xlsx          # Full benchmark (EAR, standard LLM, CoT, Program-Aided, and data types)
├── Ablated.xlsx                               # Ablation study data
├── Experimental Result for GPT-4o.xlsx        # Raw accuracy, faithfulness, constraint satisfaction
├── Result analysis for GPT-4o.xlsx            # Aggregated and per-type summary
├── Experimental Result for ERNIE.xlsx         # Raw accuracy, faithfulness, constraint satisfaction
└── Result analysis for ERNIE.xlsx             # Aggregated and per-type summary
```

## Dataset
Tasks: 576 symbolic–neural reasoning samples (Types A–E)
Files: EAR triplets, algebraic traces (τ), and constraint sets (Γ)
Metrics: Accuracy, Faithfulness, Constraint Satisfaction Rate, Interpretability
All data are organized in Excel format for clarity and reproducibility.

## Example
Example: counting valid records in an Excel sheet.
Without symbolic constraints, GPT-4o incorrectly includes empty rows.
Our algebraic reasoning enforces ¬HeaderRow ∧ ¬EmptyRow, producing the correct verified trace and answer.

## Citation
@article{liu2025transition,
  title={Interpretable, Constraint-Aware LLM Reasoning via Transition Algebra over EAR Triplets},
  author={Liu, Pan; Li, Yihao; William Cheng-Chung Chu},
  journal={Science China Information Sciences},
  year={2025},
  note={submitted}
}

##📬 Contact
For questions or collaboration, please contact:
- Pan Liu – panl008@163.com  
- Yihao Li – yihao.li@ldu.edu.cn
- William Cheng-Chung Chu – cchu.william@gmail.com 
