<!--
Ready-to-paste README for https://github.com/MrShahzebKhoso/Awesome-Weight-Space-Programming
Updated 14 Dec 2026. All paper, code, and blog links were taken from the papers themselves
or the founding essay, and the blog/community links were opened and checked on 25 Nov 2026.
Entries added in the December 2026 update are linked to their arXiv/DOI pages; code links are
included only where verified from the source.
-->


# Awesome Weight-Space Programming (WSP)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Research Collection](https://img.shields.io/badge/collection-research-blue)
![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen)
![Last Updated](https://img.shields.io/badge/updated-December%202026-orange)

**A curated research hub for Weight-Space Programming (WSP): research papers, implementations, benchmarks, reproducibility studies, technical discussions, and emerging applications.**

Weight-Space Programming explores how general-purpose Large Language Models (LLMs) can directly **read, write, and edit neural network weights** using natural-language specifications and programmatic tools, without conventional gradient-based training.

This repository tracks the rapidly emerging WSP research ecosystem, from its introduction at MIT CSAIL to new approaches in neural network synthesis, model editing, capability installation, interpretability, verification, and scientific applications.

Whether you are an **AI researcher, machine learning engineer, developer, graduate student, or someone exploring LLM-based neural network programming**, this collection is intended to help you discover relevant research and reproduce experiments.


## Featured Publication

📖 **[Weight-Space Programming: A Scoping Review of an Emerging Paradigm for Gradient-Free Neural Network Synthesis, Editing, and Auditing](https://doi.org/10.5281/zenodo.25206118)**

An early-stage scoping review of the emerging WSP research landscape, examining its capabilities, limitations, research taxonomy, and open challenges. The **second edition (December 2026)** expands the synthesized corpus from 15 to **54 primary studies** (39 new), adds a benchmark-landscape survey, a systems/FWSP treatment, and a section on training-free backdoors, and situates the review alongside the concurrent independent survey by Türkoğlu.

**[📄 Read the Paper (PDF)](https://zenodo.org/records/25206118)** · **[🔗 DOI: 10.5281/zenodo.25206118](https://doi.org/10.5281/zenodo.25206118)**

---


## Start Here

- 📖 [Foundational Work: Sparks of Weight-Space Programming](#foundational-work)
- 📚 [Research Papers and Surveys](#surveys)
- 🧪 [Benchmarks and Evaluations](#benchmarks--evaluation)
- 💻 [Open-Source Implementations](#replications--reproductions)
- 🧠 [Technical Approaches and Applications](#reading--auditing-weights)
- 🔬 [Related Research and Foundations](#background-related-lines-of-work)
- 🤝 [Contribute Research or Implementations](#contributing)

## What is Weight-Space Programming?

Weight-Space Programming (WSP) is an emerging paradigm introduced by Rikiya Takehi, Jayden Teoh, Alex Zhang, and Omar Khattab at MIT CSAIL in November 2026.

It investigates whether LLMs can operate directly on neural network parameters as programmable objects.

The three core operations are:

- **Read:** Interpret existing neural network weights and infer their learned behavior.
- **Write:** Construct neural network weights from scratch based on a specification.
- **Edit:** Modify existing weights to change, repair, or extend model behavior.

Unlike conventional neural network training, WSP explores gradient-free, LLM-directed parameter construction and modification.

This collection distinguishes direct WSP research from related historical approaches such as hypernetworks, model merging, fast-weight programming, and conventional model editing.

---


## Contents
- [Surveys](#surveys)
- [Foundational Work](#foundational-work)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Reading & Auditing Weights](#reading--auditing-weights)
- [Writing Weights from Scratch](#writing-weights-from-scratch)
- [Editing, Repair & Capability Installation](#editing-repair--capability-installation)
- [Systems, Runtimes & Verification](#systems-runtimes--verification)
- [Security & Safety](#security--safety)
- [Robotics & Control](#robotics--control)
- [Critical Perspectives](#critical-perspectives)
- [Replications & Reproductions](#replications--reproductions)
- [Community Extensions (Blogs & Code)](#community-extensions-blogs--code)
- [Commentary & Critiques](#commentary--critiques)
- [Background: Related Lines of Work](#background-related-lines-of-work)
- [Summary Table](#summary-table)
- [Contributing](#contributing)

---

## Surveys

- **[Weight-Space Programming: A Scoping Review of an Emerging Paradigm for Gradient-Free Neural Network Synthesis, Editing, and Auditing](https://doi.org/10.5281/zenodo.25206118)**: *Shahzeb Khoso (NUST)*, 27 Nov 2026 (v1); second edition Dec 2026. A scoping review built around a read/write/edit taxonomy, a qualitative study appraisal, cross-cutting findings, and open research challenges. The **second edition synthesizes 54 primary studies** (15 from v1 + 39 new), adds a benchmark-landscape and systems/FWSP treatment, a training-free-security section, and a per-study extraction table. Published as a preprint on Zenodo.

  **[📄 Read the paper (PDF)](https://zenodo.org/records/25206118)** · **[🔗 DOI: 10.5281/zenodo.25206118](https://doi.org/10.5281/zenodo.25206118)**

- **[Weight-Space Programming with Large Language Models: A Survey](https://github.com/bturkoglu/weight-space-programming-survey)**: *Bahaeddin Türkoğlu (Ankara University)*, Preprints.org, 25 Nov 2026. A concurrent, independent survey of 70 reports (54 primary studies) that links every extracted claim to a verbatim source passage, proposes a four-axis taxonomy (operation, protocol, mechanism, scope), maps 11 application areas, and contributes the **WSP-12** reporting checklist. Reports that a simpler method matched the LLM in 34 of 54 studies, and ships a public coded corpus.


## Foundational Work
- **[Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights](https://rikiyat.github.io/blog/weight-space-programming/)**: *Rikiya Takehi, Jayden Teoh, Alex Zhang, Omar Khattab (MIT CSAIL)*, 2 Nov 2026. The essay that named the field. GPT-6 Astra reads, edits, and writes weights. Editing could unmask a hidden ability but not add a missing one. A "Response to Comments" section was added on 12 Nov. [[💻 logs](https://github.com/RikiyaT/lm_understand-logs)] [[🤗 edited model](https://huggingface.co/RikiyaT/Qwen3.5-0.8B-weight-space-programming)] [[demo](https://huggingface.co/spaces/akhaliq/weight-space-programming-demo)]

## Benchmarks & Evaluation
- **[Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?](https://arxiv.org/abs/2612.04093)**: *Lang Gao, Shangxuan Chen, Jinghui Zhang, Chenxi Wang, Xiuying Chen (MBZUAI, Cambridge)*, 2 Dec 2026. 65 faulty domain classifiers (ResNet-18, DistilBERT, small MLP) whose faults come from poisoned or deleted training data or deployment errors; seven LLM editors try to fix them by editing weights while labeled examples, tools and fault disclosure vary. Pass rate is 62% with the fault disclosed and model runs, and 4% with the fault undisclosed and weights read as text. [[code]](https://github.com/HeartyHaven/Bench-DoReMi)
- **[WeightBench: Evaluating Language Models as Weight-Space Programmers](https://arxiv.org/abs/2611.18553)**: *Aayush Marasini, Barsat Khadka, Nick Rahimi (U. Southern Mississippi)*. 42 tasks in 5 tracks (read, fix, write, impossible-edit recognition, data-free compression) on networks of 2K–7B parameters. Agents run in an OS-level sandbox with a metered NumPy and a hash-chained ledger. Claude Opus 5.5 reaches a macro score of 0.535. [[💻 code](https://github.com/Aayush-Marasini/WeightBench)]
- **[IWIBench: Evaluating Gradient-Free Model Driven Intra-weight Injection](https://arxiv.org/abs/2611.08647)**: *Chris von Csefalvay, Pranav Doma, Achyuthan Unni Krishnan, Tamás Földi*, 5 Nov 2026. Measures how well LLM "editors" modify the weights of a smaller target model (typically Gemma 3 4B IT) to meet ten text-editing objectives.
- **[Exploring Weight-Space Programming: Capabilities, Generalization, and Limitations](https://arxiv.org/abs/2611.09382)**: *Junru Hu et al. (Shanghai AI Laboratory, Tongji, Fudan)*. 16 editing trajectories over 7 benchmarks on Qwen3.5-0.8B and 9B. On the 0.8B model, gains reach +36.7 points, and a 1,023-parameter edit gives +29.5 on MATH-500. The 9B model gains little, and 6 of 16 trajectories keep the original weights. [[🌐 homepage](https://wsp-scope.github.io/)] [[💻 code](https://github.com/WSP-Scope/WSP-Scope-Project)]
- **[Generalization, Explainability and Limitation of Weight-Space Programming (WEBench)](https://arxiv.org/abs/2611.37841)**: *Ali Sharifi-Zarchi, Amir Bahmani (Stanford)*. 210 tasks across 56 families with an iterative hardening ladder. GPT-6 Astra passes 83% overall and all constructed-weight tasks, but fails in all ten categories on learned weights graded on unseen real data.
- **[How Much Weight Can Your LLM Bench? Benchmarking WSP on Open Language Models (OpenWSP)](https://arxiv.org/abs/2611.36676)**: *Pedro Moreira (MIT), Leonida Lumburovska (UZH, ZHAW)*. 152 tasks on open language models (360M–1.7B). The best agent (GPT-6.1 Sol) scores 51/100; the best open-weights agent (Qwen3.8-27B) scores 7.5, a large commercial/open gap.
- **[BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks](https://arxiv.org/abs/2612.10537)**: *Yucheng Yuan et al. (Stanford, CMU, Toronto, Harvard, USC)*. 74 biomedical tasks across 24 domains. Agents write every weight from a task card with no examples and match models trained on dozens to hundreds of labels, with sparse, interpretable computations.

## Open-Source Implementations and Tools

A collection of codebases, experimental implementations, and tools
for reproducing and extending Weight-Space Programming research.

| Project | Description | Framework / Tools |
|---|---|---|
| [WeightBench](https://github.com/Aayush-Marasini/WeightBench) | WSP evaluation benchmark | Python |
| [WeightCode](https://github.com/Gen-Verse/WeightCode) | Reusable weight-program installation | See repository |
| [WeightLoop](https://github.com/limengran98/WeightLoop) | Experimental-feedback-driven weight editing | See repository |
| [WSP-Scope](https://github.com/WSP-Scope/WSP-Scope-Project) | WSP experiments and evaluations | See repository |
| [Quantum WSP](https://github.com/DebarshiKunduPSU/Quantum-Weight-Space-Programming) | Weight programming for quantum circuits | See repository |

## Reading & Auditing Weights
- **[Weight-Space Programming for Auditing Clinical Decision Networks](https://arxiv.org/abs/2611.05341)**: *Humza Nusrat, Omar Nusrat (Henry Ford Health, Michigan State, Toronto Metropolitan)*. Claude Opus 5.5 audits radiotherapy decision networks (433–4,801 parameters) blind. It names the broken rule in 16 of 18 flawed networks and repairs each by a median of 3 parameters, but it cannot certify that a network is correct. [[💻 code](https://github.com/hnusrat1/weightspace-rt)]
- **[Replicating and Extending WSP: Frontier LLMs Compile Programs into Weights and Read Input Layers](https://arxiv.org/abs/2611.21449)**: *Roksana Goworek, Alexander Hickey, Federico Nanni, Martin O'Reilly (The Alan Turing Institute)*. Writing reproduces (Breakout 514/550/307); written networks are compiled programs (decompiled to Python matching 49,189 states); reading is mostly reading the input layer (chance when weights are shuffled); poisoned LMs detected 10/10 but the trigger is never found.
- **[Same Fix, Different Weights: Replicating Weight-Space Programming with Claude](https://arxiv.org/abs/2611.20953)**: *Subham Kundu (TCG Crest)*. A pre-registered replication with Claude Opus 5.5. One-shot edits take MountainCar 0→100% and LunarLander 0→85.6%, and MATH-500 6.7→58.1%, but every helpful edit acts at the output (norm scaling ≈ a temperature change), and reading answers follow priors.
- **[Compiling Known Rules into Compact Neural Agents: Weight-Space Programming on Unseen Games](https://arxiv.org/abs/2611.16981)**: *Jens Lehmann (Amazon, TU Dresden)*. On 20 privately authored game families, the best writer solves 56% of held-out episodes, but the same writers' Python programs solve 97–100%. Written networks are "programs in network form" (93% of parameters exactly zero) that fail when trained from scratch (1%).
- **[Reading, Writing and Repairing Game-Theoretic Policies in Weight Space](https://arxiv.org/abs/2611.31979)**: *Ancil Crayton (Algoverse AI Research)*. On exactly-checkable repeated-game policies (1,218 weights), reading is nearly solved (program recovered in 62/66 replies) and the optimum is reached 20/20 when an evaluator compiles the stated policy, but repair is the exception (4/18).
- **[Extinguishing the Sparks of Weight-Space Programming: What Frontier LLMs Actually Do](https://arxiv.org/abs/2612.07194)** ⚠️: *Laven Srivastava, Harsh Nandwani (Perssonify)*. Retrained Pong networks and swapped generators are mis-identified from surface weight cues; planted-fault repair succeeds in 3/12 cases from weights alone and 9/12 with 64 labelled examples.
- **[From Diagnosis to Repair: An Empirical Study of Weight-Space Programming](https://arxiv.org/abs/2612.14947)**: *Fabian Schmeisser, Nauman Riaz, Khola Naseem, Nabeel Khalid, Andreas Dengel, Sheraz Ahmed (DFKI, RPTU)*. Across 629 editing sessions on MNIST/Fashion-MNIST, LLMs reverse parameter faults without identifying the cause; 146 of 147 accepted repairs modify only output-layer parameters.

## Writing Weights from Scratch
- **[Weight-Space Programming for Medical Imaging: Do We Still Need Training Data?](https://arxiv.org/abs/2611.12066)**: *Maximilian Lindholz et al. (Charité – Universitätsmedizin Berlin, BIH, et al.)*. LLMs write LeNet-style CNN weights without seeing any images. They are above chance on all six MedMNIST tasks (mean AUC 0.72), but Adam trained on 256 labels still wins (0.83). [[💻 code](https://github.com/MaximilianLindholz/weight-space-programming-medical)]
- **[Weight-Space Programming for Materials Science](https://arxiv.org/abs/2611.22013)**: *Sk Md Ahnaf Akif Alvi, Raymundo Arróyave (Texas A&M)*. LLM-written networks rank candidates with zero labels (alloys ρ = 0.64–0.79) and serve as Gaussian-process prior means. They help most in the first tens of labels. [[💻 code](https://github.com/sheikhahnaf/weightspace-programming-for-material-science)]
- **[Mixed Signals: Weight-Space Programming for EEG and ECG](https://arxiv.org/abs/2611.13758)**: *Dara Varam, Taraneh Aminosharieh Najafi, David Atienza (EPFL ESL)*. Written biosignal networks match gradient descent with 6× fewer training subjects. The LLMs cannot improve already well-trained networks. [[🌐 project](https://daravaram.github.io/BioWSP)]
- **[Weight-Space Programming of Variational Quantum Circuits](https://arxiv.org/abs/2611.11537)**: *Debarshi Kundu, Swaroop Ghosh, Vasant Honavar (Penn State)*. The LLM writes circuit angles without an optimizer: 95–100% of the VQE spectrum and the exact H₂ ground state in closed form. Accuracy falls to chance once a circuit passes 30 opaque weights. [[💻 code](https://github.com/DebarshiKunduPSU/Quantum-Weight-Space-Programming)]
- **[Weight-Space Programming of Policies and Their Verification via Model Checking](https://arxiv.org/abs/2611.11604)**: *Dennis Gross (artigo.ai)*. DeepSeek-V4-Pro and Kimi-K3.1-Pro write RL policy weights, which are verified against PCTL requirements with Storm/COOL-MC. All 18 created policies reach the optimal probability. [[💻 code](https://github.com/LAVA-LAB/COOL-MC/tree/wsp_verified)]
- **[Weight-Space Programming Doesn't Need Transformers](https://arxiv.org/abs/2611.22055)**: *Hyunjong Ok, Jaeho Lee (POSTECH)*. Free to design their own models, LLMs write sparse associative tables, reaching up to 54.4% on ARC with about 1,800× fewer parameters than their best written Transformer. [[🌐 project](https://wsp-no-transformer.github.io)] [[💻 code](https://github.com/effl-lab/Weight-Space-Programming)]
- **[Interpretable weight-space programming builds transparent transformers and brain encoding models](https://arxiv.org/abs/2611.18114)**: *Yash Mehta, Chandan Singh, Weijia Xu, Richard J. Antonello, Adeen Flinker, Nima Mesgarani, Michael F. Bonner, Nebojsa Jojic, Jianfeng Gao*, 13 Nov 2026. An LLM agent builds interpretable models (transformers and brain encoding models) by writing their weights and features in code, without backpropagation. [[💻 code](https://github.com/csinva/weight-space-programming-autoresearch)] [[📝 report](https://csinva.io/weight-space-programming-autoresearch/analyze/toy_examples/report.html)]
- **[Zero-Shot WSP Across a Difficulty-Graded Ladder of Two-Player Games](https://arxiv.org/abs/2611.09271)**: *Eduardo C. Garrido Merchán (U. Pontificia Comillas)*. Constructions are exact wherever optimal play admits a local certificate a single forward pass can check, but collapse where competent play needs multi-move planning (chess endgames fall from 85–100% one-ply to <10% full play).
- **[Zero-Shot WSP for Prediction and Classification in Structured Datasets](https://arxiv.org/abs/2611.19292)**: *Eduardo C. Garrido Merchán (U. Pontificia Comillas)*. Writing every weight from an in-context tabular dataset, the frozen network matches the closed-form optimum where it is linear and beats fitted baselines (incl. gradient descent) on some rungs, but fails on structure oblique to its coordinates.
- **[Neural Engineering with WSP: Efficient Tabular Predictors Built by LLMs (CoreWSP)](https://arxiv.org/abs/2612.01168)**: *Janis Zenkner, Christian Bartelt, Markus Herre, Mihail Birsan (TU Clausthal)*. Engineered sparse ReLU networks (median 238 nonzero weights) sit on the accuracy–latency Pareto front of TabArena and run 238× faster than a tabular foundation model; the same architecture trained by gradient descent is worse on 22 of 30 tasks.
- **[Physics2Weight: NN Architecture and Weight Generation from Physical Laws Using LLMs](https://arxiv.org/abs/2611.12954)**: *Shogo Sato, Tomoyasu Shimada, Kazuhiko Murasaki, Takashi Sano (NTT, Inc.)*. Generates physics-informed-neural-network weights and architectures directly from governing equations for four PDEs, with lower error than conventionally trained PINNs on simpler equations but trouble on nonlinear PDEs.
- **[Can an LLM Write a Medical Classifier's Weights? A Controlled Test on Pediatric Chest X-rays](https://arxiv.org/abs/2612.08165)**: *Mahd Hindi, Khaled AlHassani, Abdulla AlKaabi, Fady Alnajjar, Salah Bouktif (UAE University)*. LLM-written CNNs reach AUROC ≈0.85 (above a CNN trained on 782 images, below full training), but a fixed edge-filter bank with no LLM scores higher still (0.893).
- **[Initial Controlled Studies of WSP in Biological Foundation Models](https://arxiv.org/abs/2612.02470)**: *Daanish Qureshi, Aakash Patel, Syed Asad Rizvi, David van Dijk (Yale)*. Editing 256–768 weights of a 14M Cell2Sentence model induces recognition of unseen cell types (recall 0→0.787 for NK cells), but a marker-gene list with no model recovers more of them.

## Editing, Repair & Capability Installation
- **[WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming](https://arxiv.org/abs/2611.25476)**: *Bo Li et al. (U. Macau, NUS, CUHK, Oxford, Stanford, Peking, …)*. A frozen LLM writes executable "weight programs" that install new computations. Rerun on 5 independently trained ViTs with no further LLM calls, the programs keep 83–110% of their gains. [[💻 code](https://github.com/Gen-Verse/WeightCode)]
- **[WeightLoop: Weight-Space Programming with Experimental Feedback](https://arxiv.org/abs/2611.07319)**: *Mengran Li et al. (HKISI, U. Macau, UBC, Westlake, …)*. Turns experimental measurements into persistent, validated weight edits, cutting error on scientific predictors by 5.1–18.6%. [[💻 code](https://github.com/limengran98/WeightLoop)]
- **[Can Weight-Space Programming Alter Learned Ethical Priorities?](https://arxiv.org/abs/2611.24330)**: *Kai Yi Ji*. A weight edit shifts how concept-supervised text readers trade honouring a pledge against benefiting more people. Exploratory work with an alignment angle.
- **[Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?](https://arxiv.org/abs/2611.28833)**: *Guoming Ling, Shanshan Zhong, Kaixuan Zhang, Zhongzhan Huang (CMU, MilkThink)*. Qwen3.5-0.8B edits its own weights as both editor and solver, raising GSM8K 11.8→62.2% and MATH500 7.0→32.2% by as few as 16 parameters — but the model shows little understanding of its edits and random search sometimes matches it.
- **[WSP Writes In-Context Learning and Matches Fine-Tuning in Language Models](https://arxiv.org/abs/2611.26841)**: *Konstantinos Skianis, Aristidis Likas (U. Ioannina)*. Editors measure the in-context-learning task vector and write it into near-silent MLP units, matching ICL and fine-tuning (LoRA included) while modifying 0.002–0.9% of parameters.
- **[Writing Weights or Training Them? Spatial Reasoning through WSP and Low-Rank Adaptation](https://arxiv.org/abs/2611.27089)**: *Yalin Yang, Xiao Huang, Yanan Wu, Hao Yang, Ryan Zhenqi Zhou (WVU, Emory, UCA, Cornell, Yale)*. WSP gives modest, consistent gains while preserving neighbouring skills, whereas a rank-1 LoRA adapter reaches near-perfect target accuracy but causes catastrophic forgetting of distance tasks (94%→0–2%).
- **[WSP Changes How an LLM Uses Python for Computational Biology](https://arxiv.org/abs/2611.20566)**: *Makoto Sato (Kanazawa University)*. An Opus-5.5 edit of Qwen3.5-0.8B raises technically-correct answers from 64 to 100 and cuts repeated Python calls from 1,834 to 1,044, changing submission discipline more than reasoning.
- **[WSP and Mechanistic Interpretability for Model Editing in Particle Physics](https://arxiv.org/abs/2611.27079)**: *Raphaël Bonnet-Guerrini, Johann Ioannou-Nikolaides, Troels Petersen (Milano, INFN, Niels Bohr Institute)*. LLM agents remove an infrared-safety flaw from a jet foundation model in 50 queries, matching a sparse-autoencoder repair and changing far fewer parameters than fine-tuning.
- **[Can a Frontier LLM Repair a Quantized Network by Tool-Free WSP?](https://arxiv.org/abs/2611.33031)**: *Steffen Urban (Independent)*. Reading a 20K-parameter CNN's weights as text, Opus 5.5 performs 4-bit post-training quantization by hand (per-kernel error balancing across 2,200 kernels), recovering 77.95% accuracy versus 60.4% for round-to-nearest. [[💻 code](https://github.com/urbste/weight-space-programming-ptq)]
- **[What Does WSP Add to Diffusion Editing? Program Construction vs Score-Guided Refinement](https://arxiv.org/abs/2611.22228)**: *Zitian Gao, Jingyi Xu, Ziqi Han, Chengkai Lei, Ye Liu, Liangliang Shi (Fudan, SIMIS, Tencent)*. One-shot programs raise fresh-scene joint success by +10 points on Stable Diffusion 1.4, but a preregistered score-guided revision pipeline shows no advantage over a strong hand-written baseline.
- **[TowerBridge: Bridging the Dual-Encoder Modality Gap via WSP](https://arxiv.org/abs/2611.31233)**: *Hani Alomari, Md Atabuzzaman, Chris Thomas (Virginia Tech)*. An agent's CLIP edits are distilled into a closed-form recipe that improves COCO retrieval on all 21 checkpoints (+16.8 RSUM), including 8 unseen by the agent, with ≤0.5-point drop in ImageNet accuracy.
- **[Reparameterizing Your Object Detectors for Weight Space Programming (IR-ODWSP)](https://arxiv.org/abs/2611.29882)**: *Chien-Yao Wang (Academia Sinica)*. Naive WSP collapses modern detectors with false-positive avalanches; lifting layers into a reparameterized subspace improves all 26/26 MS COCO settings at zero extra parameters or FLOPs. [[💻 code](https://github.com/WongKinYiu/ODWSP)]
- **[PAWP-TTS: Phoneme-Aware Weight Programming for Compact Bilingual English–Nepali Speech Synthesis](https://arxiv.org/abs/2611.29455)**: *Firoj Paudel*. Inspection-guided weight edits show real selectivity (27:1 on word-boundary pauses with 96 weights) but no accuracy gain beyond controls; two apparent targets proved to be label or phonology artifacts. [[💻 code](https://github.com/Firojpaudel/PAWP_TTS)]
- **[WSP for Improving Image-Restoration Diffusion Models: Technical Conjectures and a Recursive Improvement Loop](https://arxiv.org/abs/2611.04268)** 📝: *Zhuoran Zheng, Doubao (NJUST)*. A position/conjecture paper proposing a diagnose→edit→evaluate loop for restoration UNets; the numerical estimates are stated as hypotheses requiring empirical validation.
- **[Weight-Space Programming with Claude Mythos](https://doi.org/10.5281/zenodo.24036187)** 📄: *Keyvan Hardani (Keyvan.ai)*, Zenodo report, 7 Nov 2026. Replicates the Qwen math edit (7.3→32.5%), implants a repetition-detector circuit into four silent MLP units (→58.7%), and adapts a hardware thermal surrogate to 0.17 K error.
- **[Language Model-Guided WSP for Underwater Image Enhancement](https://doi.org/10.21203/rs.3.rs-11687705/v1)** 📄: *Ali Hosseini, Saeed Sedighi (Islamic Azad University of Shiraz)*, Research Square preprint, 24 Nov 2026. A validation-gated commit/rollback loop lets a small LM commit reliable edits within two evaluations; a frontier agent multiplies the gated gains up to 6× while touching 100× fewer weights.

## Systems, Runtimes & Verification
- **[W-ISA: Transactional Execution of Weight-Space Intervention Programs](https://arxiv.org/abs/2611.13232)**: *Ekrem Aksoy*. A shape-checked instruction set and transactional runtime that applies, measures, and rolls back weight interventions. Its edits match PyTorch hooks to within 1.84×10⁻⁴ logit difference.
- **[NCP: Verifier-Guided Optimization of Weight-Space Control Policies](https://arxiv.org/abs/2611.13236)**: *Ekrem Aksoy*. A closed-loop control plane that separates a model's inference data plane from the policy selecting temporary interventions (built on W-ISA). In its reported run a verifier gate archived every candidate and kept the original policy — an honest null result in systems form.
- **[Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework (FWSP)](https://arxiv.org/abs/2611.34612)**: *Lin Yao (SJTU, Zhongguancun Academy)*. Expresses diverse editing problems as closed-form linear-algebra solves with **no LLM tokens**. Standalone FWSP leads OpenWSP (86.49 vs GPT-6.1 Sol 77.93) and beats Opus 5.5 on WeightBench loop termination; as a tool it lifts live agents dramatically. A direct measurement of how much of WSP reduces to algebra the LLM need not author.
- **[Weight-Space Programming for THOX Edge Models: Evidence Review, Small-Scale Recreation, and a Signed Patch Channel](https://doi.org/10.5281/zenodo.23955394)** 📄: *Craig Ross, Tommy Xaypanya (THOX.ai)*, Zenodo report, 4 Nov 2026. Re-verifies that the released Qwen edit rebuilds bit-exactly (130,188 entries) and specifies a signed weight-patch channel that slices an exact patch to tens of kilobytes, gated behind a pre-registered bar.

## Security & Safety
- **[Can LLMs Write Backdoors? An Empirical Security Study of Weight-Space Programming](https://arxiv.org/abs/2611.17395)** ⚠️: *Zhaojia Wang, Jiucui Lu, Zheng Li (Shandong University)*. General-purpose LLMs, given only natural-language instructions, inject trigger-dependent backdoors across an MLP, ResNet-18, and Qwen2.5-0.5B while preserving clean accuracy — as few as six parameters for the MLP; only GPT-6 Astra succeeds across all three targets.
- **[TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425)** ⚠️: *Ahaan Dabholkar, Harshvardhan Patel, Michalis Polychronakis, Saurabh Bagchi (Purdue, Stony Brook)*. Claude Opus 5.5 and Mythos 5.2 agents co-design an imperceptible visual trigger and the weight edit that activates it, reaching 93–100% attack success on content moderation and 78–100% on OCR while preserving clean accuracy.
- **[FedReason: LLMs as Weight-Space Meta-Aggregators for Heterogeneous Federated Learning](https://arxiv.org/abs/2611.08383)**: *Ali Mohammadi Ruzbahani, Abbas Yazdinejad, Hadis Karimipour (U. Calgary, U. Regina)*. An LLM inspects client models on a federated-learning server and writes the aggregation rule, excluding sign-flipping Byzantine clients from the first round (+1.26 pp over FedAvg), though it does not beat the training-based SCAFFOLD.

## Robotics & Control
- **[Weight-Space Programming for Tractor Guidance Controller (Weight-Space Engineering)](https://arxiv.org/abs/2611.21958)**: *Timo Oksanen (TUM, Aalto)*. GPT-6 Astra and Claude Fable 5.1/5.2 edit and write a 253-parameter steering controller; both LLM-written controllers steer a real tractor with errors comparable to pure pursuit. Coins the term "Weight-Space Engineering."
- **[Weight-Space Programming for Targeted Repair of Robot Foundation Models](https://arxiv.org/abs/2611.31715)**: *Kyle Coelho, Eugen Solowjow (Siemens Research)*. A Claude Opus 5.5 agent inspects a Pi0.5 vision-language-action model and fixes closed-loop manipulation failure modes by editing ~6,000 parameters (0.0002% of the model) without new data.

## Critical Perspectives
- **[Can an LLM Actually Reason and Program about Neural Network's Weights or is it just Memorization on Steroids?](https://arxiv.org/abs/2611.08070)** ⚠️: *Nazmus Sakib Ahmed (BRAC University)*. Argues that zero-shot weight *reading* is "local arithmetic plus dataset priors", not weight-flow tracing. Proposes a label-permutation and forward-pass auditing protocol. [[📝 blog version](https://sakibbai.com/posts/2026-11-05-llm-weight-space-programming/)]
- **[Weight-Space Programming for Vision–Language Model Repair](https://arxiv.org/abs/2611.23615)** ⚠️: *Avinash Goutham Aluguvelly (UT Austin)*. Shows that planted-fault repairs can depend on numeric traces (low-order bits) rather than understanding. Recommends reporting the weight number format and including a rounded control.
- **[Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability?](https://arxiv.org/abs/2611.38097)** ⚠️: *Xinye Yang, Yuli Wang, Harrison Bai (CU Anschutz, JHU)*. Introduces a "beyond-reach" test and finds that disabling thinking-mode alone recovers 93% of the famous Qwen edit's gain; matched on finished samples, thinking-off solves more beyond-reach problems than the edit. The edit mostly *releases* ability rather than *adding* it.
- **[Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model](https://arxiv.org/abs/2611.39858)** ⚠️: *Khalil Hennara, Muhammad Hreden, Sara Chrouf, Safwan AlModhayan (Misraj AI)*. Agents find real closed-form edits that cut English OCR error by up to 46%, but where the model lacks a skill (reading Arabic handwriting) no edit supplies it, and proxy-optimized edits shrink on held-out data. Argues WSP needs a human in the loop.

## Replications & Reproductions
- 🧪 **[Qwen 3.8 27B on my laptop can interpret model weights, too](https://simonwillison.net/2026/Nov/3/qwen-can-interpret-model-weights/)**: *Simon Willison*, 3 Nov 2026. A local open-weight model identifies Atari games from raw policy weights using a prompt from the Sparks essay.
- 🧪 **[MatinKhajavi/Weight-Space-Programming](https://github.com/MatinKhajavi/Weight-Space-Programming)**: *Matin Khajavi*. Replicates the eight Sparks experiments with Claude Opus 5.5 and Claude Fable 5.1 instead of GPT-6 Astra.
- 🧪 **[statsleelab/weight_space_programming](https://github.com/statsleelab/weight_space_programming)**: Pure NumPy/SciPy reproduction of all eight Sparks experiments, with a bilingual (EN/KO) interactive guide.

## Community Extensions (Blogs & Code)
- 📝 **[We Asked Opus-5.5 to Edit π0.5's Weights. AutoResearch Made It Happen.](https://cuzyoung.github.io/robotics-weight-editing/en/)**: *Ziyang Gong et al.* Edits a π0.5 vision-language-action robot policy and reports faster real-robot bottle placement at unchanged success.
- 📝 **[Can Opus 5.5 teach an image model what "no" means?](https://sabhyachhabria.com/writing/weight-space-negation/)** *(work in progress)*: *Sabhya Chhabria*, 2 Nov 2026. Edits about 0.02% of Stable Diffusion 3.5 Medium's text-encoder weights to reduce negated objects appearing in images.
- 📝 **[Piano to flute, one weight edit](https://manaskarra.com/blog/magenta-wsp)**: *Manas Karra*, 8 Nov 2026. A single matrix edit to Magenta RealTime's style adapter turns a piano prompt into flute. Judged by the author's own listening.
- 💻 **[brunicardoso/weight-space-programming-genomics](https://github.com/brunicardoso/weight-space-programming-genomics)**: A preregistered, blinded test of whether an LLM agent can detect and repair a planted shortcut in a genomics CNN. Detection was narrowly supported; repair was not.

## Commentary & Critiques
- ⚠️ **[LLMs are not superhuman at reading and writing neural network weights](https://www.seangoedecke.com/llms-are-not-superhuman-at-reading-and-writing-neural-network-weights/)**: *Sean Goedecke*, 3 Nov 2026. Argues that a skilled ML researcher could do the essay's reading tasks and its Qwen fix.
- ⚠️ **[The "Astra can read and write weights to improve Qwen" post is misleading](https://honnibal.dev/blog/astra-read-write-misleading)**: *Matthew Honnibal*, 3 Nov 2026. Argues the essay blurs tool-free reading of raw weights with experiments that use Python or run the network.

## Background: Related Lines of Work
WSP is defined against these older ideas, so they are useful context. They are **not** WSP themselves.

- **Weights as programs:** [Software 2.0](https://karpathy.medium.com/software-2-0-a64152b37c35) (Karpathy, 2017).
- **Program-to-weight compilers:** [Tracr: Compiled Transformers as a Laboratory for Interpretability](https://arxiv.org/abs/2301.05062) (Lindner et al., NeurIPS 2023).
- **Networks that generate weights:** [HyperNetworks](https://arxiv.org/abs/1609.09106) (Ha et al., ICLR 2017); [Neural Network Diffusion](https://arxiv.org/abs/2402.13144) (Wang et al., 2024).
- **Fast-weight programmers:** [Learning to Control Fast-Weight Memories](https://doi.org/10.1162/neco.1992.4.1.131) (Schmidhuber, Neural Computation 1992); [Linear Transformers Are Secretly Fast Weight Programmers](https://arxiv.org/abs/2102.11174) (Schlag et al., ICML 2021).
- **Weight-space learning:** [Equivariant Architectures for Learning in Deep Weight Spaces](https://arxiv.org/abs/2301.12780) (Navon et al., ICML 2023); [Permutation Equivariant Neural Functionals](https://arxiv.org/abs/2302.14040) (Zhou et al., NeurIPS 2023).
- **Algorithmic model editing:** [ROME](https://arxiv.org/abs/2202.05262) (Meng et al., NeurIPS 2022); [MEMIT](https://arxiv.org/abs/2210.07229) (Meng et al., ICLR 2023); [Editing Models with Task Arithmetic](https://arxiv.org/abs/2212.04089) (Ilharco et al., ICLR 2023); [Steering Language Models With Activation Engineering](https://arxiv.org/abs/2308.10248) (Turner et al., 2023).
- **Mechanistic interpretability:** [A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html) (Elhage et al., 2021).

---

## Summary Table

| Paper | arXiv | Op. | Domain | Code |
|---|---|---|---|---|
| Sparks of WSP (founding) | blog | R/W/E | RL, diffusion, LLMs | [logs](https://github.com/RikiyaT/lm_understand-logs) |
| Clinical Auditing | [2611.05341](https://arxiv.org/abs/2611.05341) | R/E | Clinical decision nets | [code](https://github.com/hnusrat1/weightspace-rt) |
| WeightLoop | [2611.07319](https://arxiv.org/abs/2611.07319) | E | Scientific predictors | [code](https://github.com/limengran98/WeightLoop) |
| Reasoning vs. Memorization | [2611.08070](https://arxiv.org/abs/2611.08070) | R | CNNs (critique) | [blog](https://sakibbai.com/posts/2026-11-05-llm-weight-space-programming/) |
| IWIBench | [2611.08647](https://arxiv.org/abs/2611.08647) | E | LLM editors → Gemma 3 4B | — |
| Exploring WSP | [2611.09382](https://arxiv.org/abs/2611.09382) | E | Qwen3.5 0.8B/9B | [code](https://github.com/WSP-Scope/WSP-Scope-Project) |
| Quantum VQC | [2611.11537](https://arxiv.org/abs/2611.11537) | W | Quantum circuits | [code](https://github.com/DebarshiKunduPSU/Quantum-Weight-Space-Programming) |
| Policies + Model Checking | [2611.11604](https://arxiv.org/abs/2611.11604) | W/E | Verified RL | [code](https://github.com/LAVA-LAB/COOL-MC/tree/wsp_verified) |
| Medical Imaging | [2611.12066](https://arxiv.org/abs/2611.12066) | W | CNNs, 4 modalities | [code](https://github.com/MaximilianLindholz/weight-space-programming-medical) |
| W-ISA | [2611.13232](https://arxiv.org/abs/2611.13232) | E | LLM runtime | — |
| EEG/ECG | [2611.13758](https://arxiv.org/abs/2611.13758) | W/E | Biosignals | [site](https://daravaram.github.io/BioWSP) |
| Interpretable WSP (iWSP) | [2611.18114](https://arxiv.org/abs/2611.18114) | W | Transformers, brain encoding | [code](https://github.com/csinva/weight-space-programming-autoresearch) |
| WeightBench | [2611.18553](https://arxiv.org/abs/2611.18553) | R/W/E | 2K–7B nets | [code](https://github.com/Aayush-Marasini/WeightBench) |
| Materials Science | [2611.22013](https://arxiv.org/abs/2611.22013) | W | Property predictors | [code](https://github.com/sheikhahnaf/weightspace-programming-for-material-science) |
| No-Transformer | [2611.22055](https://arxiv.org/abs/2611.22055) | W | LLM-designed arch. | [code](https://github.com/effl-lab/Weight-Space-Programming) |
| VLM Repair | [2611.23615](https://arxiv.org/abs/2611.23615) | R/E | VLMs (critique) | — |
| Ethical Priorities | [2611.24330](https://arxiv.org/abs/2611.24330) | E | Text readers | [code](https://github.com/kaiji123/wsp-safety) |
| WeightCode | [2611.25476](https://arxiv.org/abs/2611.25476) | E/W | Seq2seq, ViT, ImageNet | [code](https://github.com/Gen-Verse/WeightCode) |
| Image-Restoration (conjecture) | [2611.04268](https://arxiv.org/abs/2611.04268) | E | Diffusion restoration | — |
| FedReason | [2611.08383](https://arxiv.org/abs/2611.08383) | R/W | Federated learning | — |
| Two-Player Games Ladder | [2611.09271](https://arxiv.org/abs/2611.09271) | W | Games | — |
| Physics2Weight | [2611.12954](https://arxiv.org/abs/2611.12954) | W/E | PINNs | — |
| NCP | [2611.13236](https://arxiv.org/abs/2611.13236) | E | LLM control plane | — |
| Compiling Rules (Unseen Games) | [2611.16981](https://arxiv.org/abs/2611.16981) | R/W | Game agents | — |
| Backdoors (security) | [2611.17395](https://arxiv.org/abs/2611.17395) | E | MLP/ResNet/Qwen | — |
| Zero-Shot Tabular | [2611.19292](https://arxiv.org/abs/2611.19292) | W | Structured datasets | — |
| Python Use (comp-bio) | [2611.20566](https://arxiv.org/abs/2611.20566) | E | Qwen3.5-0.8B | — |
| Same Fix (Claude repl.) | [2611.20953](https://arxiv.org/abs/2611.20953) | R/W/E | Atari, Go, Qwen | — |
| Turing Replication | [2611.21449](https://arxiv.org/abs/2611.21449) | R/W | Breakout, games | — |
| Tractor (WSE) | [2611.21958](https://arxiv.org/abs/2611.21958) | W/E | Steering controller | — |
| Diffusion Editing | [2611.22228](https://arxiv.org/abs/2611.22228) | E | Stable Diffusion 1.4 | — |
| ICL Task Vectors | [2611.26841](https://arxiv.org/abs/2611.26841) | E | LLMs | — |
| Particle Physics | [2611.27079](https://arxiv.org/abs/2611.27079) | R/E | Jet foundation model | — |
| Spatial vs LoRA | [2611.27089](https://arxiv.org/abs/2611.27089) | E | Qwen3.5-0.8B | — |
| TrojanMaxxing (security) | [2611.27425](https://arxiv.org/abs/2611.27425) | E | VLMs | — |
| Self-WSP | [2611.28833](https://arxiv.org/abs/2611.28833) | E | Qwen3.5-0.8B | — |
| PAWP-TTS | [2611.29455](https://arxiv.org/abs/2611.29455) | E | Bilingual TTS | [code](https://github.com/Firojpaudel/PAWP_TTS) |
| IR-ODWSP | [2611.29882](https://arxiv.org/abs/2611.29882) | E | Object detectors | [code](https://github.com/WongKinYiu/ODWSP) |
| TowerBridge | [2611.31233](https://arxiv.org/abs/2611.31233) | E | CLIP retrieval | — |
| Robot Foundation Repair | [2611.31715](https://arxiv.org/abs/2611.31715) | E | Pi0.5 VLA | — |
| Game-Theoretic Policies | [2611.31979](https://arxiv.org/abs/2611.31979) | R/W/E | Repeated-game policies | — |
| Quantized Repair (4-bit PTQ) | [2611.33031](https://arxiv.org/abs/2611.33031) | E | CIFAR-10 CNN | [code](https://github.com/urbste/weight-space-programming-ptq) |
| FWSP (forward-only) | [2611.34612](https://arxiv.org/abs/2611.34612) | W/E | 35 models, 7 modalities | — |
| OpenWSP | [2611.36676](https://arxiv.org/abs/2611.36676) | R/E | Open LMs 360M–1.7B | — |
| WEBench | [2611.37841](https://arxiv.org/abs/2611.37841) | R/W/E | 210 tasks, 56 families | — |
| Beyond-Reach (audit) | [2611.38097](https://arxiv.org/abs/2611.38097) | E | Qwen3.5-0.8B | — |
| Edits Without Abilities | [2611.39858](https://arxiv.org/abs/2611.39858) | E | Small VLM | — |
| CoreWSP | [2612.01168](https://arxiv.org/abs/2612.01168) | W | Tabular (TabArena) | — |
| Bio Foundation (C2S) | [2612.02470](https://arxiv.org/abs/2612.02470) | W/E | Genomics | — |
| Bench-DoReMi | [2612.04093](https://arxiv.org/abs/2612.04093) | E | Domain classifiers (image, text, tabular) | [code](https://github.com/HeartyHaven/Bench-DoReMi) |
| Extinguishing (audit) | [2612.07194](https://arxiv.org/abs/2612.07194) | R/E | Pong, ResNet-18 | — |
| Chest X-ray | [2612.08165](https://arxiv.org/abs/2612.08165) | W | Medical imaging | — |
| BioWSP | [2612.10537](https://arxiv.org/abs/2612.10537) | W | 74 biomedical tasks | — |
| Diagnosis to Repair | [2612.14947](https://arxiv.org/abs/2612.14947) | R/E | MNIST / Fashion-MNIST | — |

<sub>Op. = dominant operation: R = read/audit, W = write from scratch, E = edit/repair. First block is the v1 corpus (by arXiv ID); the second block collects the December 2026 additions. Grey-literature reports (Türkoğlu survey, Hardani/Mythos, THOX, Hosseini) appear in the sections above, not in this arXiv table. Last updated 14 Dec 2026.</sub>

## Open Research Challenges

Important research directions in Weight-Space Programming include:

- **Scalability:** Extending weight-space programming to larger neural networks and foundation models.
- **Reliability:** Evaluating whether weight modifications are reproducible and semantically meaningful.
- **Compositionality:** Combining independently developed weight programs.
- **Interpretability:** Understanding how LLMs reason about neural network parameters.
- **Verification and Safety:** Ensuring weight modifications preserve required model properties.
- **Benchmarking:** Developing standardized evaluations for reading, writing, and editing weights.
- **Applications:** Exploring WSP in robotics, scientific machine learning, vision-language models, and autonomous systems.

Contributions investigating these challenges are welcome.


## Contributing
Pull requests are welcome. To add an entry, include:
1. a link to the paper, post, or repository;
2. a one-line description of what the LLM reads, writes, or edits, and the headline result as the authors state it;
3. code or project links where available.

An entry fits this list if a **general-purpose LLM** decides what to change in a network's weights. Work where a *trained* weight generator or a fixed algorithm does that belongs under [Background](#background-related-lines-of-work).
