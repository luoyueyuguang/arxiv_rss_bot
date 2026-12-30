# arXiv Papers Bot 🤖

This repository automatically fetches and displays relevant papers from arXiv based on configured criteria.

## RSS Vercel Deployment [![An example of deployed RSS Server using vercel](https://img.shields.io/badge/Deployed-Example-blue)](https://arxiv.tachicoma.top/)

You can click this to deploy yours 

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/maydomine/arxiv_rss_bot)
## 📊 Statistics

- **Last Updated**: 2026-12-30 13:19:53 UTC
- **Total Papers Found**: 30
- **Categories Monitored**: cs.AI, cs.CL, cs.DC, cs.LG, cs.AR

## 📚 Recent Papers

### 1. [LEND: Ultra-Long-Context Speculative Decoding Needs Only One Reader](https://arxiv.org/abs/2612.45079v1)

**Authors**: Xiaolin Lin, Jingcun Wang, Kai-Chiang Wu, Bing Li, Grace Li Zhang  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 76.5  
**Type**: new  
**ArXiv ID**: 2612.45079v1  

#### Abstract
In speculative decoding, a small drafter predicts several tokens ahead, and the target model checks them in one pass. On long inputs, attending to the whole input needs long-context training and a growing KV cache, while a sliding window drops the text before it. We find that the target, which has a...

---

### 2. [What Does Mamba Forget, and When? Per-Concept Memory Half-Lives in the State of Selective State Space Models](https://arxiv.org/abs/2612.42536v1)

**Authors**: Nuraj Rimal, Pratyush Acharya, Abin Timilsina, Habish Dhakal, Piyush Mohan Bhattarai  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 64.5  
**Type**: new  
**ArXiv ID**: 2612.42536v1  

#### Abstract
A state space model (SSM) such as Mamba keeps a fixed-size recurrent state, so it must discard information as context grows. Prior work has measured when Mamba's state loses information, but not what kind of semantic content goes first. We measure a memory half-life for six concept types (three kind...

---

### 3. [DSpine2: Scaling Speculative Decoding with Hybrid Linear-Sparse Context and Layer-Wise Propagation](https://arxiv.org/abs/2612.42290v1)

**Authors**: Haohui Zhang, Keyu Chen, Bo Ke, Yuchen Shi, Jianfeng He, Dahu Feng, Wei Wen, Di Yin, Bo Jiang, Ruizhi Qiao, Zhifeng Shen, Wensheng Lu, Taian Guo, Longhui Zhang, Qiang Liu, Jiahao Wang, Shuhao Chen, Zhenglei Zhou, Xinpeng Zhang, Junru Lu, Lingfeng Qiao, Zihan Xu, Mengdan Zhang, Peixian Chen, Sihan Liu, Pengcheng Yang, Xiaoqian Ma, Ke Li, Weibo Gu, Fan Ye  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 58.0  
**Type**: new  
**ArXiv ID**: 2612.42290v1  

#### Abstract
Modern hybrid foundation models combine sparse or windowed attention caches with fixed-size recurrent linear states, creating two bottlenecks for parallel block speculative decoding. On the memory side, dedicated sliding-window attention (SWA) draft caches add serving overhead, complicate prefill-de...

---

### 4. [Understanding and Improving LLM Reasoning Reliability in Multimodal Geometry Proofs](https://arxiv.org/abs/2612.42926v1)

**Authors**: Junyi Liu, Stanley Kok  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 53.0  
**Type**: new  
**ArXiv ID**: 2612.42926v1  

#### Abstract
Large language models (LLMs) have shown promising capabilities in mathematical reasoning, yet their reliability remains challenging due to reasoning failures in generated proofs. Geometry proof tasks further amplify this challenge as they require multimodal understanding of diagrams and texts and lo...

---

### 5. [LoopIn: Closed-Loop Latent Reasoning with Frozen Large Language Models](https://arxiv.org/abs/2612.42720v1)

**Authors**: Qing-Yuan Shi, Zhi-Hui Zhan, Jun Zhang  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 52.0  
**Type**: new  
**ArXiv ID**: 2612.42720v1  

