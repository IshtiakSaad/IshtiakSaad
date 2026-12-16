<h1 align="center">Ishtiak Mahmud Saad</h1>

<p align="center">
  <b>Research Engineer · AI Researcher × Software Engineer</b><br>
  Agent Systems • LLMs, VLMs & Evaluation • Trustworthy AI • Human–AI Interaction
</p>

<p align="center">
  <a href="https://scholar.google.com/citations?user=zwC4aawAAAAJ&hl=en"><img alt="Google Scholar" src="https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white" /></a>
  <a href="https://www.imsaad.xyz"><img alt="Website" src="https://img.shields.io/badge/Website-1e3a5f?style=flat-square&logo=googlechrome&logoColor=white" /></a>
  <a href="https://linkedin.com/in/ishtiaksaad"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:ishtiak.m.saad@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" /></a>
</p>

## About

I'm a research engineer: I do AI research, and I build the systems it runs on. I'm a Research Assistant at ELITE Research Lab under [Kishor Morol](https://github.com/kishormorol), a Research Intern at the Computational Intelligence and Operations Laboratory (CIOL) under [Azmine Toushik Wasi](https://scholar.google.com/citations?user=X3gRvogAAAAJ&hl=en), a Research Associate at [NEDAAS Lab](https://www.nedaas.org/) (Neural Engineering, Data Analytics & Applied Science), and co-founder and research lead of AIR Lab with [Mominul Islam](https://scholar.google.com/citations?hl=en&user=KNNbmSoAAAAJ). Across ELITE and AIR, I mentor eight students. I start an M.S. in Computer Science at BRAC University in January 2027. I work on AI systems you can trust, and on finding out when you can't:

* **Agent systems:** uncertainty and failure in LLM multi-agent systems, whether failure attributions survive a real intervention, and how agents get steered without being told to.
* **LLMs, VLMs & evaluation:** efficient long-video understanding, retrieval without an LLM in the loop, and benchmarks whose rankings hinge on a variable nobody reported.
* **Trustworthy AI & human–AI interaction:** whether a manipulated agent passes the manipulation on to the person it advises.

My work has appeared at ICLR and NeurIPS, plus a NeurIPS workshop. Seven more manuscripts are headed to CHI, ICML, *Mathematical Programming* and PNAS.
Before research took over, I was a Software Engineer II at Inovetix, shipping backend and payments infrastructure where a retried request can't charge anyone twice. That's where the paranoia comes from.

## Publications

- **FULCRUM: Option-Contrastive Frame Selection for Long-Video Understanding**<br>
  *ICLR 2027* · first author · [OpenReview](https://openreview.net/forum?id=gSPRBHuGCc)
- **SEISMOS: A Statistical Signal Detection Framework for Semantic Chunking**<br>
  *NeurIPS 2026, Main Track* · first author · [OpenReview](https://openreview.net/forum?id=MiRf0wVbnB)
- **Architecture-Induced Rank Reversal in Out-of-Distribution Detection**<br>
  *NeurIPS 2026 Workshop* · co-author · [OpenReview](https://openreview.net/forum?id=FPywdDJNDu)

## Research Experience

- **ELITE Research Lab** — Research Assistant (2026–Present)
- **AIR Lab** — Co-founder & Research Lead (2026–Present)
- **Computational Intelligence and Operations Laboratory (CIOL)** — Research Intern (2026–Present)
- **NEDAAS Lab** — Research Associate (2026–Present)
- **Bangladesh Computational Social Science Lab (2023–Present)** — Research Collaborator with Dr. Nur Ahmed (2024–2026)

## SWE Experience

- **Inovetix** — Software Engineer II (June 2026 – October 2026)
- **ByteForge Labs** — Full-Stack Software Engineer (2025–26)
- **AutomateX** — Data Engineer (2024–25)

## Currently working on

**Agent systems**
- Where uncertainty lives in LLM multi-agent systems, and whether it causes the ways they fail
- Whether blaming a single memory step for an agent's failure holds up when you actually fix that step and re-run
- Security of AI agents: how they can be steered without explicit instructions

**LLMs, VLMs & evaluation**
- Which few frames a video-language model should see when it can only afford eight
- Quantized vision–language models that know when to abstain on edge hardware
- Benchmark results that flip when a hidden variable, such as backbone architecture, changes

**Human–AI interaction & trustworthy AI**
- Whether manipulated AI agents pass that manipulation on to the people they advise, in a 150-participant study

**Beyond ML**
- The exact worst case of gradient descent with Armijo backtracking, as a maximum of convex semidefinite programs
- Adaptive variational quantum algorithms that decide when a measurement is worth paying for
- Superstar effects: did one world chess title change how many Indian players reach the elite?

## Technical Skills

* **Languages:** Python, TypeScript, JavaScript, SQL, C, C++, R
* **ML & Research Tools:** PyTorch, TensorFlow, Hugging Face Transformers, scikit-learn, NumPy, SciPy, Pandas, Matplotlib, FAISS, sentence-embedding models, CLIP/SigLIP encoders, video-LLMs (Qwen2.5-VL, LLaVA-Video), LMMs-Eval, τ²-bench, CVXPY, LaTeX
* **Machine Learning:** Deep Learning, NLP, Computer Vision, LLM Agents and Multi-Agent Systems, Uncertainty Quantification, Conformal Prediction, Information Retrieval and RAG, Long-Video VLMs, Training-Free Inference Methods, OOD Detection, Agent Security, Quantized Inference on Constrained GPUs
* **Evaluation & Experiment Design:** Benchmark Design and Validity, Pre-Registered Hypotheses, Compute-Matched Baselines, Confound Controls, LLM-as-Judge Evaluation, Human-Subjects Study Design, Systematic Literature Reviews
* **Math, Optimization & Causal Inference:** Convex and Submodular Optimization, Semidefinite Programming, Performance Estimation for First-Order Methods, Statistical Signal Detection, Difference-in-Differences, Event Studies, Instrumental Variables, Panel Data
* **Backend & Systems:** Node.js, NestJS, Express, FastAPI, PostgreSQL, MongoDB, Redis, Prisma, BullMQ, Event-Driven Architecture, Idempotent Payment Flows, MCP Servers, React, Next.js
* **Infra & DevOps:** AWS (CDK, ECS Fargate, Aurora), Docker, Kubernetes, Helm, Terraform, Ansible, GitHub Actions, Jenkins, ArgoCD, Prometheus, Grafana, Linux
* **Data Engineering:** ETL, Web Scraping, PDF Parsing, Entity Resolution, Geocoding, Multi-Million-Row Panel Construction
* **Others:** Git, GitHub, Jira, Kaggle, Colab, Multi-GPU Batch Inference, Claude Code, Cursor, Parallel Coding-Agent Orchestration

## How I build

Traffic spikes. Data goes inconsistent. Clients misuse APIs. Deployments fail. GPUs run out of memory at 3 a.m. Someone inherits the consequences. I'd rather it not be me.

- A crashed run resumes. It does not restart.
- A result isn't real until I've tried to break it, and failed.
- Baselines get rerun under the same protocol. Numbers copied from papers are a rumor.
- If it doesn't hold six months later, it was a demo.

---

<p align="center"><i>Open to research engineering roles, research internships, and PhD positions · Dhaka</i></p>
