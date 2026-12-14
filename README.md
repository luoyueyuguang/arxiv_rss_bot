# arXiv Papers Bot 🤖

This repository automatically fetches and displays relevant papers from arXiv based on configured criteria.

## RSS Vercel Deployment [![An example of deployed RSS Server using vercel](https://img.shields.io/badge/Deployed-Example-blue)](https://arxiv.tachicoma.top/)

You can click this to deploy yours 

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/maydomine/arxiv_rss_bot)
## 📊 Statistics

- **Last Updated**: 2026-12-14 23:16:54 UTC
- **Total Papers Found**: 30
- **Categories Monitored**: cs.AI, cs.CL, cs.DC, cs.LG, cs.AR

## 📚 Recent Papers

### 1. [How Far Can Draft Trees Go? Establishing and Approaching the Throughput Oracle in Speculative Decoding](https://arxiv.org/abs/2612.18604v1)

**Authors**: Chang Han, Yijie Hu, Wenhan Yu, Songtao Guo, Ziyu Cheng, Jingling Liu  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 75.0  
**Type**: new  
**ArXiv ID**: 2612.18604v1  

#### Abstract
Speculative decoding accelerates autoregressive language models by verifying draft tokens in parallel, while tree-based variants further expose multiple candidate continuations to the target model. Existing tree-construction methods, however, optimize acceptance or expected progress without accounti...

---

### 2. [Accelerating Learned Sparse Attention via Low-bit Indexing with Grouped Execution and Refinement](https://arxiv.org/abs/2612.17562v1)

**Authors**: Jiayang Shi, Zhichao Sun, Tao Ji, Tao Gui, Qi Zhang, Xuanjing Huang  
**Category**: cs.CL  
**Published**: 2026-12-14  
**Score**: 68.0  
**Type**: new  
**ArXiv ID**: 2612.17562v1  

#### Abstract
Sparse attention limits attention computation to selected tokens, but its indexer can still require an expensive search over the full prefix. We present \textsc{LIGER}, an indexer that targets the distinct bottlenecks of prefill and decode. During prefill, low-bit scoring with query and head groupin...

---

### 3. [Sparse Mixture of Experts for Accelerating Machine-Learned Interatomic Potentials](https://arxiv.org/abs/2612.18623v1)

**Authors**: Nicholas Casetti, Connor Coley  
**Category**: cs.LG  
**Published**: 2026-12-14  
**Score**: 66.0  
**Type**: new  
**ArXiv ID**: 2612.18623v1  

#### Abstract
Machine-learned interatomic potentials (MLIPs) enable atomistic simulations at a fraction of the cost of electronic structure calculations, but the growing computational demands of increasingly capable models limit the scale and duration of simulations. Sparse mixture-of-experts (MoE) architectures ...

---

### 4. [DSALT: Sparse Attention with Adaptive Windows and Content-Selected Landmarks](https://arxiv.org/abs/2612.17467v1)

**Authors**: Leonardo Cofone  
**Category**: cs.CL  
**Published**: 2026-12-14  
**Score**: 56.0  
**Type**: new  
**ArXiv ID**: 2612.17467v1  

#### Abstract
Softmax attention never assigns an exact zero, so every token mixes with every earlier one and each layer pulls representations toward a common average. We measure this pull with the Dobrushin coefficient $\rho$ of each attention matrix ($\rho<1$ means the layer contracts): dense attention contracts...

---

### 5. [RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving](https://arxiv.org/abs/2612.18163v1)

**Authors**: Juntong Wu, Junyi Chen, Yifei Liu, Rongqian Wang, Xuwei Li, Hao Zeng, Junbin Pan, Siqi Fan, Minghao Li, Liujie Zhang, Xianwei Zhao, Weihang Chen  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 47.5  
**Type**: new  
**ArXiv ID**: 2612.18163v1  

#### Abstract
Deploying large language models (LLMs) across heterogeneous accelerators and diverse serving workloads demands coordinated optimization across operator kernels, computation graphs, request schedulers, and collective communication. Recent coding agents have shown strong promise in isolated operator s...

---

### 6. [Treecode Attention: Multipole Far-Field Approximations for Sub-Linear Long-Context LLM Decoding on GPUs](https://arxiv.org/abs/2612.18616v1)

