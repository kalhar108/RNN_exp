# 🧠 Deep Learning Assignment Collection

Welcome to the **Deep Learning Assignment Series** — a curated set of hands-on notebooks covering some of the most important architectures and breakthroughs in modern Artificial Intelligence.

This repository is designed for:
- Students learning Deep Learning
- Researchers exploring modern architectures
- Developers transitioning into AI/ML
- Anyone wanting practical intuition behind state-of-the-art models

The assignments focus heavily on:
- Visual intuition
- Mathematical understanding
- PyTorch implementations
- Step-by-step explanations
- Real-world deep learning workflows

---
# Colab Links:
- 1. https://drive.google.com/file/d/1mOImVS1KcjpIFESouEemLeiN-Y-l4Whj/view?usp=sharing
- 2. https://colab.research.google.com/drive/1maX5CEu7MlsLX3xvLW4ODdZ1Q1rV8zyG?usp=sharing
- 3. https://drive.google.com/file/d/1uGPf1pUz_P0JIlpBqcPOJyHikmvO8uV2/view?usp=sharing
- 4. https://drive.google.com/file/d/1IQp0RU4w7DXRKlLITyYgYFLMntFvrvdx/view?usp=sharing

# Video Links:
- 1. https://www.loom.com/share/f9137370ca9a4c0bb91e2f660ee646cb
- 2. https://www.loom.com/share/1cb518695f7b40129bc5f0bf52d67dd7
- 3. https://www.loom.com/share/766ca9d01ff1432ba2603b608f6394f3
- 4. https://www.loom.com/share/08680fe052ba4686bb48185123fef9ba

# 📚 Repository Overview

This repository contains four major notebook assignments:

| Assignment | Topic | Difficulty |
|---|---|---|
| Assignment 1 | Graph Neural Networks Fundamentals | Intermediate |
| Assignment 2 | 10 Years of Deep Learning in NLP | Beginner → Advanced |
| Assignment 3 | RNN → LSTM → GRU → WaveNet | Intermediate |
| Assignment 4 | Vision Transformers & Modern Computer Vision | Intermediate → Advanced |

Each notebook is structured like a mini-course with:
- Theory
- Visual explanations
- Code walkthroughs
- Practical implementations
- Exercises and experiments

---

# 📂 Assignment 1 — Graph Neural Networks Fundamentals

## 📄 Notebook
`final_gnn_fundamentals_tutorial.ipynb`

---

## 📖 Description

This assignment introduces the fascinating world of **Graph Neural Networks (GNNs)**.

Unlike images or text, many real-world systems are naturally represented as **graphs**:
- Social networks
- Molecular structures
- Citation networks
- Recommendation systems
- Transportation systems
- Knowledge graphs

Traditional deep learning struggles with graph-structured data because graphs:
- Have variable sizes
- Lack fixed ordering
- Require relational reasoning

This notebook builds Graph Neural Networks from first principles and gradually introduces:
- Graph structures
- Graph representations
- Message passing
- Graph Convolutional Networks (GCNs)

The notebook focuses heavily on intuition before implementation.

---

## 🧩 Topics Covered

### Graph Theory Basics
- Nodes and edges
- Directed vs undirected graphs
- Weighted graphs
- Bipartite graphs
- Cyclic vs acyclic graphs

### Graph Representations
- Adjacency matrices
- Edge lists
- Adjacency lists
- COO format

### Node Features
- Feature matrices
- Graph embeddings
- Feature propagation

### Message Passing
- Neighborhood aggregation
- Information propagation
- Local graph structure learning

### Graph Convolutional Networks (GCNs)
- GCN mathematics
- Normalized adjacency matrices
- Feature aggregation
- Layer-wise propagation

### Practical Deep Learning
- Building GCNs in NumPy
- Building GCNs in PyTorch
- Node classification tasks

---

## 🎯 Learning Outcomes

After completing this assignment, you will:
- Understand how graph data differs from regular data
- Learn how modern GNNs work internally
- Implement graph convolutions from scratch
- Understand message passing networks
- Work with graph datasets in PyTorch

