# arXiv Papers Bot 🤖

This repository automatically fetches and displays relevant papers from arXiv based on configured criteria.

## RSS Vercel Deployment [![An example of deployed RSS Server using vercel](https://img.shields.io/badge/Deployed-Example-blue)](https://arxiv.tachicoma.top/)

You can click this to deploy yours 

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/maydomine/arxiv_rss_bot)
## 📊 Statistics

- **Last Updated**: 2026-12-08 17:16:36 UTC
- **Total Papers Found**: 30
- **Categories Monitored**: cs.AI, cs.CL, cs.DC, cs.LG, cs.AR

## 📚 Recent Papers

### 1. [Tessera: Composing Structured Sparse Attention with Calibrated Coverage for Long-Context Prefilling](https://arxiv.org/abs/2612.10092v1)

**Authors**: Xiaoze Li, Sanye Liu, Ziyan Zhang, Zhi Yang, Yang Wei  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 95.5  
**Type**: new  
**ArXiv ID**: 2612.10092v1  

#### Abstract
Dynamic sparse attention accelerates long-context prefilling by assigning each head one structured pattern and estimating its indices online. This is a coarse decision: attention topology changes along prompts that mix prose, code, and retrieved evidence, and heuristic budgets do not control how muc...

---

### 2. [Tokens in the Bank: Cumulative Deadlines and Slack Reserves for Chunked-Prefill LLM Serving](https://arxiv.org/abs/2612.10091v1)

**Authors**: Chao Wang, Ye Liu, Siyu Li, Qing Yang, Jin Wei, Gai Liu  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 74.0  
**Type**: new  
**ArXiv ID**: 2612.10091v1  

#### Abstract
Chunked prefill lets a serving system mix prompt processing into decoding iterations, and deadline-aware schedulers size each chunk so that the iteration finishes before the earliest next-token deadline. Measuring that deadline from the last emitted token discards the slack a request accumulates whe...

---

### 3. [Latent Depth Recursion Reveals Post-Training Dynamics in Multimodal LLMs](https://arxiv.org/abs/2612.11435v1)

**Authors**: Sanghwan Kim, Kristiyan Sakalyan, Leo Schwinn, Quentin Bouniot, Zeynep Akata  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 56.5  
**Type**: new  
**ArXiv ID**: 2612.11435v1  

#### Abstract
Recent work has shown that frozen large language models (LLMs) can correct their own predictions by re-executing a block of their own layers. Prior methods exploit this recursive structure at inference time, either by searching for the right block to repeat or by training a router to select one. The...

---

### 4. [Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs](https://arxiv.org/abs/2612.10965v1)

**Authors**: Weiyang Huang, Xuefeng Bai, Kehai Chen, Yibin Chen, Min Zhang  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 55.0  
**Type**: new  
**ArXiv ID**: 2612.10965v1  

#### Abstract
Reasoning difficulty varies across tasks and evolves during problem solving, yet LLMs and MLLMs typically offer only coarse, preset modes, with finer-grained control often incurring additional post-training or supervision-construction costs. In this work, we reveal and harness native fine-grained co...

---

### 5. [Prefill Does Not Need the Full FFN](https://arxiv.org/abs/2612.10178v1)

**Authors**: Zhiyuan Wang, Xuan Luo, Sirui Zeng, Xifeng Yan  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 43.5  
**Type**: new  
**ArXiv ID**: 2612.10178v1  

#### Abstract
Recent studies have shown that computation during prefill can be reduced, with several approaches focusing on skipping entire Transformer layers. In this work, we investigate prefill computation at a finer granularity by reducing feed-forward network (FFN) capacity. We ask two questions: (Q1) To wha...

---

### 6. [OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech](https://arxiv.org/abs/2612.11176v1)

**Authors**: Mykhailo Shtopko, Ihor Stepanov, Dmytro Vodianytskyi, Oleksandr Lukashov  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 37.5  
**Type**: new  
**ArXiv ID**: 2612.11176v1  

