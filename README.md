<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Shravan Chandrachud — AI & Machine Learning Engineer" src="./assets/hero-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://shravan-chandrachud.netlify.app"><img src="https://img.shields.io/badge/Portfolio-0284C7?style=for-the-badge&logo=netlify&logoColor=white" alt="Portfolio" /></a>&nbsp;
  <a href="https://www.linkedin.com/in/shravan-chandrachud-308912244/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xOSAzYTIgMiAwIDAgMSAyIDJ2MTRhMiAyIDAgMCAxLTIgMkg1YTIgMiAwIDAgMS0yLTJWNWEyIDIgMCAwIDEgMi0yaDE0bS0uNSAxNS41di01LjNhMy4yNiAzLjI2IDAgMCAwLTMuMjYtMy4yNmMtLjg1IDAtMS44NC41Mi0yLjI4IDEuM3YtMS4xMWgtMi43OXY4LjM3aDIuNzl2LTQuOTNjMC0uNzcuNjItMS40IDEuMzktMS40YTEuNCAxLjQgMCAwIDEgMS40IDEuNHY0LjkzaDIuNzVNNi44OCA4LjU2YTEuNjggMS42OCAwIDAgMCAxLjY4LTEuNjhjMC0uOTMtLjc1LTEuNjktMS42OC0xLjY5YTEuNjkgMS42OSAwIDAgMC0xLjY5IDEuNjljMCAuOTMuNzYgMS42OCAxLjY5IDEuNjhtMS4zOSA5Ljk0di04LjM3SDUuNXY4LjM3aDIuNzd6Ii8%2BPC9zdmc%2B" alt="LinkedIn" /></a>&nbsp;
  <a href="https://leetcode.com/u/GogetaSSB/"><img src="https://img.shields.io/badge/LeetCode-1E293B?style=for-the-badge&logo=leetcode&logoColor=FACC15" alt="LeetCode (GogetaSSB)" /></a>&nbsp;
  <a href="mailto:shravanchandrachud0110@gmail.com"><img src="https://img.shields.io/badge/Email-0F1C34?style=for-the-badge&logo=gmail&logoColor=38BDF8" alt="Email" /></a>
</p>

<p align="center">
  <img src="./assets/divider-ki.svg" width="100%" alt="" />
</p>

## About Me

- **Ex-AI R&D Engineer Co-op @ Nokia (Sunnyvale, CA)** — Built a no-code AI workflow orchestration platform used by **1,000+ engineers across 10+ teams**, connected AI nodes to Nokia's in-house **Qwen3.8-27B** + lightweight decision LLM (cutting LLM spend by **24%**), and built an internal hybrid **RAG** read API (**BM25** code + **HNSW** doc search).
- **M.S. in Computer Science @ Northeastern University** _(GPA: 3.92 / 4.0)_ — Specializing in **Computer Vision, Deep Learning, and Generative & Agentic AI**.
- **Focus Areas:** Vision & Multimodal Pipelines (`OpenCLIP`, `PyTorch`, `OpenCV`, `MediaPipe`), Deep Learning (`Transformers`, `Reinforcement Learning`), and Agentic & RAG Systems (`LangGraph`, `LangChain`, `Ollama`).

<p align="center">
  <img src="./assets/divider-ki.svg" width="100%" alt="" />
</p>

## Work Experience

| Role                                      | Organization                    | Timeline            | Highlights                                                                                                                                                                                                                                                                                                                                    |
| :---------------------------------------- | :------------------------------ | :------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AI R&D Engineer Co-op**                 | **Nokia** · Sunnyvale, CA       | Sep 2026 – Dec 2026 | Built no-code AI workflow platform (**1,000+ engineers** across 10+ teams, saving **3 hrs/wk/team**, **~25%** faster dev workflows); connected AI nodes to in-house **Qwen3.8-27B** & decision LLM (**17%** calls off paid APIs, **-24%** LLM spend); built **AWS ELB** endpoint exposing internal hybrid **RAG** read API (**BM25 + HNSW**). |
| **Software Development Engineer Intern**  | **MortgageKart Limited** · Pune | Apr 2025 – Aug 2025 | Automated AIP/DIP mortgage workflows via intent-based question mapping (**20 hrs/wk** saved); built custom Python + RobotFramework lender automation accelerating portal submissions by **40%** across **50+ applications**.                                                                                                                  |
| **Full Stack Developer Intern**           | **Stralto Global** · Pune       | Jun 2024 – Jul 2024 | Architected a scalable RESTful backend from scratch supporting **1,000+ concurrent users**; built a centralized admin portal managing **10,000+ blog and media assets** (**-35%** content management time); wrote unit tests achieving **80% code coverage** and **-40%** post-deployment bugs.                                               |
| **Database Design and Management Intern** | **MeshBA Solutions LLP** · Pune | Feb 2024 – Mar 2024 | Boosted query performance by **27%** via master/transaction decoupling; applied 3NF normalization (**-28%** redundancy), optimized **20+ SQL queries**, and added system logging tables for **100% auditability**.                                                                                                                            |

<p align="center">
  <img src="./assets/divider-ki.svg" width="100%" alt="" />
</p>

## Featured Projects

