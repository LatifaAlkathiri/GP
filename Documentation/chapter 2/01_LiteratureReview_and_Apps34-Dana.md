# 2.1 Information Gathering Techniques

## 2.1.1 Literature Review

Effective communication in healthcare environments is considered a critical challenge for Deaf and hard-of-hearing (DHH) individuals, with the World Health Organization estimating that a significant share of the global population lives with disabling hearing loss [1]. In this literature review, we argue that while digital communication tools are widely available, bridging the gap between hearing healthcare providers and Deaf patients requires specialized solutions that treat sign language as an independent, fully realized language rather than a direct translation of spoken text.

### A. Communication Barriers Between Deaf/Hard-of-Hearing Patients and Healthcare Providers
A systematic narrative review of DHH patients' healthcare communication experiences found that communication breakdowns are driven largely by unqualified interpretation and a lack of provider cultural competence [41]. This is compounded by a heavy reliance on family members as informal interpreters: a qualitative study on Deaf individuals' access to health knowledge found that informal interpretation by relatives can compromise patient privacy and confidentiality and may lead to withheld or inaccurate information [42]. 

While traditional text-based applications or basic Speech-to-Text (STT) tools offer partial solutions, focus-group research on Deaf patients' preferred clinical communication methods found that writing back-and-forth introduces its own barriers: limited language proficiency, unfamiliar medical terminology, and providers' tendency to abbreviate meaning written text alone is often insufficient in high-stakes medical contexts [43]. Because sign language is the primary language for many Deaf individuals, with its own distinct grammatical structure—Saudi Sign Language (SSL), for instance, has been shown to follow a Subject-Verb-Object (SVO) constituent order independent of spoken Arabic syntax [35]—relying solely on written Arabic can lead to lower health literacy and misunderstandings in critical medical contexts.

### B. Sign Language Machine Translation
To overcome the limitations of text-only communication, recent technological advancements have shifted toward sign-language machine translation. Early work on Arabic Sign Language demonstrated that a rule-based translation system between Arabic text and Arabic Sign Language, built on morphological and syntactic analysis, could support communication specifically within the health domain [44]. 

Building on this direction, more recent systems integrate Natural Language Processing (NLP) with sign avatars to deliver translation with greater linguistic fidelity: a linguistically informed transformer model for text-to-ASL translation achieved substantial gains in gloss-translation accuracy over baseline approaches, including on domain-specific data [45]. Unlike pre-recorded videos, avatar-based systems can dynamically stitch together individual signs into continuous, natural-looking sequences by predicting the co-articulation between adjacent signs, rather than simply concatenating isolated gestures [46]. Authors of related research on Arabic-to-Arabic Sign Language translation using 3D avatar technology similarly note that preserving the fluidity and accuracy of a specific Arabic sign language variety requires a validated, region-specific translation model rather than a generic one [47].

### C. AI-Assisted Predictive and Context-Aware Responses
Another line of work worth mentioning is context-aware, AI-assisted response generation. Google's Smart Reply system demonstrated that automatically suggesting short, contextually relevant responses can meaningfully reduce the effort required to compose a message [48]. 

Applied directly to healthcare communication for DHH users, a recent AI-powered communication application designed for medical consultations was found to improve communication clarity and reduce misunderstandings between healthcare professionals and DHH patients, with users specifically valuing its real-time response generation [49]. Research on context-aware predictive text further shows that suggestion accuracy improves when systems account for the content of a conversation partner's messages, and that users of assistive communication systems consistently prefer predictive tools that keep them—rather than the system—in control of what is ultimately said [50]. Providing context-aware smart replies alongside traditional text input therefore empowers Deaf users to communicate efficiently without losing agency.

### D. Comparison of the Reviewed Studies
Comparing these studies shows clear similarities and differences:
* **Healthcare Barriers:** Studies [41], [42], and [43] all agree that Deaf patients struggle to communicate in healthcare, but each points to a different cause: [41] to unqualified interpreters, [42] to the privacy risk of relying on family members, and [43] to the weakness of written notes.
* **Translation Approaches:** In translation, [44] and [47] are similar because both use rules and a sign dictionary to translate Arabic text into Arabic Sign Language, while [45] and [46] are similar because both use machine learning. They differ in focus: [45] translates text into American Sign Language, and [46] only makes the avatar's movement smoother.
* **Predictive Smart Replies:** Studies [48], [49], and [50] all support suggested replies, but [48] was built for email, [49] for medical consultations with Deaf patients, and [50] adds that the user must stay in control of the final message. Across all of them, none of the translation studies [44]–[47] targets Saudi Sign Language, and none combines translation with reply suggestions. **Banan** therefore follows the rule-based approach of [47] and the smooth movement of [46], and adds reply suggestions in the way described in [48]–[50].

### E. Tools and Technologies Used in Banan
* **Saudi Sign Language Library [10]:** Published by the Saudi Association for Hearing Impairment, containing roughly 8,000 community-referenced signs. In Banan, it serves as the primary validated vocabulary and grammar reference for the avatar's sign content. For medical-specific signs not covered, additional vocabulary is sourced from verified recordings of credible signers and cross-checked with Deaf individuals.
* **DeepMotion Animate 3D [11]:** A cloud-based AI motion-capture platform converting 2D video into 3D animation data. In Banan, it converts recorded videos of validated signers into 3D motion data.
* **Mixamo [34]:** Used solely for auto-rigging the base 3D avatar skeleton (its stock animation library is not used).
* **OpenAI API [32] / Google Gemini [33]:** Powers the AI-assisted predictive reply feature, generating context-aware response suggestions based on the ongoing medical conversation.
* **Google Cloud Speech-to-Text [27]:** Converts the healthcare provider's spoken Arabic into text in real time.

Together, these tools form the technical backbone of Banan's implementation.

---

## 2.1.2 Comparison with Related Applications (Part 2)

### 3. Kara
Kara is an AI-powered sign language platform developed by Kara Technologies in New Zealand. Kara turns text, audio, and video into sign language using a 3D avatar that Kara calls a "digital human". Kara combines pre-recorded signs with facial animation through AI. Kara is used in healthcare, banking, education, and public transport.

![Kara Technologies UI](assets/kara_ui.png)  
*Figure 6: Kara Technologies UI*

* **Limitations:** Kara does not support Saudi Sign Language (SSL). Its products translate one way from other languages into sign language, not two-way conversation. Kara is not specifically designed for hospital services. While Kara shows how AI and avatars can translate multiple input types into sign language, its lack of SSL, Arabic, and two-way communication highlights the gap that Banan fills in the Saudi healthcare context.

### 4. Eshara
Eshara is a government-supported video relay service in Saudi Arabia, developed in collaboration with the Ministry of Human Resources and Social Development. It connects Deaf or hard-of-hearing individuals with certified interpreters via live video calls, facilitating two-way translation between Saudi Sign Language (SSL) and spoken Arabic across public sectors and hospitals.

![Eshara Service UI](assets/eshara_ui.png)  
*Figure 7: Eshara service UI*

* **Limitations:** Eshara relies entirely on human interpreters and stable internet connections. Its efficiency is constrained by interpreter availability, service operating hours, and potential network instability in healthcare environments. Furthermore, relying on live professionals for high-frequency, routine phrases in hospitals can lead to longer waiting times and inefficient resource allocation. While Eshara confirms the critical importance of SSL and Arabic, its reliance on human mediation highlights the gap that Banan fills by providing an instant, automated, and scalable two-way communication system.
