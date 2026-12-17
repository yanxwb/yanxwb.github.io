---
permalink: /
title: "About Yanbo Wang"
excerpt: "Yanbo Wang is a Ph.D. student at Peking University working on foundation models for structured data and graph learning."
author_profile: true
redirect_from:
  - /about/
  - /about.html
  - /cv/
  - /resume
---

I'm Yanbo Wang (王彦博), a Ph.D. student at the Institute for Artificial Intelligence, Peking University, advised by [Prof. Muhan Zhang](https://muhanzhang.github.io/).

I work on **foundation models for structured data**, especially relational databases. I also study how graph neural networks behave in practice and how to automate feature discovery across related tables.

I studied computer science in the Honors Science Program at Xi'an Jiaotong University, where I was a member of the [ICPC team](https://board.xjtuicpc.com/) and [LuD Lab](https://luoundergradxjtu.github.io/).

## Education

- **Ph.D. in Computer Science**, Peking University <span class="degree-dates">(2023–2028, expected)</span>
- **B.Eng. in Computer Science**, Xi'an Jiaotong University <span class="degree-dates">(2019–2023)</span>
- **Special Class for the Gifted Young (少年班)**, Xi'an Jiaotong University <span class="degree-dates">(2017–2019)</span>

## Publications

<div class="publication-groups" markdown="1">

### Foundation Models for Structured Data

#### [Relational In-Context Learning via Synthetic Pre-training with Structural Prior](https://arxiv.org/abs/2603.03805) [ICML 2026]

**Yanbo Wang**, Jiaxuan You, Chuan Shi, Muhan Zhang

RDB-PFN learns to make predictions on new databases through in-context learning. We pretrain it entirely on synthetic databases generated from a prior over relational structures and table contents.

#### [Griffin: Towards a Graph-Centric Relational Database Foundation Model](https://arxiv.org/abs/2505.05568) [ICML 2025] · [Workshop version](https://openreview.net/forum?id=HNKZJJ8xQV)

**Yanbo Wang**, Xiyuan Wang, Quan Gan, Minjie Wang, Qibin Yang, David Wipf, Muhan Zhang

This paper introduces Griffin, a novel graph-based foundation model that successfully tackles complex relational databases, showing strong predictive performance and transfer learning through its unified data handling, specialized graph neural network, and effective multi-stage pretraining.

#### [GILT: An LLM-Free, Tuning-Free Graph Foundational Model for In-Context Learning](https://arxiv.org/abs/2510.04567) [GFM Workshop at ICML 2026, Oral]

Weishuo Ma, **Yanbo Wang**, Xiyuan Wang, Lei Zou, Muhan Zhang

GILT uses in-context examples to classify nodes, edges, and entire graphs without relying on an LLM or fine-tuning on each new graph.

### Graph Learning: Methods and Empirical Analysis

#### [Reconsidering the Performance of GAE in Link Prediction](https://arxiv.org/abs/2411.03845) [CIKM 2025 Best Full Paper]

Weishuo Ma, **Yanbo Wang**, Xiyuan Wang, Muhan Zhang

This paper reevaluates the performance of Graph Autoencoders for link prediction, showing that with proper hyperparameter tuning, orthogonal embeddings, and linear propagation, a simple GAE can match SOTA GNNs in accuracy while being more efficient.

#### [Efficient Neural Common Neighbor for Temporal Graph Link Prediction](https://arxiv.org/abs/2406.07926) [LoG 2025 Oral]

Xiaohui Zhang\*, **Yanbo Wang\***, Xiyuan Wang, Muhan Zhang

TNCN updates each node's neighbor history as interactions arrive and uses multi-hop common neighbors to predict links in temporal graphs.

#### [An Empirical Study of Realized GNN Expressiveness](https://arxiv.org/abs/2304.07702) [ICML 2024]

**Yanbo Wang**, Muhan Zhang

This study investigates the capabilities of realized graph neural networks (GNNs), providing insights beyond the general GNN function space.

### Relational Learning Systems