---

## 🛠 Technologies Used

- Python
- NumPy
- PyTorch
- NetworkX
- Matplotlib
- PyTorch Geometric

---

# 📂 Assignment 2 — 10 Years of Deep Learning in NLP

## 📄 Notebook
`final_nlp_deep_learning_10_years_tutorial.ipynb`

---

## 📖 Description

This notebook is a complete journey through the evolution of **Natural Language Processing (NLP)** over the last decade.

It starts from the basics:
- Tokenization
- Word embeddings
- Sequential models

And progresses all the way to:
- Transformers
- BERT
- GPT
- RLHF
- ChatGPT

The assignment explains how machines convert human language into numerical representations and how modern language models understand context and semantics.

This notebook is highly visual and beginner-friendly while still covering advanced modern concepts.

---

## 🧩 Topics Covered

### Tokenization
- Character-level tokenization
- Word tokenization
- Subword tokenization
- Byte Pair Encoding (BPE)

### Word Embeddings
- Vector representations
- Semantic similarity
- Word analogy arithmetic
- Cosine similarity

### Sequence Models
- Recurrent Neural Networks
- Long Short-Term Memory (LSTM)
- Gated Recurrent Units (GRU)

### Attention Mechanisms
- Encoder-decoder models
- Attention scoring
- Context vectors

### Transformers
- Self-attention
- Multi-head attention
- Positional encoding

### Large Language Models
- BERT
- GPT
- T5
- XLNet

### Human Alignment
- RLHF
- InstructGPT
- Hallucination problems
- ChatGPT systems

---

## 🎯 Learning Outcomes

After completing this assignment, you will:
- Understand the evolution of NLP systems
- Learn how embeddings represent meaning
- Understand transformers and attention
- Learn how modern LLMs function
- Understand GPT and BERT architectures

---

## 🛠 Technologies Used

- Python
- NumPy
- PyTorch
- Transformers
- Matplotlib
- Seaborn

---

# 📂 Assignment 3 — RNN → LSTM → GRU → WaveNet

## 📄 Notebook
`final_rnn_lstm_gru_wavenet_zero_to_hero.ipynb`

---

## 📖 Description

This assignment focuses entirely on **sequence modeling architectures**.

Sequential data appears everywhere:
- Text
- Speech
- Audio
- Time-series
- DNA
- Sensor streams

The notebook explains why traditional feedforward neural networks fail on sequential data and introduces specialized architectures that can process temporal dependencies.

The notebook gradually evolves through:
1. Vanilla RNNs
2. LSTMs
3. GRUs
4. WaveNet

Everything is implemented using PyTorch with detailed explanations.

---

## 🧩 Topics Covered

### Sequential Data
- Why order matters
- Temporal dependencies
- Context windows

### Vanilla RNNs
- Hidden states
- Recurrence
- Sequence processing

### Vanishing Gradient Problem
- Exploding gradients
- Long-term dependency issues

### LSTMs
- Memory cells
- Forget gates
- Input gates
- Output gates

### GRUs
- Reset gates
- Update gates
- Simplified gating mechanisms

### Deep Sequence Modeling
- Stacked RNNs
- Bidirectional RNNs
- Gradient clipping

### WaveNet
- Dilated convolutions
- Causal convolutions
- Audio generation

### Character-Level Language Modeling
- Text generation
- Sequence prediction
- Sampling strategies

---

## 🎯 Learning Outcomes

After completing this assignment, you will:
- Understand recurrent neural networks deeply
- Learn how LSTMs solve memory issues
- Understand GRUs and gated architectures
- Learn sequence generation
- Build text generation systems

---

## 🛠 Technologies Used

- Python
- PyTorch
- NumPy
- Matplotlib

---

# 📂 Assignment 4 — Vision Transformers & Modern Computer Vision

## 📄 Notebook
`final_vision_transformers_tutorial.ipynb`

