# NLP-MultiModel-AI-RoadMap

```

  From a single token to a model that sees and speaks.
  22 lectures. 4 months. Every one derived by hand,
  rebuilt from scratch, then tested on a real task.

  author    : Imad Saeed  
  started   : 2026-08-11
  finished  : 2026-12-17
  stack     : Python, PyTorch, Hugging Face, Colab, Kaggle
  roadmap   : public on Notion (link below)
```

---

## The idea

Most roadmaps tell you what to watch. This one is different: **I wrote it myself**, and every lecture in it is something I had to earn.

The rule I followed for every topic:

```
 derive it  -->  build it from scratch  -->  use the built-in tool  -->  ship a downstream task
   (math)            (raw code)               (library version)             (real project)
```

I do not consider a model understood until I can write its equations, code it without a library, and then explain why the library version behaves the way it does.

---

## Read the roadmap

The complete database is public. Each row holds the lecture title, its tag, its status, and a link to the Colab or Kaggle notebook.

**[Open the roadmap on Notion](https://eastern-windshield-a06.notion.site/3b9f09bbdeec804db29de52259dd97bd?v=3b9f09bbdeec807e836f000ca07b9aa0&source=copy_link)**

Tags used in the database:

| Tag | What it means |
|-----|---------------|
| Math & Theory & Code | Equations, intuition, and a from-scratch implementation |
| Project | A downstream task solved with practical, built-in tools |
| Theory & Project | A theory lecture that ends in a full pipeline (the capstone) |

---

## The path at a glance

```
tokens --> embeddings --> RNN / LSTM / GRU --> Seq2Seq + attention
                                                      |
                                                      v
        multimodal fusion <-- ViT <-- GPT <-- BERT <-- Transformer block
                |
                v
        image captioning capstone --> benchmarking and optimization
```

| Metric | Count |
|--------|-------|
| Total entries | 22 |
| Math & Theory & Code | 13 |
| Downstream projects | 8 |
| Theory & Project (capstone) | 1 |
| Duration | Aug 11 to Dec 17, 2026 |

---

## Lecture log

### Stage 1: Language basics (Aug to Sep)

| # | Entry | Type |
|---|-------|------|
| 01 | Subword Tokenization & Advanced Preprocessing | Math & Theory & Code |
| 02 | Custom Embedding and Vector Space Dynamics | Math & Theory & Code |
| 03 | Downstream Task 1: POS Tagging | Project |
| 04 | Recurrent Deep Learning (LSTM, GRU) | Math & Theory & Code |
| 05 | Downstream Task 2: Sentiment Analysis | Project |
| 06 | Downstream Task 3: NER | Project |

### Stage 2: Sequences and attention (Nov)

| # | Entry | Type |
|---|-------|------|
| 07 | Seq2Seq Architectures & Cross Attention Mechanics | Math & Theory & Code |
| 08 | Downstream Task: NMT | Project |

### Stage 3: The Transformer era (Nov to Dec)

| # | Entry | Type |
|---|-------|------|
| 09 | Transformer Foundations: Multi-Head Self-Attention | Math & Theory & Code |
| 10 | Full Transformer Block & Layer Normalization | Math & Theory & Code |
| 11 | Decoding Strategies & Evaluation Metrics | Math & Theory & Code |
| 12 | Downstream Task: ANMT | Project |
| 13 | BERT (Autoencoding Models) | Math & Theory & Code |
| 14 | Downstream Task: NER | Project |
| 15 | Autoregressive Models (GPT) & Inference Optimization | Math & Theory & Code |
| 16 | PEFT & Parameter Efficiency | Math & Theory & Code |

### Stage 4: Vision meets language (Dec)

| # | Entry | Type |
|---|-------|------|
| 17 | Vision Transformers (ViT) | Math & Theory & Code |
| 18 | Downstream Task: CL | Project |
| 19 | Cross-Modal Attention & Multimodal Fusion | Math & Theory & Code |
| 20 | Capstone Theory: Full Image Captioning Pipeline | Theory & Project |
| 21 | Benchmark, Optimization | Math & Theory & Code |
| 22 | Downstream Task: Real Model Optimization & Benchmarking | Project |

---

## Screenshots of the database

Part 1: tokenization to NMT
![Roadmap part 1](Images/Screenshot%202026-12-18%20194636.png)

Part 2: Transformers, BERT, GPT, PEFT
![Roadmap part 2](Images/Screenshot%202026-12-18%20194613.png)

Part 3: ViT, fusion, captioning, benchmarking
![Roadmap part 3](Images/Screenshot%202026-12-18%20194649.png)

---

## If you want to learn from this

Treat the roadmap as a study protocol, not a reading list.

```
for each lecture in roadmap (oldest first):
    1. read the math section; close it
    2. try to derive the key equation on paper
    3. try to code the core idea yourself, no libraries
    4. open my notebook and compare, line by line
    5. run the built-in version and compare the outputs
    6. when a Project row appears, solve it before opening it
```

Practical notes:

- **Order matters.** Sort the Notion table by created time. Each lecture leans on the one before it.
- **Projects are checkpoints.** If a downstream task feels impossible, go back one lecture, not forward.
- **Copy the notebooks.** Open them in Colab or Kaggle, then change something and see what breaks.
- **Before you start:** basic Python and PyTorch, plus linear algebra, calculus, and probability at an introductory level.

---

## What comes next

Computer vision in more depth, then reinforcement learning, generative AI, and agentic AI.

---

## Contact

Imad Saeed
GitHub: [ImadSaeed](https://github.com/ImadSaeed)
Linkedln: [Imad Saeed](https://www.linkedin.com/in/imad-saeed-4633b8299/) 
Email: imadsaeedcash@gmail.com

If this roadmap helps you, star the repository and share it with someone who wants to learn the deep way.
