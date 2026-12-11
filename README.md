# arXiv Papers Bot 🤖

This repository automatically fetches and displays relevant papers from arXiv based on configured criteria.

## RSS Vercel Deployment [![An example of deployed RSS Server using vercel](https://img.shields.io/badge/Deployed-Example-blue)](https://arxiv.tachicoma.top/)

You can click this to deploy yours 

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/maydomine/arxiv_rss_bot)
## 📊 Statistics

- **Last Updated**: 2026-12-11 22:19:56 UTC
- **Total Papers Found**: 30
- **Categories Monitored**: cs.AI, cs.CL, cs.DC, cs.LG, cs.AR

## 📚 Recent Papers

### 1. [KVCC: Compiling KV Cache Optimizations into Production Inference Engines](https://arxiv.org/abs/2612.16243v1)

**Authors**: Yuyang Huang, Yuhan Liu, Rui Zhang, Junchen Jiang  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 100.5  
**Type**: new  
**ArXiv ID**: 2612.16243v1  

#### Abstract
KV cache optimizations, i.e., methods that modify the shape, data type, or content of the KV cache of LLMs, show large throughput gains and latency reductions in their research prototypes, yet they rarely make their way into production serving engines (e.g., vLLM, SGLang). The reason is twofold. Fir...

---

### 2. [LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers](https://arxiv.org/abs/2612.17080v1)

**Authors**: Jiayu Qin, Shipeng Bai, You Wu, Hong Liu, Xili Wang, Pingwei Sun, Jianchao Tan, Jiacheng Li, He Zhang, Yifan Lu, Jiaqi Zhang, Kefeng Zhang, Yuchen Xie, Xunliang Cai  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 75.5  
**Type**: new  
**ArXiv ID**: 2612.17080v1  

#### Abstract
Looped Transformers deepen computation without adding parameters by iterating a shared block of layers across $R$ rounds, yet running every prompt token through all $R$ rounds inflates time to first token while per-round KV caches limit multi-turn concurrency. Existing remedies either share KV witho...

---

### 3. [APRO-MoE: Adaptive Precision Offloading for Efficient SSD-backed MoE Serving](https://arxiv.org/abs/2612.16084v1)

**Authors**: Wei Xiong, Jie Zhang, Zitao Wang, Yang Tian, Weihang Ouyang  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 70.5  
**Type**: new  
**ArXiv ID**: 2612.16084v1  

#### Abstract
When the expert weights of a mixture-of-experts (MoE) model exceed the combined capacity of CPU and GPU memory, uniformly lowering their precision can degrade model quality, while loading whole experts from SSD on demand can stall inference. The latter problem is particularly pronounced during prefi...

---

### 4. [CoRoll: Fast and Memory-Efficient Mixed-Version Rollout for Asynchronous RL Post-Training](https://arxiv.org/abs/2612.16393v1)

**Authors**: Zhiqiang Tan, Sijie Wang, Wenxiang Lin, Shaohuai Shi  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 70.0  
**Type**: new  
**ArXiv ID**: 2612.16393v1  

#### Abstract
Reinforcement learning (RL) post-training alternates between generating response trajectories during rollout and updating policy weights from completed trajectories. In asynchronous RL, new policy versions arrive while long-tailed trajectories from older versions are still decoding in shrinking batc...

---

### 5. [Let the Weak Judge: Annotation-Free Process Rewards for Multimodal E-commerce Relevance](https://arxiv.org/abs/2612.16666v1)

**Authors**: Hongjie Zheng, Jiahao Chao, Zhiqiang Liu, Yan Shao, Jilong Wang, Shi Qiu, Yang Luo, Ping Yi  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 63.5  
**Type**: new  
**ArXiv ID**: 2612.16666v1  

#### Abstract
Outcome-only reinforcement learning can improve final-label accuracy without making discriminative multimodal reasoning evidence-grounded. In tasks with a small label space, GRPO can exploit lexical shortcuts and fabricate forced associations: rhetorically plausible links that reach a target label w...

---

### 6. [Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles](https://arxiv.org/abs/2612.15943v1)

**Authors**: Amirhossein Abaskohi, Yuhang He, Neel Joshi, Peter West, Giuseppe Carenini, Vibhav Vineet  
**Category**: cs.CL  
**Published**: 2026-12-11  
**Score**: 54.0  
**Type**: new  
**ArXiv ID**: 2612.15943v1  