#### Abstract
Multimodal embedding models are usually built from separate towers, with a language model, a vision encoder and an audio encoder that together run hundreds of millions of parameters per input. We present OmniDeBERTa, a family of compact encoders in which text, images and speech pass through one DeBE...

---

### 7. [LoopSeer: Budgeted Forest Verification for Looped Mixture-of-Experts Language Models](https://arxiv.org/abs/2612.10513v1)

**Authors**: Muhan Xiao, Shijian Li  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 36.0  
**Type**: new  
**ArXiv ID**: 2612.10513v1  

#### Abstract
Looped Mixture-of-Experts (Looped MoE) models scale test-time reasoning by iterating a shared sparse core, yet decoding remains bottlenecked by expert memory bandwidth as each pass loads every expert activated across candidate tokens. We introduce LoopSeer, a lossless, training-free speculative deco...

---

### 8. [cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding](https://arxiv.org/abs/2612.11346v1)

**Authors**: Qi He, Yiyang Fang, Minghao Liu, Guanyu Jiang, Zhennan Shen, James Kwok, Yi R. Fung  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 35.0  
**Type**: new  
**ArXiv ID**: 2612.11346v1  

#### Abstract
Causal diffusion language models (DLMs) combine the parallel decoding of diffusion with the tractability of autoregressive models. However, existing practice largely inherits its decoding order and reinforcement learning (RL) objective from bidirectional DLMs, leaving principles specific to the caus...

---

### 9. [Branch Where It Matters: Counterfactual Value-Guided Search for Language Model Reasoning](https://arxiv.org/abs/2612.10107v1)

**Authors**: Zihan Wang, Tianyi Zhou, Rui Lin, Jie Zhou, Yuchen Huang, Wenbo Gao, Ziming Wu  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 34.0  
**Type**: new  
**ArXiv ID**: 2612.10107v1  

#### Abstract
Inference-time search improves language-model reasoning, but most search procedures spend compute according to surface uncertainty, fixed depth, or the score of a partial trace. These signals do not answer the decision-relevant question: would changing this step alter the quality of the final answer...

---

### 10. [VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments](https://arxiv.org/abs/2612.11416v1)

**Authors**: Tiancheng Zhao, Peng Liu, Yibo Ma, Chunxin Fang, Kyusong Lee  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 33.5  
**Type**: new  
**ArXiv ID**: 2612.11416v1  

#### Abstract
Multimodal agents operating in digital and physical environments must repeatedly choose among alternatives grounded in the current observation, from interface elements on a screen to feasible robot trajectories. We introduce VLX-Decide, a System 1 decision model that maps an instruction and multimod...

---

### 11. [Programmatic Inference: Compiling Language-Model Requests into Self-Verifying Programs](https://arxiv.org/abs/2612.08326v1)

**Authors**: Shanmukha Guttula, Yi Zho, Rohan Kulkarni, Sadhana Kumaravel, Siva Sankalp Patel, Kshitij Fadnis, Sara Rosenthal, Sungeun An, Chad DeLuca, Hima Patel, Danish Contractor  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 32.5  
**Type**: new  
**ArXiv ID**: 2612.08326v1  

#### Abstract
Conventional language-model inference treats each request as a single answer-generation task, making it difficult to verify individual requirements, localize failures, or repair only the part that failed. We introduce \emph{Programmatic Inference} (ProgInf), an inference paradigm in which a model co...

---

### 12. [Sufficient Before Necessary: Redundant Visual Pathways in Vision-Language Models](https://arxiv.org/abs/2612.08358v1)

**Authors**: Yuanao Wang, Isabel Papadimitriou  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 32.5  
**Type**: new  
**ArXiv ID**: 2612.08358v1  

#### Abstract
How do vision-language models (VLMs) use information from images? In this paper, we run a suite of interpretability experiments on three VLMs (Emu3-Chat, Janus-Pro, and Qwen2.5-VL) doing an object recognition task to investigate how information from images becomes verbalizable in models. Our primary...