---

## 📖 Description

This assignment explores the revolutionary shift from CNNs to **Vision Transformers (ViTs)** in computer vision.

Transformers originally succeeded in NLP, but modern research proved they can also outperform CNNs on image tasks.

This notebook explores:
- Self-attention in vision
- Patch embeddings
- Vision Transformers
- CLIP
- DINOv2
- Segment Anything Model (SAM)

The assignment explains how images can be treated like sequences of patches, similar to words in NLP.

---

## 🧩 Topics Covered

### Attention Mechanisms
- Query, Key, Value
- Self-attention
- Scaled dot-product attention

### Multi-Head Attention
- Parallel attention heads
- Feature learning
- Attention visualization

### Vision Transformers (ViT)
- Patch embeddings
- Positional encodings
- Transformer encoders

### CLIP
- Vision-language models
- Contrastive learning
- Zero-shot learning

### DINO & DINOv2
- Self-supervised learning
- Representation learning

### Segment Anything Model (SAM)
- Promptable segmentation
- Foundation models for vision

### Modern Vision Systems
- Hybrid architectures
- Transformer scaling
- Vision-language alignment

---

## 🎯 Learning Outcomes

After completing this assignment, you will:
- Understand transformer-based vision systems
- Learn how ViTs process images
- Understand attention in computer vision
- Learn modern self-supervised learning
- Explore state-of-the-art vision architectures

---

## 🛠 Technologies Used

- Python
- PyTorch
- TorchVision
- NumPy
- Matplotlib

---

# 🚀 Installation

Install the required dependencies:

```bash
pip install torch torchvision numpy matplotlib seaborn networkx transformers scikit-learn
```

Additional dependencies for Graph Neural Networks:

```bash
pip install torch-geometric scipy
```

---

# ▶️ Running the Assignments

You can run these notebooks using:
- Jupyter Notebook
- VS Code
- Google Colab

Recommended setup:
- Python 3.10+
- CUDA-enabled GPU
- 8GB+ RAM

---

# 🧪 Suggested Workflow

For the best learning experience:

1. Read the theory sections carefully
2. Run every code cell sequentially
3. Visualize outputs and plots
4. Modify hyperparameters
5. Experiment with architectures
6. Train models yourself
7. Compare results across notebooks

---

# 🎓 Educational Goals

This assignment collection aims to help learners:
- Build intuition for modern deep learning
- Understand state-of-the-art AI systems
- Learn practical PyTorch engineering
- Connect theory with implementation
- Explore modern research ideas

---

# 📚 Recommended Learning Order

## Beginner Path
1. NLP Assignment
2. Sequence Models Assignment
3. Vision Transformers
4. Graph Neural Networks

## Intermediate Path
1. Sequence Models
2. Transformers
3. Vision Transformers
4. GNNs

## Research-Oriented Path
1. Vision Transformers
2. GNNs
3. Advanced NLP
4. Foundation Models

---

# 🌟 Key Features of This Repository

✅ Beginner-friendly explanations

✅ Visual learning approach

✅ Step-by-step coding tutorials

✅ Modern AI architectures

✅ PyTorch implementations

✅ Hands-on experimentation

✅ Research-inspired assignments

✅ Real-world applications

---

# 🧠 Final Notes

These assignments were designed to bridge the gap between:
- Theory and implementation
- Beginner intuition and advanced systems
- Academic concepts and practical engineering

The notebooks emphasize:
- Clarity
- Visualization
- Practical coding
- Mathematical intuition
- Real-world relevance

Whether you're preparing for:
- AI research
- ML engineering
- Graduate coursework
- Interviews
- Personal projects

These assignments provide a strong modern foundation in deep learning.

---

# 📜 License

This repository is intended for educational purposes.

---

# 🙌 Acknowledgments

Inspired by:
- Modern Deep Learning research papers
- PyTorch ecosystem
- Open-source AI education
- Transformer research breakthroughs
- Graph Neural Network literature
- Computer Vision research communities

---
