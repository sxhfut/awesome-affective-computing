<div align="center">

# Awesome Affective Computing & Ubiquitous Psychological Computing

> A curated, community-driven list of resources for **affective computing**, **multimodal emotion recognition**, **affective NLP**, **psychological computing**, and **emotion-aware AI agents**.
> 情感计算 · 多模态情感识别 · 情感自然语言处理 · 普适心理计算 · 情绪智能体 — 精选资源清单

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last Update](https://img.shields.io/badge/updated-2026--12-brightgreen)](https://github.com/sxhfut/awesome-affective-computing)
[![Star History](https://img.shields.io/badge/star%20history-click-blue)](https://star-history.com/#sxhfut/awesome-affective-computing&Date)

<br>

**Why this list exists:** Most "affective computing" repos ship a single model. This list takes the wider lens of **Ubiquitous Psychological Computing (UPC)** — perceiving, modeling, and supporting human psychological states *in real-world, multi-modal, longitudinal* settings. It gathers the papers, datasets, tools, and agent frameworks that make that possible.

</div>

---

## 📑 Table of Contents

- [What is Affective Computing / UPC?](#what-is-affective-computing--upc)
- [📚 Foundational Theory](#-foundational-theory)
- [🧠 Multimodal Emotion Recognition & Distributional FER](#-multimodal-emotion-recognition--distributional-fer)
- [🧩 MLLMs, Reasoning Models & Affective Mind Simulation](#-mllms-reasoning-models--affective-mind-simulation)
- [💬 Affective NLP & Emotion-Aware Dialogue](#-affective-nlp--emotion-aware-dialogue)
- [🧬 Psychological Computing & Mental Health](#-psychological-computing--mental-health)
- [🤖 Emotion-Aware Agents & Memory](#-emotion-aware-agents--memory)
- [🌐 Social Simulation & Digital Twins](#-social-simulation--digital-twins)
- [🛠️ Tools & Libraries](#-tools--libraries)
- [📊 Datasets & Benchmarks](#-datasets--benchmarks)
- [🏛️ Labs & Groups](#-labs--groups)
- [🚀 Projects from MAC-Lab](#-projects-from-mac-lab)
- [📖 Surveys & Courses](#-surveys--courses)
- [Contributing](#contributing)
- [License](#license)

---

## What is Affective Computing / UPC?

**Affective computing** (Picard, 1997) builds systems that recognize, interpret, process, and simulate human emotion. **Ubiquitous Psychological Computing (UPC)** extends this to *unobtrusive, in-the-wild* perception — fusing face, voice, posture, gait, eye-tracking, and physiological signals to model psychological states over time, with explicit support boundaries and uncertainty.

Core building blocks:

| Block | Question it answers |
|---|---|
| **Perception** | What signal carries the affective state? (face, speech, text, physiology) |
| **Modeling** | How is the state represented? (circumplex, Plutchik, PAD, OCEAN) |
| **Memory** | What does the agent *remember* about a person's emotional trajectory? |
| **Inference** | What is the person *likely* feeling, given context + history? |
| **Support** | How should the system respond, within ethical bounds? |

---

## 📚 Foundational Theory

- **Russell, J. A. (1980).** *A circumplex model of affect.* Journal of Personality and Social Psychology. — The valence–arousal 2D space underpinning most modern emotion models.
- **Plutchik, R. (1980).** *A general psychoevolutionary theory of emotion.* — Eight basic emotions arranged in a wheel; basis for many categorical taxonomies.
- **Lazarus, R. S. (1991).** *Emotion and Adaptation.* — Cognitive appraisal theory (re-appraisal drives the *MindOS* emotion pipeline).
- **Mehrabian, A. (1996).** *Pleasure–Arousal–Dominance (PAD)* model of emotion. — Useful for agent personality & mood.
- **McCrae, R. R. & Costa, P. T. (1992).** *Big Five / OCEAN* personality traits. — Stable user profiling layer.
- **Picard, R. W. (1997).** *Affective Computing.* MIT Press. — The founding text of the field.

---

## 🧠 Multimodal Emotion Recognition & Distributional FER

- **Poria, S. et al. (2017).** *Context-Dependent Sentiment Analysis in User-Generated Videos.* — **CMU-MOSI** dataset & baseline.
- **Zadeh, A. et al. (2018).** *Multimodal Language Analysis in the Wild (CMU-MOSEI).* ACL.
- **Li, S., Deng, W. & Du, J. (2017/2019).** *Reliable Crowdsourcing and Deep Locality-Preserving Learning for Expression Recognition in the Wild* — **RAF-DB**, **RAF-ML** (multi-label compound/distributional FER), and **RAF-AU** benchmarks.
- **Barsoum, E. et al. (2016).** *Training Deep Networks for Facial Expression Recognition with Crowd-Sourced Label Distribution* (ICMI) — **FERPlus** 10-annotator vote distribution gold standard.
- **Kollias, D. et al.** *Aff-Wild / Aff-Wild2 / ABAW* series (FG, CVPR Workshops) — in-the-wild facial affect, valence/arousal, and action units.
- **Mollahosseini, A. et al. (2017).** *AffectNet* — large-scale facial expression + valence/arousal database.
- **Liu, H. et al. (2022).** *Make Acoustic and Visual Cues Matter: CH-SIMS v2.0 Dataset and AV-Mixup Consistent Module* (ICMI) — Chinese multimodal sentiment with independent unimodal labels.
- **Mai, S. et al. (2020).** *Analyzing the Affective Brain* — transformer-based multimodal fusion.
- **Liu, Z. et al. (2022).** *SSAM / target-aware attention* for multimodal emotion recognition.
- **Toisoul, A. et al. (2021).** *Estimation of continuous valence and arousal from faces.* Nature Machine Intelligence. — [`emonet`](https://github.com/sxhfut/emonet) (paper implementation).
- **Fairness & Ambiguity-Aware FER** — moving beyond hard one-hot classification toward label-distribution learning, annotator disagreement modeling (Dawid–Skene / rater-projection models), demographic bias auditing, and calibrated abstention under occlusion/conflict.

---

## 🧩 MLLMs, Reasoning Models & Affective Mind Simulation

- **Sabour, S. et al. (2024).** *EmoBench: Evaluating the Emotional Intelligence of Large Language Models* (ACL 2024) — emotional understanding and application benchmark for LLMs.
- **Chen, Z. et al. (2024).** *ToMBench: Benchmarking Theory of Mind in Large Language Models* (ACL 2024) — bilingual Theory-of-Mind evaluation across beliefs, desires, intentions, and emotions.
- **Xu, H. et al. (2024).** *OpenToM: A Comprehensive Benchmark for Evaluating Theory-of-Mind Reasoning Capabilities of Large Language Models* (ACL 2024) — narrative ToM with explicit character personas and physical/psychological states.
- **Lian, Z. et al. (2024/2025).** *MERBench / Emotion-LLaMA* — unified multimodal emotion recognition and reasoning with audiovisual LLMs.
- **Structured Affective Mind Simulation & Epistemic Boundaries** — emerging shift from flat chain-of-thought prompting toward explicit state registers (participant knowledge masks, surface-vs-inner affect, residual state updates, and anti-hallucination abstention on ambiguous multimodal cues).
- **Embodied Affective Interfaces & Edge Deployment** — real-time low-latency expression engines on microcontrollers (e.g., ESP32-S3) and local Apple Silicon / edge GPU model selection for privacy-preserving affective interaction.

---

## 💬 Affective NLP & Emotion-Aware Dialogue

- **EmotionX / DailyDialog** — emotion-labeled dialogue corpora.
- **GoEmotions** (Google, 2020) — 58k Reddit comments labeled with 27 emotion categories + neutral.
- **EmpatheticDialogues** (Rashkin et al., 2019) — empathetic response generation benchmark.
- **MELD** — multi-party emotion lines in dialogue (Friends sitcom).
- **Emotional Support Conversation (ESC)** (Liu et al., 2021) — supportive-dialogue framework.
- **Affective Memory Agents** — LLMs that tag and recall *how* a user felt, not just *what* happened (see [Emotion-Memory](#-projects-from-mac-lab)).

---

## 🧬 Psychological Computing & Mental Health

- **mindfulness / CBT-oriented chatbots** — conversational mental-health support with safety guardrails.
- **Passive sensing** — phone/smartwatch signals (sleep, mobility, voice) as longitudinal psychological indicators.
- **Non-contact monitoring** — rPPG (heart rate from face), pupil, micro-expression for unobtrusive assessment.
- **Longitudinal profiling** — baseline comparison, drift detection, early-warning scoring.

> ⚠️ **Ethics note:** psychological-computing systems must preserve context, uncertainty, and a clear support boundary. They are decision-support, not diagnosis.

---

## 🤖 Emotion-Aware Agents & Memory

- **Emotional inertia** — momentum of affective state (EMA-smoothed), not just the last emotion.
- **Tacit field** — a low-pass "background mood" channel separate from explicit emotion.
- **Dyadic relational memory** — the *same event* is consolidated differently by speaker vs. listener ("one story, two lives").
- **Offline replay / consolidation** — sleep-like strengthening + pruning of memory.
- **MemOS / MemOS-Mind** — layered AI memory (facts, user profile, *affective* memory). See [memos-mind](#-projects-from-mac-lab).
- **Agent skills for persona distillation** — compress a person's thinking style into a reusable agent. See [nuwa-skill](#-projects-from-mac-lab).

---

## 🌐 Social Simulation & Digital Twins

- **Agent-based social simulation** — thousands of agents with personality + memory evolve a "parallel world" for policy/prevention pre-play.
- **Group emotion dynamics** — contagion, pluralistic ignorance, conflict residual (structured multi-agent simulation, not averaging).
- **Digital-twin teams** — simulate a real team's affective trajectory to forecast friction.

---

## 🛠️ Tools & Libraries

| Tool | What it does |
|---|---|
| [Transformers](https://github.com/huggingface/transformers) | SOTA NLP / multimodal models |
| [MediaPipe](https://github.com/google-ai-edge/mediapipe) | Face / hand / pose landmarks (478-point face mesh) |
| [openSMILE](https://github.com/audeering/opensmile) | Audio feature extraction (eGeMAPS) |
| [librosa](https://github.com/librosa/librosa) | Python audio analysis |
| [PyTorch](https://github.com/pytorch/pytorch) / [JAX](https://github.com/google/jax) | Deep-learning backends |
| [VoxID](#-projects-from-mac-lab) | ASR + VAD + speaker/voiceprint server (Go) |
| [MindSpider](#-projects-from-mac-lab) | AI-agent opinion-mining crawler |

---

## 📊 Datasets & Benchmarks

- **CMU-MOSI / CMU-MOSEI** — multimodal sentiment & emotion (text+audio+vision).
- **CH-SIMS / CH-SIMS v2.0** — Chinese multimodal sentiment with independent text/audio/visual labels.
- **IEMOCAP** — acted multimodal emotion with multi-annotator ratings.
- **MELD** — multi-party emotion lines in dialogue (*Friends* sitcom).
- **CPED** — Chinese personalized and emotional dialogue dataset.
- **RAF-DB / RAF-ML / RAF-Compound / RAF-AU** — in-the-wild basic, multi-label, compound facial expressions, and action units.
- **FERPlus** — 10-annotator crowd-voted facial expression label distributions.
- **AffectNet / EmoDB / RAVDESS / SAVEE / CREMA-D** — facial & audiovisual vocal expression.
- **Aff-Wild2 / ABAW** — large-scale in-the-wild facial affect + AU.
- **GoEmotions** — 58k Reddit comments with 82 individual annotator IDs and 27 fine-grained emotion categories.
- **DailyDialog / EmpatheticDialogues / ESConv** — emotional and supportive dialogue corpora.
- **EmoBench / ToMBench / OpenToM** — LLM emotional intelligence and Theory-of-Mind reasoning benchmarks.
- **SEWA** — real-world cross-cultural multimodal affect.

---

## 🏛️ Labs & Groups

- **MAC-Lab (Multimedia Affective Computing Lab), Hefei University of Technology** — led by Prof. Xiao Sun (IEEE Senior Member, CAAI). Research: affective NLP, multimodal psychological state modeling, ubiquitous psychological computing, embodied emotional intelligence. → [mac-lab.org](https://sxhfut.github.io)
- **MIT Affective Computing Group** (Rosalind Picard)
- **Humane AI / Oxford Computational Psychiatry**
- **Affective Computing groups at CMU, Imperial, NTU**

---

## 🚀 Projects from MAC-Lab

> Maintained by the MAC-Lab / Prof. Xiao Sun team. Cross-linked here so the list stays actionable.

| Project | What it is |
|---|---|
| [MindChan](https://github.com/sxhfut/MindChan) | Continuous expression engine for a 2-inch desktop robot — 71 expressions, 3 colours, 16 ms/frame on ESP32-S3. *"The body is open; the mind is not."* |
| [MindModel](https://github.com/sxhfut/MindModel) | Local LLM & hardware selector (macOS SwiftUI + Rust core, open-source & offline) — tells you what local models your machine can run, how fast, and why. |
| [Emotion-Memory](https://github.com/sxhfut/Emotion-Memory) | LLM-driven emotion-targeted memory engine with **emotional inertia, tacit field, dyadic relational memory, offline replay** — runs with *no API key*. ⭐ Live demo included. |
| [memos-mind](https://github.com/sxhfut/memos-mind) | Three-layer mind-memory system (affective + personality + values + user-perception). Published on PyPI. |
| [nuwa-skill](https://github.com/sxhfut/nuwa-skill) | Claude-Code skill that distills *how anyone thinks* into a reusable agent persona. |
| [MindSpider](https://github.com/sxhfut/MindSpider) | AI-agent opinion-mining crawler across 13 platforms. |
| [VoxID](https://github.com/sxhfut/VoxID) | High-performance ASR + VAD + voiceprint server (Go, ONNX). |
| [deep-learning-for-sentiment-analysis](https://github.com/sxhfut/deep-learning-for-sentiment-analysis) | Curated papers & resources for multimodal sentiment analysis. |
| [emonet](https://github.com/sxhfut/emonet) | Continuous valence/arousal estimation from faces (Nature MI paper impl.). |
| [sxhfut.github.io](https://github.com/sxhfut/sxhfut.github.io) | MAC-Lab bilingual official website. |

> 🔬 The production-grade **MindOS** ecosystem (MindMirror, MindScore, MindTalk, MindPet, MindEVO) is developed at MAC-Lab and is **not open-source**; the projects above are the public, research-oriented surface of the same paradigm.

---

## 📖 Surveys & Courses

- **Affective Computing surveys** — yearly reviews in IEEE Transactions on Affective Computing.
- **Multimodal Machine Learning** — Baltrušaitis et al. tutorial (CVPR/ACL).
- **NLP & ML courses, Hefei University of Technology** — by Prof. Xiao Sun (NLP, HCI frontiers, Machine Learning).

---

## Contributing

 Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and open a PR. Keep entries:

1. **Accurate** — cite the original authors/venue.
2. **Categorized** — place under the right section.
3. **Useful** — prefer maintained, reproducible resources.
4. **Attributed** — never re-label someone else's work as your own.

## License

Released under the [MIT License](LICENSE). Curated content remains the property of its respective authors; this list is a pointer, not a claim.