#### Abstract
Latent reasoning lowers chain-of-thought (CoT) token cost in large language models (LLMs) by moving intermediate steps into continuous vectors. Despite recent progress, existing methods face a dilemma: in-model methods modify LLM weights, whereas open-loop modular methods keep the LLM frozen by leav...

---

### 6. [DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding](https://arxiv.org/abs/2612.45354v1)

**Authors**: Jiakun Fan, Min Xiao, Jiahao Liu, Zhichao Liu, Neiwen Ling, Zhihao Jia, Dimitrios S. Nikolopoulos, Zijun Wei  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 45.5  
**Type**: new  
**ArXiv ID**: 2612.45354v1  

#### Abstract
Parallel speculative drafters condition on target hidden states to propose multiple tokens in a single forward pass. As sequences grow longer, caching and attending to the full history of hidden states becomes increasingly expensive. Restricting the drafter to a local window bounds both costs but ca...

---

### 7. [Which Object Comes First? How Vision-Language Models Follow Action Order in Robot Instructions](https://arxiv.org/abs/2612.43446v1)

**Authors**: Minsu Oh, Seunghee Jwa, Soo Kyun Kim, Yeochan Yoon  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 45.0  
**Type**: new  
**ArXiv ID**: 2612.43446v1  

#### Abstract
When an instruction puts two actions in order, vision-language models (VLMs) often mark the wrong object in a photograph. For 73 photographs we write 584 instructions such as "Select the middle bear before selecting the right bear" and ask which object to select first and which second. Five VLMs wit...

---

### 8. [Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention](https://arxiv.org/abs/2612.44477v1)

**Authors**: Rohun Agrawal, Hongfei Zhang, Venkata Anoop Suhas Kumar Morisetty, Kuan Heng Lin, Mihir Agarwal, Aleksander Holynski, Davis Wertheimer, Naigang Wang, Pavel Izmailov, Micah Goldblum  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 45.0  
**Type**: new  
**ArXiv ID**: 2612.44477v1  

#### Abstract
Language model applications commonly require handling massive amounts of external information such as when querying internal documentation, reasoning over codebases, or personalizing responses based on past user interaction history. Retrieval-augmented generation (RAG) is the dominant mechanism for ...

---

### 9. [Supervision Mechanisms in Implicit Chain-of-Thought: Targets, Allocation, and Space](https://arxiv.org/abs/2612.42266v1)

**Authors**: Zhenglin Cai, Ju Zhang  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 42.0  
**Type**: new  
**ArXiv ID**: 2612.42266v1  

#### Abstract
We study supervision mechanisms in implicit chain-of-thought models along three dimensions: the quantities to align (Targets), the updates to supervise directly (Allocation), and the dimension and directions of the alignment space (Space). Mathematical analysis reveals how different supervision targ...

---

### 10. [YuLan-Hybrid: A MoE Language Model with Hybrid Linear and Sparse Attention](https://arxiv.org/abs/2612.43935v1)

**Authors**: YuLan Hybrid Team  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 37.5  
**Type**: new  
**ArXiv ID**: 2612.43935v1  

#### Abstract
Pre-training large language models (LLMs) remains computationally demanding, posing significant barriers to research groups with limited access to large-scale computing infrastructure. In this report, we present YuLan-Hybrid, a 34B-parameter Mixture-of-Experts (MoE) language model with 2B activated ...

---

### 11. [FastLoop: Accelerating Inference of Looped Language Models](https://arxiv.org/abs/2612.43564v1)

**Authors**: David Berghaus, Rafet Sifa, Volkan Cevher, Arber Zela  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 35.5  
**Type**: new  
**ArXiv ID**: 2612.43564v1  

#### Abstract
Looped language models reuse a block of layers several times per token, which lets a small model match the accuracy of larger ones with a smaller GPU memory footprint. Standard inference, however, runs a token's loops one after another, keeps a separate key-value cache for every loop and processes t...

---

### 12. [Slower Where It Counts: Layer-Selective FlashAttention Under a Fixed Time Budget](https://arxiv.org/abs/2612.44163v1)

