---
title: 
permalink: /
author_profile: true
---

<div class="profile-hero">
  <h1>Shyam Sundar Debsarkar</h1>

  <h2>
    AI Research Scientist | Postdoctoral Scholar, Northwestern University | Ph.D., Computer Science
  </h2>

  <p>
    I build multimodal AI, foundation models, medical imaging,
    RAG, agentic AI, and generative AI systems for biomedical, scientific and enterprise applications.
  </p>

  <div class="hero-buttons">
    <a href="/cv/">Download CV</a>
    <a href="/publications/">Publications</a>
    <a href="/projects/">Projects</a>
    <a href="/contact/">Contact</a>
  </div>
</div>

## Research & Engineering Profile

**Primary Areas:** Multimodal AI, Computer Vision, Medical Imaging, Computational Pathology, Foundation Models, LLMs, VLMs, Agentic AI, RAG, Generative AI, Diffusion Models, TEM Image Analysis.

**Technical Stack:** Python, PyTorch, TensorFlow, OpenCV, scikit-learn, NumPy, Pandas, LangGraph, LangChain, FastAPI, FAISS, Pinecone, SentenceTransformers, Gradio, Docker, Git, AWS/Azure, HPC clusters with A100/V100/H100 GPUs.

**Experience:** PhD research in AI primarily focused on Biomedical and scientific applications, AI Graduate Research Assistant at Procter & Gamble, and 6+ years of combined software architecture and AI research experience.

---

## Selected Highlights

- Developed multimodal glioma classification using WSI and clinical data, achieving **AUC 0.967 / Accuracy 0.936**.
- Built **SpaDiffHis**, a sparse-point guided diffusion framework for histopathology image synthesis and paired mask generation.
- Developed an **LLM-guided multi-expert arbitration framework** for multimodal histopathology prediction, improving robustness and interpretability.
- Built a **lab-specific RAG / agentic AI platform** for scientific document retrieval, multi-step reasoning, and workflow support at P&G.
- Built a **label-free discovery method** that fuses embeddings from six foundation and vision-language models to find hidden patterns in large image collections without any labels (Neural Computing and Applications, 2026).
- As a **Postdoctoral Scholar at Northwestern University**, building **weakly supervised models on gigapixel images** that estimate region-level percentages across whole slides, using foundation-model embeddings on HPC clusters.
- Developed **DermPath AI Explorer**, an AI-assisted skin histopathology exploration tool using patch embeddings, clustering, UMAP, similarity search, and VLM/GPT-based morphology interpretation.
- Worked on **TEM image denoising, segmentation, and continual learning**, improving image clarity and analysis accuracy.

---

## Featured Work

### SpaDiffHis: Sparse-Point Guided Diffusion for Histopathology

A diffusion-based framework for generating realistic H&E histopathology images using sparse point-map conditioning. The system uses Stable Diffusion fine-tuning, contrastive feature preservation, and post-hoc mask generation to create paired synthetic images and segmentation masks.

**Keywords:** Diffusion Models, Histopathology, Synthetic Data, Sparse Point Conditioning, Contrastive Learning, Nuclei Segmentation.
**Links:** [Paper (IEEE JBHI)](https://doi.org/10.1109/JBHI.2026.3705191)

---

### Multi-Expert LLM-Guided Arbitration for Histopathology

A multimodal AI framework where multiple expert models analyze medical imaging data and an LLM-guided arbitration mechanism improves final decision-making. The goal is to improve robustness, interpretability, and reliability over single-model prediction.

**Keywords:** LLMs, Multi-Expert AI, Multimodal Learning, Histopathology, Arbitration, Interpretability.
**Links:** [Paper (CMIG)](https://doi.org/10.1016/j.compmedimag.2026.102704)

---

### Multimodal Glioma Classification

A biomedical AI pipeline combining whole-slide histopathology images and clinical information for glioma classification and mutation prediction. The work demonstrates strong multimodal fusion performance with **AUC 0.967 / Accuracy 0.936**.

**Keywords:** WSI, Clinical Fusion, Glioma, IDH1 Mutation, Multimodal AI, Medical Imaging.
**Links:** [Glioma subtype paper (IEEE Access)](https://ieeexplore.ieee.org/document/10946995) · [IDH1 mutation paper (CBM)](https://doi.org/10.1016/j.compbiomed.2024.108902)

---

### Agentic RAG Platform for Scientific Workflows

A retrieval-augmented AI platform for laboratory-specific scientific documents. The system integrates vector search, LLM reasoning, LangGraph/LangChain-based agentic workflow design, and FastAPI/Gradio interfaces for scientific question answering.

**Keywords:** RAG, Agentic AI, LangGraph, LangChain, FAISS, SentenceTransformers, FastAPI, Gradio.
**Links:** [GitHub](https://github.com/shyamTum/RAG-Based-Agentic-AI-Platform-for-Practical-Laboratory-Used)

---

### DermPath AI Explorer

An AI-assisted dermatopathology image exploration tool for unlabeled skin histopathology images. The system processes CZI/WSI images into patches, filters background regions, extracts CLIP/DINOv2 embeddings, visualizes UMAP clusters, performs similar-patch retrieval, and supports cautious VLM/GPT-based morphology interpretation.
**Links:** [GitHub](https://github.com/shyamTum/DermPath-AI-Explorer)

**Keywords:** Dermatopathology, CZI Images, CLIP, DINOv2, UMAP, Clustering, Similarity Search, VLM Interpretation.