**Authors**: Berenger Bramas, Clement Flint  
**Category**: cs.LG  
**Published**: 2026-12-14  
**Score**: 47.5  
**Type**: new  
**ArXiv ID**: 2612.18616v1  

#### Abstract
Long-context LLM decoding is memory-bandwidth bound: each token streams the full KV cache from GPU memory at arithmetic intensity bounded by the GQA ratio G in {4, 7}, far below compute ridge points. Sparse KV methods discard unselected tokens, degrading perplexity and fidelity on diffuse or long-ra...

---

### 7. [RedRSI-RL: Recursive Self-Improvement of Post-Training Infrastructure via Memory-Driven Evolving Workflows and Runtime Co-Design](https://arxiv.org/abs/2612.18215v1)

**Authors**: Junyi Chen, Juntong Wu, Rui Yang, Benzhe Ning, Siqi Fan, Yifei Liu, Junbin Pan, Liujie Zhang, Weihang Chen  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 46.5  
**Type**: new  
**ArXiv ID**: 2612.18215v1  

#### Abstract
Recursive self-improvement (RSI) via coding agents offers a promising paradigm for automating ML infrastructure iteration. In our production post-training and reinforcement learning (RL) stack, tightly coupling distributed training (Megatron-LM), rollout sampling (SGLang), asynchronous orchestration...

---

### 8. [P4Ms: Privacy Measurements for Multistage and Multimodal Models](https://arxiv.org/abs/2612.17696v1)

**Authors**: Bart{\l}omiej Marek, Antoni Kowalczuk, Om Thakkar, Adam Dziedzic, Franziska Boenisch  
**Category**: cs.LG  
**Published**: 2026-12-14  
**Score**: 46.5  
**Type**: new  
**ArXiv ID**: 2612.17696v1  

#### Abstract
Large Multimodal Models (LMMs) are commonly trained in several distinct stages, integrating data from diverse modalities. While privacy risks are well studied for unimodal, pre-trained Large Language Models (LLMs), there is a lack of similar analyses for the complex multistage, multimodal training p...

---

### 9. [Separating Weight-Derived and Activation-Dependent Components of Adjacent-Layer KV Dependencies for KV Cache Compression](https://arxiv.org/abs/2612.18227v1)

**Authors**: Lixinran Tang, Wenxuan Zhou, Zhihao Qu, Shihong Hu, Baoliu Ye  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 43.5  
**Type**: new  
**ArXiv ID**: 2612.18227v1  

#### Abstract
Key-value (KV) cache compression is essential for reducing the persistent memory footprint of long-context large language model inference. However, existing methods either suffer substantial quality degradation under extremely low-bit compression or rely on calibration data and predictor fitting. In...

---

### 10. [Logits Don't Lie: Simple Supervision Rapidly Calibrates Reasoning Models](https://arxiv.org/abs/2612.18000v1)

**Authors**: Anirudh Chari, Anton Levonian, Joseph Ortega  
**Category**: cs.CL  
**Published**: 2026-12-14  
**Score**: 43.0  
**Type**: new  
**ArXiv ID**: 2612.18000v1  

#### Abstract
Despite great advances in the reasoning capabilities of large language models (LLMs), even highly accurate models can give confidently wrong answers, making them unreliable for consequential decision-making. State-of-the-art approaches to confidence calibration in reasoning models, such as reinforce...

---

### 11. [The Scar of RL: Membership Inference Attack for Reasoning Models](https://arxiv.org/abs/2612.18954v1)

**Authors**: Ilia Mahrooghi, Emmanuel Abbe, Antoine Bosselut  
**Category**: cs.LG  
**Published**: 2026-12-14  
**Score**: 42.5  
**Type**: new  
**ArXiv ID**: 2612.18954v1  

#### Abstract
Reinforcement learning (RL) is a critical post-training stage of frontier reasoning models. However, the prompts used during RL training are rarely disclosed, making it difficult to determine whether benchmark questions used to evaluate post-trained models were included during RL training, which wou...

---

### 12. [Paradifferential Neural Operators: Better Call Bony for Non-Linear PDEs](https://arxiv.org/abs/2612.19029v1)