**Authors**: Chongyi Wang, Jiarui Zhu, Changyu Liu, Hao Zhou, Jianshan Yang, Jian Huang  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 33.5  
**Type**: new  
**ArXiv ID**: 2612.44163v1  

#### Abstract
In bfloat16 training, FlashAttention processes more tokens per second than PyTorch's Math backend, but Math's gradients can align more closely with a full-precision (FP32) reference. Even when FlashAttention yields lower validation loss than Math in a fixed time, it need not be the best choice for e...

---

### 13. [Does Reasoning Improve Multilingual Factual Accuracy in LLMs? Evidence from Indic Languages](https://arxiv.org/abs/2612.45210v1)

**Authors**: Raviraj Joshi  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 33.5  
**Type**: new  
**ArXiv ID**: 2612.45210v1  

#### Abstract
Large language models (LLMs) are often less accurate on factual questions outside English. We examine whether inference-time reasoning narrows this gap using IndicQuest-v2, a parallel benchmark of 3,471 questions in English and 19 Indic languages. We evaluate 18 models spanning open-weight and close...

---

### 14. [Assessing Implicit Gender and Racial Biases Towards Professions in Large Language Models: An Empirical Investigation](https://arxiv.org/abs/2612.42150v1)

**Authors**: Evan Chen, Run-Jun Zhan, Yan-Bai Lin, Hung-Han Wu, Hung-Hsuan Chen  
**Category**: cs.CL  
**Published**: 2026-12-29  
**Score**: 33.0  
**Type**: new  
**ArXiv ID**: 2612.42150v1  

#### Abstract
This study introduces a novel evaluation framework, distinct from prior methods that mostly use prompts in structured scenarios, to uncover implicit gender stereotypes and name-based racial associations exhibited by large language models (LLMs) when portraying professions. Our approach leverages fre...

---

### 15. [Matched Supervision Is a Hard Bar: No Detectable Gain from RL Post-Training for Small-LM Multi-Label Classification](https://arxiv.org/abs/2612.43771v1)

**Authors**: Amirhossein Yousefiramandi  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 31.5  
**Type**: new  
**ArXiv ID**: 2612.43771v1  

#### Abstract
Reinforcement learning (RL) is increasingly used to post-train small language models for classification, where its reward can score label sets. Most gains are reported over the supervised model RL starts from, or over partly matched supervision, and so mix RL with other training differences. In a pr...

---

### 16. [SPECTRA: Structured Pointer Evidence Compilation over Trajectories for Long-Horizon Agentic Memory](https://arxiv.org/abs/2612.44151v1)

**Authors**: Zhengjun Huang, Zhoujin Tian, Junle Chen, Yongqi Li, Yao Tian, Hao Zhang, Yue Pang, Qintian Guo, Zhaoquan Gu, Xiaofang Zhou  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 31.0  
**Type**: new  
**ArXiv ID**: 2612.44151v1  

#### Abstract
Long-horizon agents accumulate massive state-action trajectories, yet flat retrieval severs state structure and transition causality while coding agents incur high latency. Meanwhile, rewriting logs into prose via a compact controller introduces structural omission and false premise refutation. We t...

---

### 17. [The First One Cycle: Language-Based Battery Cycle Life Prediction](https://arxiv.org/abs/2612.44447v1)

**Authors**: Tosin Adewumi, Martin Karlsson, Marcus Liwicki  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 31.0  
**Type**: new  
**ArXiv ID**: 2612.44447v1  

#### Abstract
We introduce domain chain-of-thought (domain-CoT)-as-Prefix for predicting battery cycle life with LLMs. It uses chain-of-thought reasoning and incorporates battery domain knowledge. Accurately predicting cycle life using the first few cycles is a challenging task and more so using only the first on...

---

### 18. [Video LLMs Can Read a Wall Clock but Cannot Run a Stopwatch: How Duration Priors Override Timestamp Grounding](https://arxiv.org/abs/2612.44445v1)

**Authors**: Shaojun Zhou, Pengyu Wang, Chenkun Tan, Qirui Zhou, Yanxin Chen, Xipeng Qiu  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 22.5  
**Type**: new  
**ArXiv ID**: 2612.44445v1  