---

### 13. [Verifying and Repairing LLM Reasoning When Step Dependencies Are Uncertain](https://arxiv.org/abs/2612.10817v1)

**Authors**: Zekai Wu, Yuchen Fang, Xiaodong Chen, Haoran Qiu, Shuhan Liang  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 32.5  
**Type**: new  
**ArXiv ID**: 2612.10817v1  

#### Abstract
Graph-based verification of language-model reasoning compiles a draft into claims and dependency edges, checks claims whose errors would reach the answer, and repairs a refuted claim by regenerating its descendants. All three steps trust the compiled edges, yet compilers omit many dependencies, so r...

---

### 14. [Dh\\=ir: Sovereign Compact Foundation Models Pretrained from Scratch on TPUs](https://arxiv.org/abs/2612.09052v1)

**Authors**: Sashikumaar Ganesan, Paranidharan M, Pinakin Choudhary, Sushmetha Sumathi Rajendran, Palakurthi Raja Karthik, Shrey Tripathi, Ayaan Mohd, Vidit Sharma, Shubhanshu Sharma, Vishal Singh  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 32.0  
**Type**: new  
**ArXiv ID**: 2612.09052v1  

#### Abstract
We present Dh\=ir, a family of compact foundation models pretrained from random initialisation by ZenteiQ for offline use on edge devices in industrial, network-denied and privacy-sensitive settings. Dh\=ir 2B is a dense transformer with 2.03 billion parameters, and Dh\=ir 5B a mixture-of-experts mo...

---

### 15. [Depth as a Unified Knob: Hidden-State Rotation Co-Governs Reasoning and Safety in Loop LMs](https://arxiv.org/abs/2612.09976v1)

**Authors**: Rui Wang  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 32.0  
**Type**: new  
**ArXiv ID**: 2612.09976v1  

#### Abstract
Loop-structured language models (LoopLMs) expose an inference-time depth knob that selects how many internal recurrent loops are read out prior to token generation. While per-token compute is fixed in current implementations, both reasoning accuracy and safety refusal rate covary strongly with the s...

---

### 16. [Averages Hide Needles: Tilted Chunk Summaries with Exact Outliers for Long-Context Attention](https://arxiv.org/abs/2612.09983v1)

**Authors**: Jianping Hao, Ming Song, Qin Wang, Si Lin, Jian Sun  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 32.0  
**Type**: new  
**ArXiv ID**: 2612.09983v1  

#### Abstract
Hierarchical sparse attention computes a few chunks exactly and discards the rest, so a routing miss removes evidence. Representing each skipped chunk by its mean key and value keeps it visible, but a mean is a poor summary: it underestimates the chunk's attention mass, because the exponential of an...

---

### 17. [Learning from Failed Branches for Conflict-Driven Test-Time Reasoning](https://arxiv.org/abs/2612.10089v1)

**Authors**: Xin Zhang, Haoran Chen, Yuxuan Zhang, Zeyu Liu, Yifan Zhao, Minghao Xu, Jiawei Sun  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 32.0  
**Type**: new  
**ArXiv ID**: 2612.10089v1  

#### Abstract
Test-time search can improve language-model reasoning, but most methods discard a failed trajectory after scoring or rejecting it. Consequently, semantically equivalent mistakes are rediscovered across samples. We introduce NoGo, a training-free reasoning algorithm that turns failures into reusable ...

---

### 18. [PAGORAG: Provenance-Aware Graph RAG with Test-Time Adaptation for Telecommunications](https://arxiv.org/abs/2612.08561v1)

**Authors**: Dun Yuan, Di Wu, Xue Liu  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 31.5  
**Type**: new  
**ArXiv ID**: 2612.08561v1  

#### Abstract
Telecommunications applications increasingly rely on question answering (QA) for standards interpretation, troubleshooting, and operational support. In these settings, answers must be correct, attributable, and compliant with disclosure policy. We present Provenance-Aware Graph-Oriented Retrieval-Au...