**Authors**: Daniel Sanchez, Tolga Birdal, Stefanos Zafeiriou, Simone Foti, Massimiliano Esposito  
**Category**: cs.LG  
**Published**: 2026-12-14  
**Score**: 41.0  
**Type**: new  
**ArXiv ID**: 2612.19029v1  

#### Abstract
Neural Operators have emerged as powerful architectures for learning mappings between infinite-dimensional function spaces. While predominantly deployed as PDE surrogates, their broader promise in data-driven AI for Science requires models capable of rigorously resolving complex non-linear interacti...

---

### 13. [AAFT: Anatomy-Aware Federated Fine-Tuning for Communication-Efficient VLM Adaptation](https://arxiv.org/abs/2612.18712v1)

**Authors**: Weiying Zheng, Pengxin Guo, Zhiqi Yu, Jinkai Zheng, Mengting Liu, Liangqiong Qu  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 37.5  
**Type**: new  
**ArXiv ID**: 2612.18712v1  

#### Abstract
Federated fine-tuning offers a privacy-preserving way to adapt Vision-Language Models (VLMs), but its prohibitive communication overhead remains a pressing challenge. Existing communication-efficient FL methods treat parameter reduction as an isolated optimization problem, applying uniform compressi...

---

### 14. [DADR: Dependence-Aware Drafting and Revision for Sampling Text from Masked Diffusion Language Models](https://arxiv.org/abs/2612.18366v1)

**Authors**: Yixia Yu, Qingyue Zhu, Shengjie Wang  
**Category**: cs.CL  
**Published**: 2026-12-14  
**Score**: 34.0  
**Type**: new  
**ArXiv ID**: 2612.18366v1  

#### Abstract
Masked diffusion language models write in parallel: each forward pass predicts every masked position, and the decoder chooses which predictions to commit. Positions committed in the same pass are sampled independently, so this choice controls how much of the model's joint distribution is lost. Most ...

---

### 15. [Who Said What? Decomposing Modality Information in Multimodal Chain of Thought](https://arxiv.org/abs/2612.17452v1)

**Authors**: Chao Gao, Chaohui Guo  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 33.5  
**Type**: new  
**ArXiv ID**: 2612.17452v1  

#### Abstract
Multimodal large language models (MLLMs) exhibit strong reasoning capabilities, yet the relationship between their internal reasoning processes and explicit chains of thought remains unclear. In particular, it is difficult to determine whether a model's verbalized reasoning about a modality reflects...

---

### 16. [PMI-OE: Propagating Decision Uncertainty to Final Outcomes in Multi-Step LLM Systems](https://arxiv.org/abs/2612.17799v1)

**Authors**: Tianhao Wang, Yuzhe Ou, Lance M. Kaplan, Audun J{\o}sang, Dong Hyun Jeong, Jin-Hee Cho, Feng Chen  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 33.5  
**Type**: new  
**ArXiv ID**: 2612.17799v1  

#### Abstract
LLM agents solve complex tasks through multi-step decision processes, including intermediate reasoning and interactions with tools or environments, before producing a final answer or terminal state. Existing uncertainty quantification methods primarily measure uncertainty at the token, action, or tr...

---

### 17. [Learning to Revise When Updates Arrive Mid-Reasoning](https://arxiv.org/abs/2612.17973v1)

**Authors**: Kaiwen Zhong, Yuchen Gao, Yilun Hua  
**Category**: cs.CL  
**Published**: 2026-12-14  
**Score**: 32.0  
**Type**: new  
**ArXiv ID**: 2612.17973v1  

#### Abstract
Users often update the details of a request while a model is in the middle of producing a reasoning trace to solve it. An update can invalidate parts of the reasoning the model has already done, requiring it to reflect what has changed while preserving what remains correct. Recent work shows that su...

---

### 18. [SpectraNet: An Experimental Multimodal Spectroscopy Benchmark for Material Identification](https://arxiv.org/abs/2612.17756v1)

**Authors**: Yijun Gu, Jingyun Yang, Yongtao Liu, Haozhe Wang  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 31.5  
**Type**: new  
**ArXiv ID**: 2612.17756v1  

#### Abstract
Spectroscopic material identification combines measured signals, reference libraries and chemical interpretation. Evaluating these capabilities requires experimental data with explicit material identities and reference spaces. We introduce SpectraNet, a multimodal resource containing 241,194 experim...

---