#### Abstract
Video Large Language Models (Video LLMs) pair visual frames with symbolic timestamps or temporal embeddings to ground reasoning in physical time. Evaluating nine open-weight models (2B-27B across three families, including reinforcement-learned Time-R1-7B), we uncover a sharp dissociation: explicit-t...

---

### 19. [Are Engrams in Large Language Models the Same?](https://arxiv.org/abs/2612.42002v1)

**Authors**: Xiaoce Wang, Weihan Meng, Junxiao Yang, Han Zhong, Minlie Huang  
**Category**: cs.CL  
**Published**: 2026-12-29  
**Score**: 22.0  
**Type**: new  
**ArXiv ID**: 2612.42002v1  

#### Abstract
Many recent large language models have adopted conditional memory modules similar to DeepSeek's Engram. But do they play the same role across models? Their effects on reasoning differ sharply. Surprisingly, shuffling Engram entries leaves reasoning accuracy nearly unchanged on average, with moderate...

---

### 20. [Reinforcing Multi-Dimensional Summarization via Global-to-Local Advantage Redistribution for Fine-Grained Credit Assignment](https://arxiv.org/abs/2612.43805v1)

**Authors**: Weixiao Zhou, Xianfu Cheng, Zhoujun Li, Feifei Zhai  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 22.0  
**Type**: new  
**ArXiv ID**: 2612.43805v1  

#### Abstract
Text summarization aims to condense a source input into a brief summary whose quality is inherently multi-dimensional. Although modern large language models can produce fluent and coherent summaries, they still struggle to satisfy the requirements of completeness, conciseness, and faithfulness simul...

---

### 21. [LLMs and Formal Grammar](https://arxiv.org/abs/2612.42512v2)

**Authors**: Daisuke Bekki  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 21.5  
**Type**: new  
**ArXiv ID**: 2612.42512v2  

#### Abstract
Do large language models (LLMs) genuinely understand language, or are they merely stochastic parrots? We take the position that this is a false dichotomy. Externally, the token-generation process of an LLM is faithfully described as a finite automaton; internally, we argue, the Transformer is best u...

---

### 22. [Accent Bias in Automatic Speech Recognition for South and Southeast Asian English Speakers](https://arxiv.org/abs/2612.41478v1)

**Authors**: Hasini Jasthi, Chahat Raj, Anjishnu Mukherjee, Ziwei Zhu  
**Category**: cs.CL  
**Published**: 2026-12-29  
**Score**: 21.0  
**Type**: new  
**ArXiv ID**: 2612.41478v1  

#### Abstract
Automatic speech recognition (ASR) works better for some speakers than for others, yet evaluations often pool non-native English speakers into one group or focus on a single accent. We investigate accent bias in English ASR across South and Southeast Asia. We evaluate and compare four systems, two o...

---

### 23. [QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement](https://arxiv.org/abs/2612.44536v1)

**Authors**: Yang Wei, Haoyu Huang, Yisen Gao, Jiaxin Bai, Yangqiu Song  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 21.0  
**Type**: new  
**ArXiv ID**: 2612.44536v1  

#### Abstract
Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented generation and agent memory. Yet LLM-constructed KBs contain defects such as missing and incorrect facts, which persist and degrade downstream performance...

---

### 24. [Beyond Global Thresholds: Token-Level Calibrated Adaptive Parallel Decoding for Diffusion Language Models](https://arxiv.org/abs/2612.41959v1)

**Authors**: Mingyu Cao, Liang He, Lingfei Qian, Yan Wang, Da Li, Xilu Wang, Lu Yin  
**Category**: cs.CL  
**Published**: 2026-12-29  
**Score**: 15.5  
**Type**: new  
**ArXiv ID**: 2612.41959v1  

#### Abstract
Diffusion language models (DLMs) are a promising alternative to autoregressive models because they can generate multiple tokens in parallel. However, they remain slow in practice because inference requires many denoising steps. Recent methods accelerate inference by using a fixed confidence threshol...

---