---

### 19. [Strong Post-Training from Permissive, Reasoning-Dominant, Web-Scale Pretraining](https://arxiv.org/abs/2612.10296v1)

**Authors**: Ali Elganzory, Harsh Raj, Marianna Nezhurina, Victor May, Van Khue Nguyen, David Salinas, Huu Nguyen, Jenia Jitsev  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 31.5  
**Type**: new  
**ArXiv ID**: 2612.10296v1  

#### Abstract
Can front-loading instruction and reasoning data into pre-training make permissive-first pretraining competitive with traditional non-permissive mixtures after post-training? We compare 1.7B-parameter models pretrained on 300B tokens under a fixed recipe across four pre-training datasets, of which t...

---

### 20. [Errors Have Dependents, Not Successors: Dependency-Preserving Repair for Verifier-Guided LLM Reasoning](https://arxiv.org/abs/2612.10690v1)

**Authors**: Shiyu Xu, Kaiwen Zhou, Yiran Song, Zixuan Ma, Hongyu Zheng, Yilin Feng  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 31.5  
**Type**: new  
**ArXiv ID**: 2612.10690v1  

#### Abstract
When a verifier rejects a step of a language model's reasoning, search methods retreat to the latest step or to the latest decision implicated in the failure, and discard every step generated after it. Many of those steps do not depend on the faulty decision. We present Splice, which removes only th...

---

### 21. [MemMESC: An Emotional Schema Memory Framework for Multimodal Emotional Support Conversation](https://arxiv.org/abs/2612.10920v1)

**Authors**: Bojun Jin, Geng Tu, Taiyu Niu, Yang Sun, Qianlong Wang, Ruifeng Xu  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 23.5  
**Type**: new  
**ArXiv ID**: 2612.10920v1  

#### Abstract
Multimodal Emotional Support Conversation (MESC) aims to alleviate emotional issues by generating supportive and context-aware responses tailored to the client. Cognitive schema theory suggests that emotional issues are usually shaped by influential past events, significant people, and their interac...

---

### 22. [LinkEdit: Linking Edited Facts with Internal Beliefs for Knowledge Editing](https://arxiv.org/abs/2612.09853v1)

**Authors**: Wei Wu, Yuwei Wu, Xiaomeng Fan, Mingyang Gao, Chunbai Wu, Zhi Gao, Che Sun  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 23.0  
**Type**: new  
**ArXiv ID**: 2612.09853v1  

#### Abstract
Knowledge editing (KE) aims to update knowledge according to new facts in large language models (LLMs) while preserving unrelated knowledge. Existing KE methods exhibit limited portability, highlighting a bottleneck in multi-hop reasoning that involves combining edited facts with pre-existing knowle...

---

### 23. [RECAST: Context-Aware Forecast Revision via Large Language Models](https://arxiv.org/abs/2612.09949v1)

**Authors**: Xiyuan Zhang, Boran Han, Zhen Han, Abdul Fatir Ansari, Andreas Auer, Rui Wang, Mononito Goswami, Alexander Zhang, Hao Wang, Michael Bohlke-Schneider, Bernie Wang  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 23.0  
**Type**: new  
**ArXiv ID**: 2612.09949v1  

#### Abstract
Multimodal time series forecasting requires jointly reasoning over numerical history and textual context. Existing time series foundation models (TSFMs) provide numerical precision but ignore text, while large language models (LLMs) understand context but struggle with numerical accuracy. We conduct...

---

### 24. [Folio: Retractable Nogoods and Shared Lemmas for Multi-Branch LLM Reasoning](https://arxiv.org/abs/2612.10848v1)

**Authors**: Jiahao Luo, Wenhao Xie, Shan Wang, Ruichen Pan, Tianyu Cheng  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 21.5  
**Type**: new  
**ArXiv ID**: 2612.10848v1  

