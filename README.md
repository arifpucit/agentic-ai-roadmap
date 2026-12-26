# Generative & Agentic AI Roadmap

**→ [arifpucit.github.io/agentic-ai-roadmap](https://arifpucit.github.io/agentic-ai-roadmap/)**

**Start here:** [Generative & Agentic AI: A Comprehensive Overview](https://www.arifbutt.me/wp-content/uploads/2026/08/Overview-of-GenAI-ver3.0-1.pdf), the course overview slides (PDF, 176 slides).

The roadmap page of the **Generative and Agentic AI** course by Dr. Muhammad Arif Butt, Department of Data Science, University of the Punjab. It follows the course repository, [arifpucit/Generative-and-Agentic-AI](https://github.com/arifpucit/Generative-and-Agentic-AI), lecture by lecture: what every notebook teaches, the skills of every stage, the four programming assignments, and the videos, papers and documentation of every part.

**4 stages · 11 parts · 56 notebooks · 4 programming assignments**

## The path

| Stage | Parts | Lectures | Assignment |
|---|---|---|---|
| **1 · Use** AI models | 0 Lab set-up · 1 Frontier models and prompting · 2 Open-source models and LLM apps · 3 Multi-modality and evaluation | Lec 00 – 15, 11A | 1 · Multimodal AI Assistant |
| **2 · Understand** and adapt models | 4 Under the hood · 5 Fine-tuning | Lec 16 – 26 | 2 · Fine-Tuning a Small Language Model |
| **3 · Connect** models to your data | 6 Databases · 7 LangChain and RAG | Lec 27 – 38 | 3 · Voice-Enabled Hybrid RAG Assistant |
| **4 · Act**: build agents | 8 AI agents and their safety · 9 Model Context Protocol · 10 Skills, multi-agent systems and frameworks | Lec 39 – 54 | 4 · Building an Agent Harness |

Stages 1 to 3 are the Generative AI half of the course, and stage 4 is the Agentic AI half. The parts and their numbers are the same as in the README of the course repository.

## What the page shows

- **The course on one screen:** the four stages with their parts and assignments. Everything is a link.
- **Before you start:** a short self-check of the prerequisites (Python, machine learning, deep learning), what you need, how every notebook is built, and a routine for every lecture.
- **A page for every stage:** the skills you have after its notebooks and its assignment, its parts, the assignment with the public link of its handout, and further project ideas.
- **A page for every part:** one card per notebook with what you learn (written from the notebook's own learning agenda), links to open it on GitHub or in Colab, the API keys and the software it needs, and the videos, repositories, documentation and papers of the part.
- **The security thread:** where each attack and each defence is taught, from prompt injection in Lec 04 to the agent capstones.
- **What next?** AI-augmented cybersecurity, AI governance, the road to AGI and ASI, AI that improves itself, coding agents and fresh graduates, and where to keep learning.

## Moving around

- Link straight to a page: `#stage-1` … `#stage-4`, `#part-0` … `#part-10`, and a lecture with `#lec-07`, `#lec-11A` or `#lec-38`.
- Sections of the first page: `#map`, `#prereq`, `#stages`, `#assignments`, `#security`, `#resources`, `#whatnext`.
- The old links `#P1` … `#P5` and `#L1` … `#L20` still work: they lead to the part that now holds their content.
- On the page: the **←** and **→** keys move through the stages and parts in order (useful when presenting), **/** opens the search, and the moon button switches between light and dark.

## Notes

- The page is a **single self-contained `index.html`**: no build step, no framework, logos embedded. It needs only Google Fonts and falls back to system fonts offline.
- All content lives in one JSON line, `const D = {...}`: `stages`, `parts` (each with its `lectures` and `res`), `assignments`, `prereq`, `ideas`, `security`, `next` and `beyond`. Text may use `` `backticks` `` for code.
- A notebook's links are built from its file name in the course repository. If a notebook is renamed there, update its `u` and `colab` fields.
- The figures in **What next?** are as of November 2026; refresh them when the sources publish new editions.
- Compiled October 2026. Rebuilt in December 2026 around the final 56 notebooks of the course.

---

© 2026 Dr. Muhammad Arif Butt, University of the Punjab