#### Abstract
Vision-language agents solve long-horizon visual puzzles better when they reason before acting, but explicit reasoning incurs thousands of tokens per move, and fine-tuning agents to write out their reasoning generalizes poorly. Latent reasoning is far cheaper, yet it is unclear what latent steps sho...

---

### 7. [Outlier-Preserved Quantization for Speculative Decoding](https://arxiv.org/abs/2612.16478v1)

**Authors**: Ziyang Ma, Zihong Zhang, Zuchao Li, Baoyuan Qi  
**Category**: cs.CL  
**Published**: 2026-12-11  
**Score**: 44.0  
**Type**: new  
**ArXiv ID**: 2612.16478v1  

#### Abstract
Quantizing a draft model reduces its execution cost but can lower speculative acceptance, offsetting the benefit of faster drafting. We propose OPQSpec, an acceptance-oriented quantization framework for speculative decoding. OPQSpec combines activation-weighted reconstruction, cosine similarity, and...

---

### 8. [MEMO: Memory-Guided Error Momentum for Prompt Optimization in Long-Context Reasoning](https://arxiv.org/abs/2612.15968v1)

**Authors**: Hang Li, Yichi Zhang, Chenyang Zhu, Anoop Kumar, Daben Liu  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 42.5  
**Type**: new  
**ArXiv ID**: 2612.15968v1  

#### Abstract
While automatic prompt optimization (APO) provides a powerful framework for test-time learning, extending it to long-context reasoning (LCR) introduces new optimization challenges. The substantially increased context length makes joint reflection over large batches impractical, forcing existing appr...

---

### 9. [Enhancing Reinforcement Learning for Autonomous Driving with Outcome-Related Reward Shaping](https://arxiv.org/abs/2612.16215v1)

**Authors**: Siyuan Chen, Lei Ma  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 42.0  
**Type**: new  
**ArXiv ID**: 2612.16215v1  

#### Abstract
Designing effective reward functions for autonomous driving remains a major challenge since high-level human driving concepts are difficult to translate into precise numerical signals. While current approaches attempt to address this using expert-designed rewards or semantic signals from language mo...

---

### 10. [Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks](https://arxiv.org/abs/2612.16402v1)

**Authors**: Zeshen Li, Fangming Zhao, Zihan Chen, Yanli Yuan, Chao Xu, Jihong Park, Tony Q. S. Quek, Howard H. Yang  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 37.5  
**Type**: new  
**ArXiv ID**: 2612.16402v1  

#### Abstract
Key-value (KV) cache sharing enables on-device large language models (LLMs) to improve inference accuracy by reusing latent representations from a more capable LLM at a base station. However, serving diverse request from multiple clients incurs heterogeneous communication and computation costs with ...

---

### 11. [How to Train a Frontier LLM-based ASR Model](https://arxiv.org/abs/2612.15931v1)

**Authors**: Shiladitya Dutta, Zakaria Aldeneh, Shaoen Qin, Loren Lugosch, Zijin Gu, Tatiana Likhomanenko  
**Category**: cs.CL  
**Published**: 2026-12-11  
**Score**: 33.5  
**Type**: new  
**ArXiv ID**: 2612.15931v1  

#### Abstract
Public Automatic Speech Recognition (ASR) leaderboards are dominated by systems that attach an acoustic encoder to a pre-trained large language model (LLM). These models' training stages mirror those of LLMs: pre-training, supervised fine-tuning (SFT), and reinforcement learning (RL). Yet progress i...

---

### 12. [Module Map-Assisted Double Metric Learning for Graph Construction in Graph Neural Network-Based Particle Tracking](https://arxiv.org/abs/2612.15804v1)

**Authors**: Chikara Oe, Jay Chan, Xiangyang Ju, Paolo Calafiura  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 33.0  
**Type**: new  
**ArXiv ID**: 2612.15804v1  

#### Abstract
Graph neural network-based pipelines have emerged as a prominent approach for particle tracking at the High-Luminosity Large Hadron Collider. They typically consist of three stages: graph construction, edge classification, and graph segmentation. Two complementary approaches are used for graph const...

---

### 13. [Calibrated on Average, Biased for the Class: Peer-Informed Recalibration of Knowledge-Tracing Forecasts](https://arxiv.org/abs/2612.17188v1)

**Authors**: Diaoxuan (Nora),  He, Enqi Dai, Zeyu Lei  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 33.0  
**Type**: new  
**ArXiv ID**: 2612.17188v1  

