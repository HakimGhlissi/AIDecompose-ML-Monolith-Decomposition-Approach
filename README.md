# Decomposing ML-Based Monolithic Systems into Microservices Using LLMs and ML-Aware Architectural Patterns

This repository accompanies the research paper:  
**"A Pattern-Driven and LLM-Assisted Approach for Decomposing Monolithic ML-Based Systems into Microservices."**  
It includes the implementation code, embedding generation scripts, clustering analysis, and results related to our proposed decomposition pipeline.

---

## 🎯 Paper Objective

The goal of this research is to provide an automated and ML-aware approach for decomposing monolithic systems into microservices. Recognizing the complexity of ML workflows embedded in traditional monoliths, we leverage architectural design patterns specific to ML pipelines and harness the capabilities of Large Language Models (LLMs) and semantic embeddings to identify, segment, and restructure ML components as standalone microservices.

---

# ⚙️ Methodology Overview

This project automates the **decomposition of a monolithic ML system** into microservice candidates by combining **LLM-based classification**, **code embeddings**, and **density-based clustering**.

![Methodology Overview](./General%20Pipeline%20Overview.jpg)

---

## 1️⃣ LLM-Based Layered Architecture & ML Pipeline Classification

Large Language Models (LLMs) classify each class along two dimensions:

- **Horizontal decomposition** – maps classes into architectural layers (User, Logic, Data).
- **Vertical decomposition: ML pipeline stages** – separates ML-specific classes from non-ML ones, further tags ML classes as Preprocessing, Training & Evaluation, or Deployment & Monitoring.

This results in a labeled view of the monolith’s components.

---

## 2️⃣ Code Embedding Representation

Each identified class is converted into a high-dimensional semantic vector using pretrained models.  
Embeddings capture both **syntax** and **contextual semantics**, producing a rich feature matrix informed by architectural classification.

---

## 3️⃣ Clustering & Microservice Candidate Detection

We apply **HDBSCAN** (density-based clustering) on the embedding matrix to group related classes:

- Each cluster corresponds to a **potential microservice**.
- Clusters are validated against ML architectural principles to ensure they align with functional modules.

This pipeline delivers a data-driven, ML-aware map of microservice candidates.

---

## 🧪 Case Study Description

Our method was evaluated on two ML-based monolithic systems:

- **Asparagus**: An open-source Python-based application that includes ML-driven decision logic.
- **Stock and News Prediction System**: A proprietary system combining C# and Python components to predict market trends based on financial news.
- **Java text analyzer**: with 101 classes
Each system contains diverse components such as data processing modules, predictive models, and supporting infrastructure, providing realistic evaluation scenarios for our decomposition pipeline.

---

## 📊 Evaluation

To ensure robust validation:

- **Ground Truth Construction**: Two expert developers manually analyzed and annotated both systems, iterating over several review rounds to reach a consensus on ML component boundaries and their microservice suitability.
- **Evaluation Metrics**:
  - *Classification Accuracy*: Measures how effectively the LLM categorized each class into the correct architectural layer or ML pipeline stage.
  - *Structural Quality*: Assesses cohesion, coupling, and boundary clarity in the resulting microservice clusters.

The results confirm that our method reliably isolates ML components and produces modular decompositions aligned with the logical boundaries of ML workflows.

---

## ✅ Conclusion

This work demonstrates a novel and effective strategy for decomposing ML-centric monolithic systems into microservices. By combining LLM-based architectural analysis, semantic code embeddings, and unsupervised clustering:

- ML pipeline components are correctly identified and modularized.
- The decomposition supports system scalability, fault isolation, and maintainability.
- The resulting architecture aligns with ML-specific design patterns, easing operational and lifecycle management.

---

## 📁 Repository Structure

- `Ground Truth/`: Example classes encoding using the different LLMs.  
- `Partitions/`: Partitions generated