#### Abstract
Multi-branch test-time search can turn a verified contradiction into a nogood, a set of claims that cannot hold together, and prune every branch that repeats it. Such pruning is permanent even when a fallible verifier produced the nogood, it learns only from failures, and matching every nogood again...

---

### 25. [From Raw Text to Universal Dependencies Revisited: Monolingual Versus Mmultilingual Models Using Parameter-Efficient Training](https://arxiv.org/abs/2612.10975v1)

**Authors**: Tiberiu Boros, Radu Chivereanu  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 15.0  
**Type**: new  
**ArXiv ID**: 2612.10975v1  

#### Abstract
This paper revisits raw text processing to Universal Dependencies (UD) by evaluating DeBERTa-v3-large combined with parameter-efficient fine-tuning (PEFT). We implement an end-to-end pipeline, featuring a custom tokenizer, POS tagger, lemmatizer, and a biaffine dependency parser-enhanced by adapter ...

---

### 26. [SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi](https://arxiv.org/abs/2612.11651v1)

**Authors**: Mubashir Ali Jamali, Danish Mahdi  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 14.0  
**Type**: new  
**ArXiv ID**: 2612.11651v1  

#### Abstract
SindhiLLM adapts TinyLlama-1.1B to Sindhi through continued pretraining, or CPT, on text from 3.91 million rows and supervised fine-tuning, or SFT, on 155,136 instructions. Both used low-rank adaptation and a rebuilt 42,681-entry vocabulary. From pretrained TinyLlama to SFT, classifiers fitted to fr...

---

### 27. [Socio-Technical Alignment of Language Models and Society](https://arxiv.org/abs/2612.08754v1)

**Authors**: Arnav Arora  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 13.0  
**Type**: new  
**ArXiv ID**: 2612.08754v1  

#### Abstract
Language models now mediate how hundreds of millions of people search, write, and learn, yet they routinely misjudge what a given person, in a given context, would consider appropriate. Making a model behave as people expect is the problem of alignment, and its hardest part is that expectations are ...

---

### 28. [JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets](https://arxiv.org/abs/2612.10937v1)

**Authors**: Chao Li, Yong Guan, Yingying Yu, Zhiyang Wang  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 13.0  
**Type**: new  
**ArXiv ID**: 2612.10937v1  

#### Abstract
LLM judges that label items in place of human annotators are usually weighted equally, or by their accuracy on a few hand-labeled items. We cast judge weighting as a portfolio problem. Each judge is an asset whose return on an item is its correctness (1 or 0) minus the chance level. We propose Judge...

---

### 29. [FinAuditor: A Proactive Traceable Auditor for Assessing Financial Decision Credibility and Report Quality](https://arxiv.org/abs/2612.08550v1)

**Authors**: Tianshi Cai, Zimu Wang, Xueqing Peng, Sophia Ananiadou, Jiahuan Pei  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 12.0  
**Type**: new  
**ArXiv ID**: 2612.08550v1  

#### Abstract
LLM-as-a-Judge is widely used for financial report assessment, but it often lacks proactive evidence seeking and traceable decision-making. We introduce FinAuditor, an agentic auditor that reframes financial report assessment as a proactive, tool-augmented process verification, rather than passive t...

---

### 30. [When Evidence Metrics Disagree? Controlled Evaluation of Budgeted Multi-Hop Question Answering](https://arxiv.org/abs/2612.09880v1)

**Authors**: Cheng Shen, Tianyi Zhou,  Aniri, Jinhe Bi, Peng Li, Zijun Jia  
**Category**: cs.CL  
**Published**: 2026-12-08  
**Score**: 12.0  
**Type**: new  
**ArXiv ID**: 2612.09880v1  

#### Abstract
A multi-hop question answering system can retrieve the right article yet omit the passage that supports the answer. Under a tight evidence budget, therefore, an article hit alone tells us little about what the reader actually saw or how it responded. To address this gap, we introduce the Controlled ...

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