#### Abstract
Knowledge-tracing models are called calibrated when their forecasts match outcomes over all responses pooled. We show that this hides errors that classmates share. For six model families on two platforms, forecasts that are calibrated in the pool are too high for some classes and too low for others:...

---

### 14. [QuadGlyph-JEPA: Visual Market Encodings, Matched Pretraining Controls, and an Empirical Test of Target Alignment on Listed Equities](https://arxiv.org/abs/2612.16795v1)

**Authors**: Mohan Reddy  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 32.5  
**Type**: new  
**ArXiv ID**: 2612.16795v1  

#### Abstract
Near a trailing price high, a stock may be absorbing supply ahead of a sustained breakout or forming a thin-liquidity bull trap, and scalar indicators often score the two alike. Joint-embedding predictive architectures (JEPAs) promise to separate such regimes, but whether their context-target alignm...

---

### 15. [Membrane Intelligence | Heart QC and DIWER: Architecture Level Hallucination Control Through Deterministic Governance, Evidence Reasoning, and Auditable Large Language Models](https://arxiv.org/abs/2612.17197v1)

**Authors**: Cristian Rodriguez Albagli, Brianna Mitchell, Mugdha Daftardar, Hardik Kolisetty  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 32.0  
**Type**: new  
**ArXiv ID**: 2612.17197v1  

#### Abstract
Large Language Models remain vulnerable to context bottlenecks, hallucinations, black-box reasoning, and non-reproducible safety guarantees, limiting their reliability in regulated settings and high-stakes environments. We propose a novel architecture known as Membrane Intelligence. This paper prese...

---

### 16. [From Monolithic Optimization to Deterministic Governance: The Main Driver and Trust Guarantee for Stably Exceeding Experts in Agentic GraphRAG](https://arxiv.org/abs/2612.16401v1)

**Authors**: Jianfeng Ye (Zhuhai National Taxation Bureau, China)  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 31.5  
**Type**: new  
**ArXiv ID**: 2612.16401v1  

#### Abstract
The non-determinism of large language models is the fundamental obstacle to deploying them in high-precision domains such as finance, law, medicine, and education, and no sampling parameter can remove it from inside a monolithic model. What these domains need is not a probably correct answer but a d...

---

### 17. [What Is a Domain Theory Worth? Data Efficiency of Rule-Compiled Networks Trained by Abductive Local Credit](https://arxiv.org/abs/2612.16069v1)

**Authors**: Diego Armando Resendez Prado  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 31.0  
**Type**: new  
**ArXiv ID**: 2612.16069v1  

#### Abstract
Many problems come with expert rules but few labelled examples. We ask what such rules are worth to a neural network, measured in data, parameters and computation. Rules written as AND/OR/m-of-n theories are compiled into a network whose units carry a learned certainty and a possibly non-monotone ve...

---

### 18. [Orbit-Averaged Gradients for Neuro-Symbolic Learning under Reward Symmetry](https://arxiv.org/abs/2612.16741v1)

**Authors**: Fernando Zhapa-Camacho, Robert Hoehndorf  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 31.0  
**Type**: new  
**ArXiv ID**: 2612.16741v1  

#### Abstract
We study neuro-symbolic learning with a neural perceptor, a fixed symbolic program, and task labels as the only training supervision. Sampled concept assignments approximate label-likelihood gradients when summing over all assignments is intractable. When relabeling concept values leaves the symboli...

---

### 19. [Encoding Best-First Search for Temporal Planning into Reinforcement Learning (Extended Version)](https://arxiv.org/abs/2612.17213v1)

**Authors**: Irene Brugnara, Andrea Micheli  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 31.0  
**Type**: new  
**ArXiv ID**: 2612.17213v1  

#### Abstract
Recent works tackled the problem of learning domain-specific heuristics for automated temporal planning using reinforcement learning. The core idea is to learn a value function on an MDP defined on a set of training instances, and then convert the value function into a planning heuristic for instanc...

---

### 20. [The Reset Trap in Reinforcement Learning for Predictive Maintenance](https://arxiv.org/abs/2612.16776v1)

**Authors**: Karol Lynch, Achille Belly Fokoue-Nkoutche, Anuradha Bhamidipaty, Bhavna Agrawal, Elham Khabiri, Lilian Mathias Ngweta, Nianjun Zhou, Srideepika Jayaraman, Yingjie Li  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 31.0  
**Type**: new  
**ArXiv ID**: 2612.16776v1  