| Project                                                                                                        | Engineering Impact & Architecture                                                                                                                                                                                                                                                                                                                                                                                      | Core Stack                                      |
| :------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------- |
| **[Food Macro Estimator from Cooking Videos](https://github.com/ShravanChandrachud/Food-Cal-Estimation)**      | Trained a PyTorch MLP (`768→256→20`, sigmoid, BCE, Adam) on frozen **OpenCLIP ViT-L/14** embeddings across 20 ingredient classes (`11,885 / 2,541 / 2,564` split) with per-class thresholds achieving **99.2% macro F1 / 99.6% micro F1**. Extracts cooking video keyframes, fuzzy-matches USDA nutrition data, and generates structured JSON dietary summaries via a local **Qwen** LLM at **5s** end-to-end latency. | `Python` `PyTorch` `OpenCLIP` `Ollama` `OpenCV` |
| **[VulnLens — Automated CI Security Pipeline](https://github.com/Sampai28/VulnLens)**                          | Event-driven CI security pipeline spanning **6 AWS services** (`S3`, `Lambda`, `ECS Fargate`, `DynamoDB`, `SQS`, `Secrets Manager`) via Terraform & GitHub Actions. Containerized SAST scanner on ECS Fargate detects 11 vulnerability types; downstream analytics Lambda groups findings with pure-Python **DBSCAN**, scores `0–100` with CWE/MITRE tags & trend deltas, and blocks HIGH-severity PRs via GitHub API. | `Python` `Node.js` `AWS` `Terraform` `Docker`   |
| **[Agentic Blog Writing Assistant](https://github.com/ShravanChandrachud/Blog-Writing-Agent)**                 | Stateful multi-node **LangGraph / LangChain** agent that autonomously plans, researches across **10+ live web sources** via Tavily Search API, and drafts long-form technical articles in **under 2 minutes**.                                                                                                                                                                                                         | `Python` `LangGraph` `LangChain` `Streamlit`    |
| **ZenKraft — Real-Time AI Pose-Feedback Engine**                                                               | Led a 4-person team building a 3-tier React/Node app backed by a Python AI microservice (`10+` REST endpoints). Real-time **MediaPipe + OpenCV** posture classifier runs at **60 FPS** on a laptop camera with **97% aggregate accuracy** across 28 athlete poses, paired with a recommendation algorithm mapping intake metrics to 37 yoga poses.                                                                     | `Python` `OpenCV` `MediaPipe` `Flask` `ReactJS` |
| **[English-to-Italian Transformer (From Scratch)](https://github.com/ShravanChandrachud/Transformer-Scratch)** | Implemented the full _"Attention Is All You Need"_ Seq2Seq Transformer in PyTorch with custom Multi-Head Attention, Positional Encodings, Encoder-Decoder blocks, fault-tolerant checkpointing, and TensorBoard cross-attention analysis.                                                                                                                                                                              | `Python` `PyTorch` `TensorBoard`                |
| **[Autonomous Snake Agent (Deep Q-Learning)](https://github.com/ShravanChandrachud/Reinforcement-Learning)**   | Self-learning PyTorch DQN agent navigating an 11-dimensional state space using epsilon-greedy exploration, Bellman Q-value updates, and an experience replay buffer to stabilize training.                                                                                                                                                                                                                             | `Python` `PyTorch` `NumPy`                      |
| **Predictive Banking Churn Neural Network**                                                                    | Keras deep learning classifier forecasting 6-month customer churn with **91% precision**, outperforming logistic regression by **15%**, backed by custom preprocessing and feature engineering.                                                                                                                                                                                                                        | `Python` `Keras` `TensorFlow` `pandas`          |

<p align="center">
  <img src="./assets/divider-ki.svg" width="100%" alt="" />
</p>

## Technical Skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv,cpp,java,cs,docker,postgres,mongodb,react,nodejs,git" alt="Core Technical Skills" />
</p>

- **Machine Learning / AI:** PyTorch, Scikit-learn, TensorFlow, Keras, TensorBoard, OpenCLIP, OpenCV, Ollama, LangChain, LangGraph, pandas, Matplotlib, Seaborn, Jupyter Notebook
- **Languages:** Python, C++, Java, JavaScript, C#
- **Cloud / MLOps:** Docker, GitHub Actions, Terraform, CloudFormation, AWS Lambda, S3, EC2, ECS Fargate, SQS, Secrets Manager, IAM, VPC, ELB, CloudWatch, Amazon QuickSight
- **Databases:** PostgreSQL, MySQL, MongoDB, DynamoDB, ChromaDB
- **Full Stack Development:** HTML, CSS, ReactJS, NodeJS, ExpressJS, Three.js, Flask, Streamlit
- **Other Tools & Frameworks:** Git, JIRA, Robot Framework, MySQL Workbench, PgAdmin4, JDBC, Claude Code, Cursor, n8n, Inngest

<p align="center">
  <img src="./assets/divider-ki.svg" width="100%" alt="" />
</p>

## Education

| Institution                                        | Degree                                          | Period              | GPA            |
| :------------------------------------------------- | :---------------------------------------------- | :------------------ | :------------- |
| **Northeastern University** · Boston, MA           | Master of Science in Computer Science           | Sep 2025 – Present  | **3.92 / 4.0** |
| **Savitribai Phule Pune University** · Pune, India | Bachelor of Engineering in Computer Engineering | Dec 2021 – May 2025 | **8.26 / 10**  |

> **Relevant Coursework:** Machine Learning Ops · Foundations of GenAI · Machine Learning · Foundations of AI · Deep Learning · Natural Language Processing · Foundations of Cloud Computing · Algorithms · Program Design Paradigms · Database Management Systems

<p align="center">
  <img src="./assets/divider-ki.svg" width="100%" alt="" />
</p>