### 19. [How Much Perceptual Information Does a Question Need? A Cumulative Textual-Information Audit of Multimodal Benchmarks](https://arxiv.org/abs/2612.18841v1)

**Authors**: Xiaosha Li, Qihui Yang, Christodoulos Benetatos, Junfei Liu, Pan Li, Yongyi Zang  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 31.5  
**Type**: new  
**ArXiv ID**: 2612.18841v1  

#### Abstract
A multimodal benchmark score mixes questions that need the image or audio with questions that can be answered without it. Benchmarks that screen out text-answerable questions treat this as a yes-or-no check; they do not tell how much of the image or audio a question needs. We measure this for each q...

---

### 20. [ImIBR: Inter-modal Information Bottleneck Reconstruction Framework for Robust Multimodal Learning with Incomplete Modalities](https://arxiv.org/abs/2612.18843v1)

**Authors**: Shiqin Han, Yuxia Lin, Haifeng Hu, Sijie Mai, Huiyan Luo  
**Category**: cs.LG  
**Published**: 2026-12-14  
**Score**: 31.5  
**Type**: new  
**ArXiv ID**: 2612.18843v1  

#### Abstract
Multimodal learning has achieved remarkable success by integrating complementary information from diverse modalities. However, in real-world scenarios, multimodal data are often missing due to sensor failures, data corruption, severely degrading model performance. Existing methods merely focus on sy...

---

### 21. [EfficientJev: Data-Free Typed Decision Acceleration with Binary Balanced Permutations](https://arxiv.org/abs/2612.17597v1)

**Authors**: Hyesung Jeon, Horia Margarit, Khushi Gupta, Jinwon Lee, Jae-Joon Kim  
**Category**: cs.CL  
**Published**: 2026-12-14  
**Score**: 25.5  
**Type**: new  
**ArXiv ID**: 2612.17597v1  

#### Abstract
Typed decisions have emerged for large language model agents to make frequent decisions efficiently in dynamically changing contexts. This efficiency comes from fast prefill-based option scoring instead of slow generation, but the scoring is largely biased by the option order. Permutation at runtime...

---

### 22. [IIT Patna at "ICMI 2026 Grand Challenge on Cross-Cultural Misogynistic Meme Detection (CC-MMD)"](https://arxiv.org/abs/2612.17797v1)

**Authors**: Venkata Bhuvan Kosuru, Vishnu Vardhini Allam, Kavya Jalumuru, Vasavi Gompa, Sravya Reddy Kalusani, Sai Bhaskari Guru, Bibek Das, Raj Raunak Kumar, Kumari Priya, Utsav Kumar Nareti, Saba Akram, Chandranath Adak  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 24.0  
**Type**: new  
**ArXiv ID**: 2612.17797v1  

#### Abstract
Misogynistic memes convey harm through the interplay of image and text, and whether a meme is perceived as misogynistic depends on the cultural background of the viewer. The ICMI 2026 CC-MMD Grand Challenge evaluates this setting on Tamil, Malayalam, Chinese, and English memes annotated from Indian,...

---

### 23. [SycoFarm: A Benchmark for LLM Sycophancy on Agricultural Knowledge](https://arxiv.org/abs/2612.18198v1)

**Authors**: Leikun Yin, Xiang Li, Haoze Yang, Yue Xu, Sitao Luan  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 23.5  
**Type**: new  
**ArXiv ID**: 2612.18198v1  

#### Abstract
Large language models (LLMs) are widely used by professionals engaged in agriculture tasks. This reliance on LLMs can significantly influence agricultural professionals' decision making in academic research, advisory practice, policy, and technology. However, current agriculture benchmark datasets a...

---

### 24. [Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards](https://arxiv.org/abs/2612.18356v1)

**Authors**: Zhixiang Liang, Yixiang Huang, Chenjing Cai, Hao Wu, Peihang Liu, Qi Liu, Qiqi Zhong, Jiuchong Gao, Jinghua Hao, Renqing He  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 23.5  
**Type**: new  
**ArXiv ID**: 2612.18356v1  

#### Abstract
Automatic Prompt Optimization (APO) aims to improve the capabilities of Large Language Models (LLMs), yet existing methods remain limited by their result-oriented nature. Training-free approaches often converge to suboptimal prompts, while training-based methods suffer from reward sparsity and lack ...