#### Abstract
In many operational problems one action resets a unit. Maintenance renews an asset and a delivery resupplies a cash machine. Acting early is wasteful, while acting late risks a failure. We show that standard deep reinforcement learning falls into a trap here. Exploration resets units before they wea...

---

### 21. [Reinforcement Learning for Memory-Aware Equivalence Checking of Quantum Circuits](https://arxiv.org/abs/2612.16973v1)

**Authors**: Suhaib Al-Rousan, Christian Schilling, Max Tschaikowski, Kim Guldstrand Larsen  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 31.0  
**Type**: new  
**ArXiv ID**: 2612.16973v1  

#### Abstract
Equivalence checking is a critical component of quantum computing toolchains, ensuring that compilation and optimization transformations preserve the functionality of quantum circuits. Although such transformations may substantially modify the circuit structure, the implemented unitary operation mus...

---

### 22. [Trans-KV: Geometry-Decoupled Dual-Regime Streaming Quantization for Heterogeneous Long-Context KV Caches](https://arxiv.org/abs/2612.16389v1)

**Authors**: Qifei Wu  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 26.0  
**Type**: new  
**ArXiv ID**: 2612.16389v1  

#### Abstract
A model that compresses a document's key-value (KV) cache before users ask questions must preserve passages whose relevance is still unknown. In a fixed-width comparison on Gemma-4, rotating keys and values raises attention error on a dense model with separate projections and lowers it on a sparse m...

---

### 23. [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](https://arxiv.org/abs/2612.17241v1)

**Authors**: Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux, Philip Vonderlind, Sam Bealing, Adam Vawda, Michal Stefanik, Pontus Stenetorp, Simon Frieder  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 25.5  
**Type**: new  
**ArXiv ID**: 2612.17241v1  

#### Abstract
We present FM-Pochi-32B, a fully open 32B-parameter model built on Olmo-3.1-32B-Think and, to our knowledge, the first fully open language model (releasing not only weights but also training data, code, and intermediate checkpoints) to achieve the equivalent of an IMO medal under expert human assess...

---

### 24. [When Good Plans Rank Low: A Geometry-Guided Planner for Visual World Models](https://arxiv.org/abs/2612.16738v1)

**Authors**: Dongquan Zheng, Haowen Shi, Tengfei Shao  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 24.0  
**Type**: new  
**ArXiv ID**: 2612.16738v1  

#### Abstract
A visual world-model planner can rank a route that fails to clear an obstacle above one that clears it, even when both outcomes can be read from its predicted endpoints. We identify such cases in TwoRoom, PointMaze, and Wall by replaying the same candidate action sequences in simulation and checking...

---

### 25. [Who explains the explanations? Correctness, Memory, Shape and Streams](https://arxiv.org/abs/2612.15941v1)

**Authors**: Sudipto Guha  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 23.0  
**Type**: new  
**ArXiv ID**: 2612.15941v1  

#### Abstract
Explainability matters most when a decision is about to be acted on. We posit that algorithms that produce a quantity should explain it themselves. In many legacy ML applications, however, third-party explainers fill the gap, often with assumptions and methods that may not fit the context. TreeSHAP ...

---

### 26. [CS-LoRA: Gradient-Guided Channel Aggregation and Sparse Output Mapping for Low-Rank Adaptation](https://arxiv.org/abs/2612.16596v1)

**Authors**: Jinglun Yu, Yihao Ouyang, Yichen Li, Zixuan Yuan, Zihao Wu, Yuanquan Wang  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 22.5  
**Type**: new  
**ArXiv ID**: 2612.16596v1  

#### Abstract
Low-rank adaptation (LoRA) is widely used for parameter-efficient fine-tuning of foundation models. Existing variants primarily improve efficiency through factor freezing, parameter sharing, or rank-level allocation, yet still rely on dense, unstructured input projections and output mappings. We obs...

---

### 27. [Probe Hygiene: Same Hidden States, Opposite Probe Conclusions](https://arxiv.org/abs/2612.16903v1)

**Authors**: Liming Liu  
**Category**: cs.CL  
**Published**: 2026-12-11  
**Score**: 22.0  
**Type**: new  
**ArXiv ID**: 2612.16903v1  

#### Abstract
Linear probes are widely used to argue that a language model's hidden states encode a target property. This inference treats a favorable held-out score as a property of the hidden states, but the score also depends on the evaluation pipeline around them. We define \emph{probe conclusion multiplicity...

---

### 28. [Beyond Debate Collapse: Evidential Aggregation in Multi-Agent Debate under Epistemic Uncertainty](https://arxiv.org/abs/2612.15896v1)

