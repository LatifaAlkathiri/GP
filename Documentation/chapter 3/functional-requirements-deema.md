## 3.4.1 Functional Requirements

[FR-1] Account Management
•	[FR-1.1] The Deaf or hard-of-hearing user shall be able to create an account.
•	[FR-1.2] The Deaf or hard-of-hearing user shall be able to log in to the system.
•	[FR-1.3] The Deaf or hard-of-hearing user shall be able to log out of the system.
•	[FR-1.4] The Deaf or hard-of-hearing user shall be able to reset a forgotten password.
•	[FR-1.5] The Deaf or hard-of-hearing user shall be able to view their account.
•	[FR-1.6] The Deaf or hard-of-hearing user shall be able to edit their account information.
•	[FR-1.7] The Deaf or hard-of-hearing user shall be able to delete their account.

[FR-2] Deaf or Hard-of-Hearing User
•	[FR-2.1] The Deaf or hard-of-hearing user shall be able to start a new conversation.
•	[FR-2.2] The Deaf or hard-of-hearing user shall be able to view the healthcare staff's message as Saudi Sign Language (SSL) avatar animations.
•	[FR-2.3] The Deaf or hard-of-hearing user shall be able to view the healthcare staff's message as Arabic text below the avatar animation.
•	[FR-2.4] The Deaf or hard-of-hearing user shall be able to replay the avatar animation from the start.
•	[FR-2.5] The Deaf or hard-of-hearing user shall be able to send a quick-phrase card to the healthcare staff with a single tap.
•	[FR-2.6] The Deaf or hard-of-hearing user shall be able to select the AI-suggested response, which shall be placed in the message input field for editing.
•	[FR-2.7] The Deaf or hard-of-hearing user shall be able to type an Arabic message.
•	[FR-2.8] The Deaf or hard-of-hearing user shall be able to edit their message before sending it.
•	[FR-2.9] The Deaf or hard-of-hearing user shall be able to send the final Arabic message to the healthcare staff.
•	[FR-2.10] The Deaf or hard-of-hearing user and the healthcare staff shall be able to switch manually between Deaf mode and Staff mode during the conversation.
•	[FR-2.11] The Deaf or hard-of-hearing user shall be able to end a conversation.
•	[FR-2.12] If the Deaf or hard-of-hearing user opens the application while a conversation is still active, the system shall return the user to that conversation in Deaf mode.

[FR-3] Healthcare Staff 
•	[FR-3.1] The healthcare staff shall be able to type an Arabic message using the Deaf or hard-of-hearing user's device.
•	[FR-3.2] The healthcare staff shall be able to speak an Arabic message using the device microphone.
•	[FR-3.3] The healthcare staff shall be able to edit the message before sending it.
•	[FR-3.4] The healthcare staff shall be able to send the final Arabic message.
•	[FR-3.5] The healthcare staff shall be able to view the Deaf or hard-of-hearing user's messages as Arabic text.
[FR-4] System
•	[FR-4.1] The system shall display an introduction message with the Deaf or hard-of-hearing user's name on the home page.
•	[FR-4.2] The system shall start every conversation in Deaf mode.
•	[FR-4.3] The system shall convert the healthcare staff's spoken Arabic into text and display it in the message input field while the healthcare staff is speaking.
•	[FR-4.4] The system shall normalize the healthcare staff's Arabic text by removing diacritics and standardizing word forms.
•	[FR-4.5] The system shall first match the full message against the phrases stored in Banan's validated Saudi Sign Language Dictionary.
•	[FR-4.6] The system shall tokenize or segment the normalized Arabic text into individual words or known multi-word phrases.
•	[FR-4.7] The system shall reorder the words of messages that do not match a stored phrase using simple SSL word-order rules.
•	[FR-4.8] The system shall match each word or phrase against Banan's validated Saudi Sign Language Dictionary.
•	[FR-4.9] The system shall retrieve the corresponding SSL avatar animation for each matched word or phrase.
•	[FR-4.10] The system shall use fingerspelling only for words that are not available in the dictionary, by displaying the sign of each Arabic letter in sequence.
•	[FR-4.11] The system shall play the matched avatar animations and any required fingerspelling animations automatically and sequentially in the correct order, with a short blend between each two animations, when the Deaf user opens Deaf mode after a new healthcare staff message.
•	[FR-4.12] The system shall generate one AI-suggested response after each healthcare staff message, based on all messages of the current conversation from both sides.
•	[FR-4.13] The system shall display the AI-suggested response above the message input field.
•	[FR-4.14] The system shall display a set of quick-phrase cards to the Deaf or hard-of-hearing user during the conversation.
•	[FR-4.15] The system shall automatically display the Deaf or hard-of-hearing user's messages on the healthcare staff's interface, with the user's name and the time each message was sent.
•	[FR-4.16] The system shall save each message temporarily during the conversation, with its sender type based on the current mode.
•	[FR-4.17] The system shall delete the conversation and all its messages and its AI-suggested response when the conversation ends.
•	[FR-4.18] The system shall only change the displayed mode when a user switches between Deaf mode and Staff mode, without sending, deleting or changing any message.
•	[FR-4.19] The system shall generate the AI-suggested response as one short sentence that does not mention any symptom, medication, allergy, diagnosis or medical history not stated in the Deaf user's messages and does not give medical advice.
•	[FR-4.20] The system shall automatically delete a conversation, together with its messages and AI-suggested response, if no message is sent for 2 hours after the last message, or after the start of the conversation if no message was sent.
•	[FR-4.21] The system shall display a privacy notice on first use, explaining that messages are processed by external services and deleted after the conversation, and the user shall accept it before using the application.

