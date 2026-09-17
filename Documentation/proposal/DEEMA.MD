# The Solution

To address the communication barriers faced by Deaf and hard-of-hearing individuals in healthcare environments, Banan "بَنان" will provide a communication application designed for use in hospitals and pharmacies.

The application will support communication in two directions.

## Communication from the Employee to the Deaf User

The employee can enter an Arabic message by either typing it or speaking into the microphone.

When the employee speaks, the application first converts the speech into Arabic text using a Speech-to-Text component. The employee can then review and edit the generated text before sending it.

The Arabic text is then processed by the application. The sentence is divided into supported words or phrases, and each word or phrase is searched for in the project’s validated Saudi Sign Language Dictionary.

The dictionary will contain the Arabic words and phrases needed for common hospital and pharmacy interactions. Each entry will be linked to its corresponding Saudi Sign Language reference video.

Saudi Sign Language is treated in this project as its own language, not a signed version of Arabic. This is based on linguistic research showing that SSL has a grammar of its own, with a basic word order (SVO) that does not follow Arabic sentence structure [34]. For this reason, the project relies on a dedicated SSL dictionary instead of mapping Arabic words directly onto signs. However, to fill vocabulary gaps, Arabic Sign Language (ArSL) is utilized as a supplementary resource. Any borrowed signs are carefully validated before integration, ensuring SSL remains the primary language of the system.

These reference videos will then be converted into avatar animations using DeepMotion Animate 3D. When matching words or phrases are found, the application retrieves the corresponding avatar animations and plays the animations sequentially.

If a word or phrase is not available in the validated Saudi Sign Language Dictionary, the system falls back to fingerspelling by displaying the corresponding sign for each Arabic letter in sequence.

This allows the Arabic message to be presented to the Deaf user through a sequence of Saudi Sign Language avatar animations, while fingerspelling provides a fallback for unsupported words or phrases.

### The Process

**Arabic Speech → Speech-to-Text → Arabic Text → Text Processing → Words/Phrases → Validated Saudi Sign Language Dictionary → Matching Sign Available?**

- **Yes →** Avatar Animation
- **No →** Fingerspelling (Letter-by-Letter Sign Sequence)

The resulting animations are then played sequentially to present the message to the Deaf user.

The system does not generate new signs. Instead, it uses validated sign-language references from the project’s dictionary and uses fingerspelling when a supported word or phrase is not available.

## Communication from the Deaf User to the Employee

The Deaf or hard-of-hearing user can respond using customizable quick-response cards or by typing an Arabic message with AI assistance, which analyzes the employee's input and the healthcare context to suggest accurate and relevant responses.

The selected or typed response is displayed as Arabic text, allowing the Deaf user to review it before communicating the response to the employee. The Deaf user can then choose whether to use Text-to-Speech to read the response aloud to the employee or simply display the Arabic text.

Therefore, two-way communication in Banan consists of:

### Employee → Deaf User

**Arabic speech/text → Text processing → Validated Saudi Sign Language Dictionary → Avatar Animations / Fingerspelling fallback**

### Deaf User → Employee

**Quick-response card/typed text with AI assistance → Text display → Optional Text-to-Speech**

The application is intended to support common and routine interactions in hospitals and pharmacies. It is not intended to replace professional sign-language interpreters, particularly for complex, emergency, or highly sensitive medical communication.


# Timeline

**Table 3: Timeline**

| Phase | Description of the Tasks | Start and End Dates |
|---|---|---|
| Proposal | Outline the project's objectives, scope, proposed solution, target users, timeline, and team responsibilities. Conduct background research to establish the context, motivation, and communication challenges faced by Deaf and hard-of-hearing individuals in public services. | 1 Sep – 6 Sep (4 days) |
| Introduction |  | 7 Sep – 10 Sep (3 days) |
| Information Gathering | Collect and organize the data and resources the project depends on, using methods such as literature review and surveys. | 11 Sep – 22 Sep (12 days) |
| System Analysis | Define the system's functional and non-functional requirements and translate user needs into analysis diagrams that model how the system should behave. | 23 Sep – 19 Oct (24 days) |
| System Design | Design the overall system architecture, including the database structure and the user interface, to demonstrate how the application will function. | 23 Oct – 15 Nov (24 days) |
| Conclusion | Wrap up the project by summarizing the work completed, suggesting directions for future development, acknowledging contributors, and delivering the final presentation. | 19 Nov – 25 Nov (7 days) |


# Roles and Responsibilities

## Table 4: Roles

| Role | Participant |
|---|---|
| Clients | Deaf and hard-of-hearing individuals |
| Sponsor | King Saud University |
| Project Manager | Latifah Fahad Alkathiri |
| Team | Latifah Fahad Alkathiri, Deema Nasser Alsunaidi, Dana Musaad AlQwaifel, Ruba Abdullah Alhajeri |


## Table 5: Responsibilities

| Role | Responsibility | Participant |
|---|---|---|
| Leader | • Organize and schedule team meetings.<br>• Distribute tasks among members.<br>• Ensure deliverables are submitted on schedule.<br>• Serve as the main point of contact with the supervisor. | Latifah Fahad Alkathiri |
| Documentation | • Draft the content of the project report.<br>• Proofread for academic tone and grammatical accuracy. | All Members |
| Information Gathering | • Gather detailed information by conducting interviews and surveys. | All Members |
| Analysis | • Determine all the system's requirements.<br>• Draw the system diagram. | All Members |
| Design | • Select appropriate programming languages.<br>• Build application interface.<br>• Build design diagrams and database schema. | All Members |
| Implementation | • Program coding. | All Members |
| Testing | • Run tests across the full application.<br>• Resolve identified bugs and errors. | All Members |
| Supervision | • Track the project's progress against its goals.<br>• Evaluate each phase and provide feedback. | Dr. Rana Abaalkhail |