### 25. [Learn from Your Better Self: On-Policy Recovery for Sparse Language Models](https://arxiv.org/abs/2612.45180v2)

**Authors**: Zhiyi Hong, Yi Yang, Quantong Qiu, Yihang Lou, Jianye Hou, Wenwen Xia, Junwei Yang, Juntao Li  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 14.5  
**Type**: new  
**ArXiv ID**: 2612.45180v2  

#### Abstract
Sparse attention reduces inference cost but can induce sparse reasoning drift, where early token deviations compound through autoregressive feedback, degrading reasoning and prolonging generation. We introduce sparse on-policy distillation (SparseOPD), which uses the original checkpoint's dense exec...

---

### 26. [Will It Flip? Single-Run Detection of Answer Flips in Greedy LLM Inference](https://arxiv.org/abs/2612.41823v1)

**Authors**: Qitao Tan, KL Navaneet, Joymallya Chakraborty, Kushal Kumar, Nicolas Dormont, Abhishek Dan, Vidit Bansal  
**Category**: cs.CL  
**Published**: 2026-12-29  
**Score**: 14.0  
**Type**: new  
**ArXiv ID**: 2612.41823v1  

#### Abstract
Repeated greedy inference with a large language model need not return the same answer. Dynamic batching changes the order of non-associative floating-point reductions, and when the leading token candidates are nearly tied, the resulting perturbation can send a generation down a different path to a d...

---

### 27. [Towards Optimal Quality-Speed Trade-off: The Spectral Geometry of Parallel Decoding in Masked Diffusion Language Models](https://arxiv.org/abs/2612.41789v1)

**Authors**: Chiwun Yang, Xiaoyu Li  
**Category**: cs.CL  
**Published**: 2026-12-29  
**Score**: 13.5  
**Type**: new  
**ArXiv ID**: 2612.41789v1  

#### Abstract
Masked diffusion language models unmask multiple tokens per forward pass, yet parallel decoding breaks reasoning and code whenever coupled tokens commit simultaneously. Using the Efron-Stein interaction decomposition, we prove that parallel distortion equals to second order the energy of token group...

---

### 28. [A Leakage-Aware Benchmark for Native-Script Urdu SMS Spam Detection: Corpus, Evaluation Protocol and From-Scratch Neural Baselines](https://arxiv.org/abs/2612.42015v1)

**Authors**: Arooj Hanif  
**Category**: cs.CL  
**Published**: 2026-12-29  
**Score**: 13.0  
**Type**: new  
**ArXiv ID**: 2612.42015v1  

#### Abstract
Short Message Service (SMS) spam is a persistent vector for financial fraud, yet automated filtering for Urdu, a morphologically rich, low-resource language written in a modified Perso-Arabic script, has been studied almost entirely in Roman Urdu. This paper opens the native-script setting with thre...

---

### 29. [IncluESD: Towards Inclusive Emotional Support Dialogue Systems](https://arxiv.org/abs/2612.44147v1)

**Authors**: Li Zhou, Junling Wu, Lutong Yu, Siyu Chen, Wenqiang Lei, Haizhou Li  
**Category**: cs.CL  
**Published**: 2026-12-30  
**Score**: 13.0  
**Type**: new  
**ArXiv ID**: 2612.44147v1  

#### Abstract
Emotional support dialogue systems need to understand not only individuals' emotional experiences but also whether cultural factors shape their concerns and support needs. However, cultural relevance is not always evident from dialogue: overlooking relevant cultural factors may lead to inadequate su...

---

### 30. [When Debiasing Changes the Answer: Context, Bias, and Culture in Japanese LLMs](https://arxiv.org/abs/2612.41951v1)

**Authors**: Iffat Maab  
**Category**: cs.CL  
**Published**: 2026-12-29  
**Score**: 12.5  
**Type**: new  
**ArXiv ID**: 2612.41951v1  

#### Abstract
A lower social-bias score does not necessarily indicate more reliable behavior, especially when a correct answer depends on contextual or culturally grounded evidence. We evaluate various Japanese-capable large language models under six inference-time reasoning and debiasing procedures on JBBQ and S...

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
