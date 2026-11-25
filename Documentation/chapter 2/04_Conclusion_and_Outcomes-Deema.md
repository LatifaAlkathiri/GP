## 2.2 Conclusion and Outcomes

The three information-gathering techniques helped us understand the problem from different sides and turn what we found into system requirements. This section explains what we learned from each technique and how it shaped Banan's requirements.

### Literature review

The literature review showed that Deaf patients face communication barriers in healthcare for different reasons: unqualified interpreters [37], loss of privacy when family members interpret [38], and the weakness of written notes in medical situations [39]. From this, we learned that the Deaf user should be able to communicate with the healthcare staff directly, without needing another person, and that written Arabic alone is not enough. This led to the requirement of showing the healthcare staff's messages in SSL.

The review also showed that SSL has its own grammar and follows an SVO order that is different from Arabic [5]. This means that showing the signs of Arabic words in the same order as the sentence would not give correct SSL. Because of this, we added three requirements: storing common healthcare phrases as complete entries, reordering the words of unmatched sentences using simple SSL rules, and using fingerspelling for words that are not in the dictionary.

For translation, the rule-based studies [40], [43] showed that rules combined with a sign dictionary can work in the health domain, and that the vocabulary must be validated and region-specific. The learning-based studies [41], [42] need large training data, which is not available for SSL. We therefore chose the rule-based approach and added the requirement that every sign in the dictionary comes from a recorded and verified source, with SSHI [16] as the main source, and is reviewed before it is used.

Finally, studies [44]–[46] showed that suggested replies reduce the effort of writing a message, and that users prefer to stay in control of what is sent [46]. This led to the requirement that the AI-suggested response is placed in the message field, where the Deaf user can edit or ignore it before sending.

### Comparison with related applications

The comparison in Table 4 showed that each application solves only part of the problem. Ava [47] showed that real-time Speech-to-Text is useful, but it has no sign language. Hand Talk [48] and Kara [49] showed that avatars can present sign language, but they do not support SSL and only work in one direction. Eshara [50] is the only one that supports SSL and two-way communication, but it depends on human interpreters, so it is limited by their availability and working hours. We also noticed that none of these applications gives the Deaf user a fast way to reply without typing a full message.

From these gaps, we learned that Banan needs to:

- work automatically without a human interpreter
- support two-way communication in one application
- accept spoken Arabic from the healthcare staff
- present SSL through an avatar
- give the Deaf user faster ways to reply through quick-phrase cards and AI-suggested responses

The comparison also helped us decide what is outside our scope. Features such as camera-based communication and image translation are not needed for our goal, so they were not included.

### Questionnaire

The questionnaire was answered by 123 participants, and most of them were Deaf and used sign language as their main way of communication. Hospitals and clinics were the most common place of difficulty (68.3%). This led us to focus the scope on hospitals and to choose the quick-phrase cards and the dictionary words based on common hospital communication.

In addition, 77.3% had difficulty reading written text frequently or sometimes, and 82.2% needed another person to translate for them. These results confirmed what the literature review showed: text alone is not enough. They led to the requirement of presenting the healthcare staff's messages in SSL and of reducing how much the Deaf user has to read and type. However, not all users of Banan rely on sign language in the same way. Some participants described themselves as hard of hearing, 13.8% understood sign language but did not use it frequently, and 22.8% rarely or never had difficulty reading. Such users may find written Arabic easier to follow. In addition, medical terms that are not in the dictionary, such as medication names, are fingerspelled letter by letter, which can be long and difficult to follow. For these reasons, the Arabic text of the message is shown below the avatar animation as a support to the SSL output, not as a replacement for it.

Also, 89.5% considered an application with a virtual character helpful or potentially helpful, which supported using avatar animations as the main output. The wide range of participants' ages led to the requirement of a clear and simple interface. Finally, in the open-ended answers, some participants asked for AI help and ready-made reply cards, which supported adding AI-suggested responses and quick-phrase cards.

### Overall

Each technique added something different. The literature review shaped how the Arabic-to-SSL conversion works and why it needs SSL word-order rules. The comparison showed what is missing in existing applications and what is outside our scope. The questionnaire confirmed that the problem is real for our target users and helped us decide the scope, the main output and the ways the Deaf user replies. These findings were used to define the system requirements in the next chapter.
