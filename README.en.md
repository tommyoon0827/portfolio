# Kim Yoonji — Portfolio

[한국어](README.md) | English

I'm aiming to become an AI engineer.
**After seeing models that scored well in training behave very differently in front of live cameras more than once, I now revisit the data and the evaluation before changing the model.**

I've built the whole path and put it into production: training and evaluating models, the data pipelines they depend on, and the UI and servers that present their results.
At university, I built a pediatric pre-visit questionnaire agent and a RAG-based parenting advice chatbot with LangChain and GPT-4o-mini.
As an intern, I rebuilt the UI and server of a CCTV monitoring system, and built the vision models running on it along with a platform for collecting their training data.
I use Python for models and data, and TypeScript and Go for services.
I actively propose design ideas and use AI coding tools for implementation.

**Education** Hallym University, School of Data Science — Data Tech major, Big Data double major · Expected graduation Feb 2027 · [Blog](https://velog.io/@rosyoon/posts)

Company projects are presented through screenshots and results instead of code.

## Experience

**Secure Systems (시큐어시스템즈)** · AI Vision Engineer Intern · Jul 2026 – present
- Deployed walking/standing classification, object detection, and VLM re-verification to a live CCTV monitoring system
- Built an evaluation harness and a training data pipeline; rewrote the monitoring system's UI and server

**DASH Lab** · Undergraduate Researcher (AI Agent Developer) · Oct 2025 – Mar 2026
- Led development of the pediatric pre-visit agent; built an ER triage and hospital recommendation prototype on my own

**APC Lab** · Undergraduate Researcher (Deep Learning Researcher) · Mar – Aug 2025
- Researched cheminformatics-based deep learning models; developed an LLM chatbot

Other: TA for "Statistics in Everyday Life" (Mar–Dec 2025) · Claion AI Developer Intern (Jan–Feb 2025) · ZIOVISION Data Labeling Intern (Jul 2024)

## Featured Projects

### [VLM Second-Stage Verification for CCTV Weapon Detection](vlm-weapon-verification/)
`Python` `Ollama` `Gemma 4 31B` `YOLO` · Aug 2026 · Intern  
Re-checked weapon alarms with an in-house VLM. It filtered out all 218 false alarms, but instead of trusting that result, I checked further and found it also missed every real knife (0/5). I traced the cause to the snapshot-saving step and recovered the knife frames from the original recordings (6/6). Currently run manually (as of Nov 20, 2026).

### [CCTV Walking/Standing Classification](walk-stand-classification/)
`YOLO` `Python` · Jul 2026 · Intern  
Found that training and evaluation videos overlapped. Re-measured on live video, standing recall dropped from 96% to 31%. Replaced the dedicated model with a movement-based rule: 75.5% balanced accuracy (baseline 50%) with zero extra compute. Currently out of service.

### [Pediatric Pre-Visit AI Agent](pediatric-previsit-agent/)
`LangChain` `GPT-4o-mini` `ChromaDB` `Streamlit` · Oct–Nov 2025 · Undergraduate Researcher  
Age-specific questionnaires, LLM guidance for each answer, summaries for medical staff, and RAG-based parenting advice. Evaluated the LLM guidance on 80 cases against hospital criteria. Seeing that each prompt revision only moved errors elsewhere, I concluded that multiple-choice items should be judged directly by hospital criteria (not yet applied in the app).

## Other Company Projects (Internship, 2026)

### [Training Data Collection Features](training-dataset-collection/)
`Nuxt 4` `TypeScript` `Prisma` `MariaDB` `ClamAV` · Aug–Sep 2026  
Added collection, automated scanning, review, and release to a model deployment platform. Raised the YARA rule detection rate from 0.2% to 93.9%.

### [CCTV Labeling Tool](cctv-labeling-tool/)
`Python` `Tkinter` `OpenCV` `YOLO12` · Jul–Aug 2026  
Automatic and manual labeling from video to YOLO datasets, with a review mode. Used to create 2,818 ground-truth boxes for walking/standing and a 380-frame evaluation set for flowerpot/bat.

### [CCTV Monitoring System Rewrite](cctv-control-system/)
`Vue 3` `TypeScript` `Go` `PostgreSQL` · Jul–Aug 2026  
Replacement for a legacy PHP monitoring system. 41 screens and 115 APIs, developed solo.

### [CCTV Flowerpot & Baseball Bat Detection](potbat-detection/)
`YOLO12n` `Python` · Jul 2026  
Lightweight two-class model, completed in one day. Reduced the bat miss rate from 44% to 14%.

## Other University Projects (2025)

### [Waste Classification & Recycling Guide App](waste-classification-app/)
`Python` `PyTorch` `ChromaDB` · Mar–Jul 2025  
Handled data on a three-person team. Built a 15-class dataset of about 14,600 images (re-labeled about 10,000 myself). Won a bronze prize at the Hallym University Capstone Design Competition, then extended the project into a recycling guidance chatbot that won an honorable mention at the Chuncheon City Generative AI Idea Competition.

## Skills

| Area | Skills | Used in |
|---|---|---|
| LLM | LangChain · OpenAI API (GPT-4o-mini) · RAG · ChromaDB · Prompt Engineering · Streamlit | Pediatric pre-visit agent, recycling guidance chatbot |
| ML · Vision | PyTorch · Ultralytics YOLO · EfficientNet · OpenCV · Ollama (VLM) | Walking/standing classification, flowerpot & bat detection, VLM second-stage verification |
| Language · Data | Python · R · Pydantic · Data pipelines · Quality review | Training data collection, labeling tool, 14,600-image dataset |
| Web · Backend | TypeScript · Vue 3 · Nuxt · Go · PostgreSQL · MariaDB · OpenSearch | Monitoring system rewrite, training data collection |

## Awards & Activities

- **Grand Prize** — Hallym University Field Training Semester Best Essay Contest (Oct 2026)
- **Excellence Award** — Liberal Arts Course Development Contest; designed a course on prompt engineering methodology (Nov 2025)
- **Honorable Mention** — Chuncheon City Generative AI Idea Competition (Jul 2025)
- **Bronze Prize** — Hallym University Capstone Design Competition (2025)
- **Solverton New York (Impact Track)** — Planned and presented in English "Global Campus AI", a RAG-based assistant for international students, based on on-site interviews in New York (Jan–Feb 2026)
- **Mentor, Academic Probation Mentoring** — One-on-one study strategy coaching for a student on academic probation, 8 meetings over the semester (Mar–Jun 2025)

Certifications: MOS PowerPoint 2016, MOS Access 2016