**Authors**: Zituo Li, Jianbin Sun, Guangzhou Chen, Qi Song, Kewei Yang, Aitor Soroa, Eneko Agirre  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 21.0  
**Type**: new  
**ArXiv ID**: 2612.15896v1  

#### Abstract
Multi-agent debate (MAD) has emerged as a powerful paradigm for enhancing the reasoning capabilities of large language models. However, existing methods mainly rely on heuristic aggregation, implicitly assuming that majority agreement indicates correctness. This assumption fails to hold in majority-...

---

### 29. [Beating Exhaustive Search for Degree-Bounded Abductive Reasoning](https://arxiv.org/abs/2612.16815v1)

**Authors**: Victor Lagerkvist, Mohamed Maizia, Johannes Schmidt  
**Category**: cs.AI  
**Published**: 2026-12-11  
**Score**: 21.0  
**Type**: new  
**ArXiv ID**: 2612.16815v1  

#### Abstract
Explainable AI has become a pressing issue since modern AI systems operate as opaque boxes and may produce answers where it is difficult to justify how the answer was obtained. Generating (consistent) explanations is a non-monotone reasoning task known as abduction and we ideally want to perform it ...

---

### 30. [Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models](https://arxiv.org/abs/2612.17203v1)

**Authors**: Jawad Chemaou, Le-Tuyet-Nhi Pham, Giovanni Conforti, Eric Moulines, Yazid Janati, Alain Durmus  
**Category**: cs.LG  
**Published**: 2026-12-11  
**Score**: 21.0  
**Type**: new  
**ArXiv ID**: 2612.17203v1  

#### Abstract
Discrete diffusion models have demonstrated considerable success across generative tasks ranging from natural language to biological sequences. However, fine-tuning these models on fine-grained black-box rewards, such as binding affinity or molecular property scores, remains challenging. We propose ...

---

## 🔧 Configuration

This bot is configured to look for papers containing the following keywords:
- LLM, Inference, Training, kv cache, Speculative decoding, Prefill, Decode, FlashAttention, PagedAttention, continuous batching, MOE, mixture of experts, Quantization, FP8, FP4, Parallel, Distributed, Pipeline, Sparse, Sparse Attention, State Space, SSM, Throughput, Scalable, Efficient, vLLM, SGLang, DeepSpeed, FSDP, AI compiler, TVM, Triton, MLIR, torch.compile, kernel fusion, polyhedral, RISC-V, RVV, XiangShan, custom instruction, eBPF, RDMA, disaggregated, chiplet, NoC, CXL, HBM, systolic array, Kernel, Cluster, Communication, Offload, Hardware, Accelerator, Compiler, Optimization, Embodied, Embodied AI, Embodied Intelligence, Robotics, Robot, Manipulation, Navigation, Sim-to-real, Simulation, World Model, World Models, Video Generation, Video Prediction, Multimodal, Multi-modal, Vision-Language, Vision Language, VLM, Image-Text, Cross-modal, Cross modal, Text-to-Image, Text-to-Video, Vision Transformer, Visual Understanding

## 📅 Schedule

The bot runs on weekdays at 05:40 UTC via GitHub Actions to fetch the latest papers.

## 🚀 How to Use

1. **Fork this repository** to your GitHub account
2. **Customize the configuration** by editing `config.json`:
   - Add/remove arXiv categories (e.g., `cs.AI`, `cs.LG`, `cs.CL`)
   - Modify keywords to match your research interests
   - Adjust `max_papers` and `days_back` settings
3. **Enable GitHub Actions** in your repository settings
4. **The bot will automatically run on weekdays** and update the README.md

## 📝 Customization

### arXiv Categories
Common categories include:
- `cs.AI` - Artificial Intelligence
- `cs.LG` - Machine Learning
- `cs.CL` - Computation and Language
- `cs.CV` - Computer Vision
- `cs.NE` - Neural and Evolutionary Computing
- `stat.ML` - Machine Learning (Statistics)

### Keywords
Add keywords that match your research interests. The bot will search for these terms in paper titles and abstracts.

### Exclude Keywords
Add terms to exclude certain types of papers (e.g., "survey", "review", "tutorial").

## 🔍 Manual Trigger

You can manually trigger the bot by:
1. Going to the "Actions" tab in your repository
2. Selecting "arXiv Bot Daily Update"
3. Clicking "Run workflow"

---
*Generated automatically by arXiv Bot* 
