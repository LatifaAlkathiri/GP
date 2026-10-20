# Chapter 2: Information Gathering — Banan Project

This directory houses the research, literature review, and user requirements for **Banan** — a healthcare communication platform connecting medical staff with Deaf and Hard-of-Hearing (DHH) patients using Saudi Sign Language (SSL) avatars and Speech-to-Text translation.

---

## 📌 Chapter Overview

Chapter 2 establishes the empirical and theoretical foundations of the Banan project. It provides a detailed account of all information-gathering methodologies conducted to:
* Analyze existing market solutions.
* Identify technical and communication gaps in the Saudi healthcare sector.
* Gather direct user feedback from the local DHH community.

> 💡 **Impact:** The findings detailed in this chapter directly inform and shape the system requirements, architectural design, and functional scope presented in subsequent chapters.

---

## 🎯 Objectives & Key Goals

1. **Understand Communication Barriers:** Investigate challenges DHH individuals face during medical consultations (e.g., interpreter availability, patient privacy, and written Arabic literacy).
2. **Review Literature:** Examine current research in Sign Language Machine Translation (SLMT), rule-based NLP, avatar animation smoothing, and predictive AI messaging.
3. **Analyze Competitors:** Benchmark four existing market solutions (**Ava**, **Hand Talk**, **Kara**, and **Eshara**) against Banan across 10 key functional dimensions.
4. **Gather Community Feedback:** Analyze quantitative and qualitative data from a targeted survey of **123 DHH participants** to validate community needs and feature demands.
5. **Synthesize System Requirements:** Translate research findings into concrete, prioritized functional requirements for the Banan platform.

---

## 👥 Team Work Division

| Member | Assigned Sections | Key Contributions | Dedicated File |
| :--- | :--- | :--- | :--- |
| **Dana** | • 2.1.1 Literature Review<br>• 2.1.2 Related Apps (Kara & Eshara) | • Authored complete literature review (Sections A–E: barriers, translation models, AI replies, tech stack).<br>• Conducted detailed analysis of Kara & Eshara. | [01_LiteratureReview_and_Apps34-Dana.md](01_LiteratureReview_and_Apps34-Dana.md) |
| **Latifah** | • 2.1.2 Related Apps (Ava & Hand Talk)<br>• Table 3: Comparison Matrix | • Conducted detailed analysis of Ava & Hand Talk.<br>• Compiled Table 3 (10-feature comparative matrix). | [02_Apps12_and_ComparisonTable-Latifah.md](02_Apps12_and_ComparisonTable-Latifah.md) |
| **Ruba** | • 2.1.3 Questionnaire | • Analyzed demographics, communication barriers, independence needs, and qualitative survey data from 123 respondents. | [03_Questionnaire-Ruba.md](03_Questionnaire-Ruba.md) |
| **Deema** | • 2.2 Conclusion & Outcomes | • Synthesized research findings into actionable system requirements and defined Banan's functional scope boundaries. | [04_Conclusion_and_Outcomes-Deema.md](04_Conclusion_and_Outcomes-Deema.md) |

---

## 📂 Repository & Folder Structure

* 📁 **Chapter2_Information_Gathering/**
  * 📄 [README.md](README.md) — *Project overview & team documentation*
  * 📄 [01_LiteratureReview_and_Apps34-Dana.md](01_LiteratureReview_and_Apps34-Dana.md) — *(Lit Review + Kara & Eshara)*
  * 📄 [02_Apps12_and_ComparisonTable-Latifah.md](02_Apps12_and_ComparisonTable-Latifah.md) — *(Ava & Hand Talk + Matrix)*
  * 📄 [03_Questionnaire-Ruba.md](03_Questionnaire-Ruba.md) — *(Survey & Data Analysis)*
  * 📄 [04_Conclusion_and_Outcomes-Deema.md](04_Conclusion_and_Outcomes-Deema.md) — *(Requirements & Outcomes)*
  * 📁 **assets/**
    * 🖼️ [ava_ui.png](assets/ava_ui.png) — *Ava Application UI*
    * 🖼️ [hand_talk_ui.png](assets/hand_talk_ui.png) — *Hand Talk Application UI*
    * 🖼️ [kara_ui.png](assets/kara_ui.png) — *Kara Technologies UI*
    * 🖼️ [eshara_ui.png](assets/eshara_ui.png) — *Eshara Service UI*

---

## 📝 File Details & Summary

### 📄 [01_LiteratureReview_and_Apps34-Dana.md](01_LiteratureReview_and_Apps34-Dana.md)
* **Author:** Dana
* **Section 2.1.1 (Literature Review):** Covers DHH healthcare barriers, sign language machine translation, AI smart replies, and Banan's core tech stack (*SSL Library, DeepMotion Animate 3D, Mixamo, OpenAI/Gemini APIs, Google Cloud STT*).
* **Section 2.1.2 (Applications 3 & 4):** Comprehensive analysis of **Kara** (AI avatar translation) and **Eshara** (Saudi VRS).

### 📄 [02_Apps12_and_ComparisonTable-Latifah.md](02_Apps12_and_ComparisonTable-Latifah.md)
* **Author:** Latifah
* **Section 2.1.2 (Applications 1 & 2):** Comprehensive evaluation of **Ava** (STT transcription) and **Hand Talk** (3D sign avatar).
* **Table 3 (Comparison Matrix):** A 10-feature matrix benchmarking Banan against competitors across criteria such as Arabic/SSL support, STT, avatar animation quality, bidirectional communication, and AI suggestions.

### 📄 [03_Questionnaire-Ruba.md](03_Questionnaire-Ruba.md)
* **Author:** Ruba
* **Section 2.1.3 (Questionnaire):** Empirical analysis of 123 DHH respondents. Key highlights:
  * **Hospitals** ranked #1 location for communication difficulty (**68.3%**).
  * Written literacy challenges reported by **77.3%**.
  * Reliance on third-party interpreters reported by **82.2%**.
  * **89.5%** receptivity rate toward virtual sign avatars.

### 📄 [04_Conclusion_and_Outcomes-Deema.md](04_Conclusion_and_Outcomes-Deema.md)
* **Author:** Deema
* **Section 2.2 (Conclusion & Outcomes):** Maps all empirical research findings directly to system scope, justifying the SSL rule-based NLP pipeline, dictionary requirements, quick-phrase cards, AI response suggestions, and UI design decisions.

---

## ⚙️ Integration & Assembly Guidelines

When merging individual documents into the chapter's final master document:

1. **Individual Verification:** Check for formatting consistency, typographical errors, and section completeness before merging.
2. **Asset Management:** Store all figures in the `assets/` directory using clear naming conventions (e.g., `app_name_ui.png`).
3. **Format Alignment:** Adhere strictly to the project template's font hierarchies (Heading 1, 2, 3), captioning formats, and citation style.
4. **Cross-Referencing:** Double-check sequential numbering for all citations, figures, and tables across merged documents.

---

<p align="center">
  <b>Banan Project Team</b> — <i>Healthcare Communication for Everyone.</i>
</p>
