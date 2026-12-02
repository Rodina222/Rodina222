# Hi there, I'm Rodina Mohamed 👋

###  AI/ML Engineer | Cloud & MLOps | Backend Engineer (Go)

I am a software engineer who builds backend systems in **Go** and intelligent systems with **Machine Learning and Generative AI**. I have contributed to open-source **Infrastructure as Code** in Go (Pulumi ThreeFold provider), built Go services and CLI tools, and shipped containerized applications with **Docker**, **CI/CD**, **Terraform**, and **AWS**. On the AI side, I fine-tune and deploy **Large Language Models** and build computer vision and reinforcement learning systems. With a foundation in **Communications & Information Engineering** (Zewail University) and an **MSc in AI and Data Science** (Queen's University), I combine solid software engineering with modern AI to solve real-world problems.

---

## 💻 Go & Backend Projects

### [Pulumi ThreeFold Provider](https://github.com/Rodina222/pulumi-threefold)

`Go` `Pulumi` `Infrastructure as Code` `CI/CD` `Docker`

Open-source contribution to the `grid_pulumi` provider for the ThreeFold Grid, built during my internship at Codescalers. Implemented core infrastructure-as-code resources in Go for the Pulumi registry, with **5 merged pull requests (28 commits)** covering the initial repository structure and CI/CD workflows, network resource CRUD operations, deployment resource implementation, and an FQDN gateway resource. Together these enable declarative provisioning of VMs, networks, and gateways on the ThreeFold decentralized grid.

---

### [Full-Stack Todo App](https://github.com/Rodina222/Todo-App)

`Go` `Vue.js` `Swagger` `Cypress`

Full-stack task management application with a **Go backend** and a Vue.js frontend. Includes API documentation with **Swagger** and automated end-to-end testing with **Cypress**.

---

### [Env-Server](https://github.com/Rodina222/Env-Server)

`Go` `Backend`

Secure backend service for managing environment-specific configurations across distributed systems.

---

### [GoMake](https://github.com/Rodina222/Go-make) • [INI Parser](https://github.com/Rodina222/INI-parser)

`Go` `CLI`

Reusable Go tools for automation and configuration management: **GoMake** runs commands from makefiles efficiently, and **INI Parser** is a Go package for reading and managing INI configuration files.

---

## 🚀 Featured AI Projects
### [CDSS Intake](https://github.com/Rodina222/cdss-intake)

`Generative AI` `LLMs` `Speech-to-Text` `faster-whisper` `Streamlit` `Ollama` `Python`

A doctor-in-the-loop orthopedic pre-consultation dashboard that turns role-played intake recordings or transcripts (Egyptian Arabic and English) into structured case data, evidence-linked answers, and reviewable reports. Audio is transcribed locally with **faster-whisper**, answers are extracted with a configurable LLM backend (**Ollama** or OpenCode), and every filled value must be supported by transcript evidence. A Streamlit dashboard covers doctor review, editing, and audit history, and an evaluation pipeline scores extraction against hand-written answer keys (precision, recall, F1, red-flag recall) and transcription quality (WER and CER). It is a decision-support prototype, not a diagnostic system.

---

### [AI-Powered Fleet Dispatch System](https://github.com/Rodina222/elite-fleet-ai-dispatcher)

`Generative AI` `Qwen2.5` `LoRA` `PEFT` `Hugging Face` `LangSmith` `Weights & Biases`

Fine-tuned **Qwen2.5-7B-Instruct** for constraint-aware fleet dispatch, achieving **81% vehicle selection accuracy**, **100% safety compliance**, and a **0.953 BERTScore F1** while generating explainable reasoning for every recommendation.

**Team Project** — My contribution focused on model development, instruction format design, fine-tuning, evaluation, experiment tracking, and deployment on Hugging Face Spaces.

---

### [Ubuntu Assistant](https://github.com/Rodina222/ubuntu-llm-assistant)

`Llama 3.2` `QLoRA` `AWS` `Terraform` `Apache Spark` `EMR` `Ollama` `Open WebUI`

Developed an end-to-end cloud-native conversational assistant for Ubuntu technical support featuring distributed preprocessing on Amazon EMR, QLoRA fine-tuning, Terraform-managed infrastructure, AWS deployment, and publication of the fine-tuned GGUF model on Hugging Face.

**Team Project** — My contribution focused on model fine-tuning, training, evaluation, publishing the GGUF model on Hugging Face, and deployment on Hugging Face.

---

### [IMDN-lite: Efficient Image Super-Resolution](https://github.com/Rodina222/imdn-lite)

`Computer Vision` `PyTorch` `CNN`

Developed and evaluated a lightweight adaptation of the Information Multi-Distillation Network (IMDN) for CPU-only image super-resolution, reducing the original model to **97K parameters** while maintaining competitive reconstruction quality.

**Team Project** — Contributed to model development and evaluation, focusing on lightweight CNN architecture design and optimizing the model for CPU-based inference.

---

### [Bipedal Walker Reinforcement Learning](https://github.com/Rodina222/Bipedal-Walker-Reinforcement-Learning)

`Reinforcement Learning` `PyTorch` `Stable-Baselines3`

Implemented and compared multiple reinforcement learning algorithms, including **PPO, SAC, A2C, and TD3**, on the BipedalWalker environment, analyzing convergence speed, sample efficiency, and policy performance.

**Team Project** — Contributed to implementing and evaluating the reinforcement learning algorithms, comparing training behavior and assessing the resulting policies across different approaches.

---

## 🧠 Machine Learning & Data Science

### [Neural Network from Scratch](https://github.com/Rodina222/Neural_Network_Mnist)

`Deep Learning` `NumPy`

Implemented a convolutional neural network from scratch without high-level deep learning frameworks, achieving **90% accuracy** on the MNIST dataset while demonstrating a deep understanding of backpropagation and optimization.

---

### [COVID-19 Impact Analytics](https://github.com/Rodina222/Analysis-of-U.S.-COVID-19-Data-Impact)

`Data Science` `Regression` `Statistical Analysis`

Performed predictive analytics and statistical modeling on large-scale COVID-19 datasets to identify demographic trends and forecast future outcomes.

---

### [Portugal Bank Marketing Analysis](https://github.com/Rodina222/Portugal-Bank-Marketing-Campaigns-Analysis)

`Machine Learning` `Tableau`

Developed predictive models and interactive dashboards to analyze customer responses to direct marketing campaigns.

---

### [Reinforcement Learning Navigation](https://github.com/Rodina222/Zewail-city-navigation-AI-program)

`Q-Learning`

Designed an intelligent navigation system using Q-Learning combined with classical search algorithms for optimal route planning.

---

## 📡 Communications & Security Engineering

### [Reliable UDP Protocol](https://github.com/Rodina222/Reliable-UDP-Protocol-Networks)

`Python` `Networking`

Implemented reliable transport over UDP using Go-Back-N and congestion control mechanisms.

---

### [Open-PGP Implementation](https://github.com/Rodina222/Open-PGP_CFB-mode---Cryptography)

`Cryptography`

Implemented the OpenPGP protocol using Cipher Feedback (CFB) mode for secure communication.

---

## 🛠️ Technical Skills

- **Programming Languages:** Go (Golang), Python, SQL, JavaScript, TypeScript, C, C++.
- **Backend & APIs:** Go, REST APIs, Swagger, Flask, FastAPI, Cypress (end-to-end testing), Vue.js, PostgreSQL, Microsoft SQL Server.
- **Cloud & DevOps:** Docker, CI/CD, Git, Linux, Terraform, Pulumi, AWS (EC2, EMR, S3).
- **Generative AI & LLMs:** Hugging Face Transformers, LoRA, QLoRA, PEFT, TRL, Unsloth, Ollama, LangSmith, Weights & Biases, Gradio.
- **Machine Learning & AI:** PyTorch, TensorFlow, Keras, Scikit-learn, Pandas, NumPy, Reinforcement Learning, Computer Vision, Transfer Learning, Data Augmentation.
- **Analytics & Visualization:** Tableau, Matplotlib, Seaborn, Statistical Inference, Predictive Modeling.
- **Communications Engineering:** Digital Signal Processing (DSP), Wireless Communications, Network Protocols, Information Theory, MATLAB.

---

## 🏆 Highlights

- **AI & Data Science Intern** at **Abou Ghaly Motors**, where I contributed to demand forecasting pipelines for a 400+ vehicle fleet (feature engineering on 1M+ trips across 78 operational zones) and to spare-parts demand forecasting using time-series models and backtesting.
- **R&D Machine Learning Engineer** at **EFIKA**, developing AI solutions for the renewable energy sector.
- Published fine-tuned Large Language Models on Hugging Face.
- **Software Engineer Intern** at **Codescalers Egypt**, where I contributed to open-source Infrastructure as Code (Pulumi ThreeFold Provider), developed backend services in Go, built frontend components with Vue.js, implemented automated end-to-end testing using Cypress, delivered internal technical seminars on Go concurrency and gRPC, and deployed containerized applications using Docker and ThreeFold Grid.



## 📫 Connect with Me

- **LinkedIn:** https://www.linkedin.com/in/rodina-mohamed-kamal/
- **Hugging Face:** https://huggingface.co/Rodina222

I'm always interested in collaborating on projects involving **Go and backend engineering, Infrastructure as Code, Generative AI, Machine Learning, and MLOps**.