#### [StepRel: Efficient Relational Feature Search beyond Full Interaction History](https://openreview.net/forum?id=oyWlFKtCpZ) [ICLR 2027]

**Yanbo Wang**, Muhan Zhang

StepRel selectively reuses validation feedback to guide iterative refinement of relational features without retaining the full interaction history.

#### [4DBInfer: A 4D Benchmarking Toolbox for Graph-Centric Predictive Modeling on Relational DBs](https://arxiv.org/abs/2404.18209) [NeurIPS 2024]

Minjie Wang\*, Quan Gan\*, David Wipf, Zhenkun Cai, Ning Li, Jianheng Tang, Yanlin Zhang, Zizhao Zhang, Zunyao Mao, Yakun Song, **Yanbo Wang**, Jiahang Li, Han Zhang, Guang Yang, Xiao Qin, Chuan Lei, Muhan Zhang, Weinan Zhang, Christos Faloutsos, Zheng Zhang

4DBInfer provides a unified framework for benchmarking predictive models across relational datasets and tasks.

#### [TwiBot-22: Towards Graph-Based Twitter Bot Detection](https://twibot22.github.io/) [NeurIPS 2022]

Shangbin Feng\*, Zhaoxuan Tan\*, Herun Wan\*, Ningnan Wang\*, Zilong Chen\*, Binchi Zhang\*, Qinghua Zheng, Wenqian Zhang, Zhenyu Lei, Shujie Yang, Xinshun Feng, Qingyue Zhang, Hongrui Wang, Yuhan Liu, Yuyang Bai, Heng Wang, Zijian Cai, **Yanbo Wang**, Lijing Zheng, Zihan Ma, Jundong Li, Minnan Luo

A comprehensive benchmark for detecting Twitter bots using graph-based approaches.

### Other Publications

#### [TabDLM: Free-Form Tabular Data Generation via Joint Numerical-Language Diffusion](https://arxiv.org/abs/2602.22586) [NeurIPS 2026]

Donghong Cai, Jiarui Feng, **Yanbo Wang**, Da Zheng, Yixin Chen, Muhan Zhang

#### [Position: How Can Graphs Help Large Language Models?](https://doi.org/10.1007/s11704-026-51651-6) [FCS 2026]

Xiyuan Wang, Yi Hu, **Yanbo Wang**, Chuan Shi, Muhan Zhang

#### [SAGE: A Self-Evolving Agentic Graph-Memory Engine for Structure-Aware Associative Memory](https://arxiv.org/abs/2605.12061) [arXiv 2026]

Juntong Wang, Haoyue Zhao, Guanghui Pan, Xiyuan Wang, **Yanbo Wang**, Qiyan Deng, Muhan Zhang

</div>

## Research Experience
{: #experience}

### MuLab @ Peking University (PKU)

- Research on foundation models for structured data and relational learning.
- **Supervisor:** Prof. [Muhan Zhang](https://muhanzhang.github.io/)
- **Dates:** September 2022 – Present

### Amazon AI Lab, Shanghai

- **Research Intern** (remote). Developed Griffin (ICML 2025) and contributed to 4DBInfer (NeurIPS 2024).
- **Supervisors:** Prof. [Muhan Zhang](https://muhanzhang.github.io/) and Applied Scientist [Minjie Wang](https://jermainewang.github.io)
- **Dates:** November 2023 – July 2025

### Luo Lab Undergraduate Division ([LuD Lab](https://luoundergradxjtu.github.io/)) @ Xi'an Jiaotong University (XJTU)

- **Undergraduate Research Intern**. Worked on graph learning for social networks and contributed to [TwiBot-22](https://twibot22.github.io/).
- **Supervisor:** Prof. [Minnan Luo](https://gr.xjtu.edu.cn/en/web/minnluo/home)
- **Dates:** February 2022 – September 2022

### Summer Workshop, School of Computing @ National University of Singapore (NUS)

- Attended lectures on Visual Computing and developed a traffic sign recognition pipeline.
- **Supervisor:** Prof. Terence Sim
- **Dates:** May 2021 – August 2021