---

### 25. [HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering](https://arxiv.org/abs/2612.19018v1)

**Authors**: Jo\~ao Viterbo Vieira, Jos\'e P. Carvalho, A. Pedro Aguiar  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 23.5  
**Type**: new  
**ArXiv ID**: 2612.19018v1  

#### Abstract
Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations. They do not inherently learn continuously or maintain persistent memory, and their reasoning can be limited and difficult to audit. The performance of LLM-based systems depends bot...

---

### 26. [FIND: Boosting Gloss-Free Sign Language Translation with Fine-Grained Action Descriptions](https://arxiv.org/abs/2612.18503v1)

**Authors**: Rui Zhao, Xuewen Zhong, Yuegan Yi, Haoran Chen, Xiaoyun Zheng, Jiaqi Song, Yidong Chen  
**Category**: cs.CL  
**Published**: 2026-12-14  
**Score**: 23.0  
**Type**: new  
**ArXiv ID**: 2612.18503v1  

#### Abstract
Accurate sign language translation (SLT) relies on a precise understanding of sign actions. While gloss-based supervision has demonstrated empirical gains in SLT performance, its costly expert annotation and reliance on language-specific lexicons and conventions motivate a shift toward gloss-free SL...

---

### 27. [Lightweight Transformer Autoencoders Efficiently Compress 3D Molecular Structures](https://arxiv.org/abs/2612.17576v1)

**Authors**: Alex Souza Carvalho, Alessandro S. Nascimento  
**Category**: cs.LG  
**Published**: 2026-12-14  
**Score**: 22.5  
**Type**: new  
**ArXiv ID**: 2612.17576v1  

#### Abstract
Diffusion models have emerged as central pillars in structural biology and computational chemistry, underpinning state-of-the-art pipelines for \emph{de novo} 3D molecular design and structure-based generative modeling. While many generative systems rely on $SE(3)$-equivariant graph neural networks ...

---

### 28. [PolySplat: Workload-Regime-Aware Rasterization for 3D Gaussian Splatting](https://arxiv.org/abs/2612.18148v1)

**Authors**: Longzan Luo, Bin Cui, Xupeng Miao  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 22.0  
**Type**: new  
**ArXiv ID**: 2612.18148v1  

#### Abstract
Rasterization dictates the interactive budget of 3D Gaussian Splatting (3DGS). However, the comparative speed of modern CUDA rasterizers is typically evaluated on a narrow canonical benchmark, masking severe regime-dependent performance reversals. This limited scope hides three critical kernel-level...

---

### 29. [PolyCoSci: A Recurrent Agent Harness for Polymer Discovery with Molecular Dynamics](https://arxiv.org/abs/2612.19022v1)

**Authors**: Guoyue Xu, Renzheng Zhang, Yuhan Liu, Sobin Alosious, Mengzhao Jia, Zehong Wang, Qian Ouyang, Yanfang Ye, Meng Jiang, Tengfei Luo  
**Category**: cs.AI  
**Published**: 2026-12-14  
**Score**: 22.0  
**Type**: new  
**ArXiv ID**: 2612.19022v1  

#### Abstract
Polymers are widely used in thermal applications, but most amorphous polymers have low thermal conductivities in the range of 0.1 to 0.5 W/(m K). The chemical space of candidate polymers is enormous, and physical simulation predictions, e.g., molecular dynamics (MD), cost significant time and comput...

---

### 30. [LoRA Rank Allocation from a Searched Mixture of Three Layer Signals Gives No Gain over Uniform Rank: A Controlled Study](https://arxiv.org/abs/2612.18087v1)

**Authors**: Hironmoy Roy Rudra, Priyankan Biswas, Zamiul Rashid, Sabbir Hossain Prince, Md Musfikur Rahman Sifar, Farig Sadeque  
**Category**: cs.LG  
**Published**: 2026-12-14  
**Score**: 22.0  
**Type**: new  
**ArXiv ID**: 2612.18087v1  

#### Abstract
Low-rank adaptation (LoRA) gives every adapted layer the same rank. Several methods instead distribute a rank budget by an estimate of layer importance. We introduce and test one such design, task-specific dynamic LoRA (TSDLoRA). It scores each layer before fine-tuning by attention entropy, a gradie...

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
