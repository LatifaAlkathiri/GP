## Table 18: Type Message to Healthcare Staff Use Case Description

### Use Case Name
Type Message to Healthcare Staff

### Scenario
The Deaf or hard-of-hearing user types an Arabic message and sends it to the Healthcare staff.

### Triggering Event
The Deaf or hard-of-hearing user wants to type an Arabic message.

### Brief Description
The Deaf or hard-of-hearing user enters an Arabic message using the text input field, edits it if needed and sends it. The message appears to the healthcare staff as Arabic text.

### Actors
Deaf or Hard-of-Hearing User.

### Related Use Case
None.

### Stakeholders
Healthcare staff, Deaf or Hard-of-Hearing User.

### Preconditions
A conversation has been started.

### Postconditions
The message is sent and displayed to the healthcare staff as Arabic text.

### Flow of Activities

| User | System |
|---|---|
| The user selects the Deaf mode. | 1.1 The system displays the message field and activates the text input. |
| The user types an Arabic message in the message field. | 2.1 The system displays the entered Arabic text. |
| The user edits the message if needed. | |
| The user taps "Send". | 4.1 The system checks that the message is not empty.<br>4.2 The system saves the message in the current conversation.<br>4.3 The system sends the message.<br>4.4 The system displays the message as Arabic text to the healthcare staff. |

### Exception Condition
- **4.1** The message field is empty. The "Send" button stays disabled until a message is entered.

---

## Table 19: Select Quick Phrase Use Case Description

### Use Case Name
Select Quick Phrase

### Scenario
The Deaf or hard-of-hearing user selects predefined quick-phrase card.

### Triggering Event
The Deaf or hard-of-hearing user wants to send using a quick-phrase card.

### Brief Description
The system displays the available predefined quick-phrase card, and the user selects one, and it is sent directly to the Healthcare staff.

### Actors
Deaf or Hard-of-Hearing User.

### Related Use Case
None.

### Stakeholders
Deaf or Hard-of-Hearing User, Healthcare staff.

### Preconditions
A conversation has started.

### Postconditions
The phrase is sent and displayed to the Healthcare staff as an Arabic text.

### Flow of Activities

| User | System |
|---|---|
| 1. The user selects Deaf mode. | 1.1 The system displays predefined quick phrases. |
| 2. The user taps one of the quick phrases. | 2.1 The system saves the phrase as a message in the current conversation.<br>2.2 The system sends the phrase to the healthcare staff.<br>2.3 The system displays the phrase as Arabic text to the healthcare staff. |

### Exception Condition
None.

---

## Table 20: Send AI-Suggested Message Use Case Description

### Use Case Name
Send AI-Suggested Message

### Scenario
The Deaf or hard-of-hearing user replies to the healthcare staff using the AI-suggested Arabic response.

### Triggering Event
The Deaf or hard-of-hearing user wants to reply using an AI-suggested response after the healthcare staff sends a message.

### Brief Description
After each healthcare staff message, the AI service generates one reply suggestion based on the current conversation. The user selects it, it is placed in the reply field, and the user can edit it before sending it to the healthcare staff.

### Actors
Deaf or Hard-of-Hearing User, AI Service (API).

### Related Use Case
None.

### Stakeholders
Deaf or Hard-of-Hearing User, Healthcare staff.

### Preconditions
A conversation has started. The healthcare staff has sent at least one message.

### Postconditions
The message is sent and displayed to the healthcare staff as Arabic text.

### Flow of Activities

| User | System |
|---|---|
| 1. The user receives the healthcare staff message in Deaf mode. | 1.1 The system sends all messages of the current conversation to the AI service.<br>1.2 The AI service generates one suggested response and returns it to the system.<br>1.3 The system displays the suggested response above the message field. |
| 2. The user selects the suggested response. | 2.1 The system places the selected response in the input field as editable Arabic text. |
| 3. The user edits the response if needed. | 3.1 The system displays the updated text in the input field. |
| 4. The user taps "Send". | 4.1 The system validates that the message is not empty.<br>4.2 The system saves the message in the current conversation.<br>4.3 The system sends the message to the healthcare staff.<br>4.4 The system displays the message as Arabic text to the healthcare staff. |

### Exception Condition
- **4.1** The message field is empty. The "Send" button stays disabled until a message is entered.

---

## Table 21: Compose Message via Speech Use Case Description

### Use Case Name
Compose Message via Speech

### Scenario
The healthcare staff speaks an Arabic message into the device microphone, and the system converts it to editable text and sends it to the Deaf user.

### Triggering Event
The healthcare staff wants to send a message by speaking.

### Brief Description
The healthcare staff speaks an Arabic message into the device microphone. The system converts the speech into editable Arabic text using the Speech-to-Text API and displays it in the input field. The healthcare staff reviews the text, edits it if needed, and sends it.

### Actors
Healthcare Staff, Speech-to-Text (API).

### Related Use Case
None.

### Stakeholders
Healthcare Staff, Deaf or Hard-of-Hearing User.

### Preconditions
The user has started a conversation, and it is active.

### Postconditions
The message is translated into an SSL avatar animation sequence and is displayed in the conversation as Arabic text.

### Flow of Activities

| User | System |
|---|---|
| The healthcare staff selects Staff mode and taps the microphone button. | 1.1 The system opens a streaming connection with the Speech-to-Text API and starts listening. |
| The healthcare staff speaks the message in Arabic. | 2.1 The system streams the audio to the Speech-to-Text API in real time.<br>2.2 The Speech-to-Text API processes the audio and returns the recognized Arabic text.<br>2.3 The system displays the recognized text in the input field while the healthcare staff is speaking. |
| The healthcare staff taps the microphone button again to stop speaking. | 3.1 The system closes the streaming connection with the Speech-to-Text API. |
| The healthcare staff edits the generated text if needed. | 4.1 The system updates the text in the input field. |
| The healthcare staff taps "Send". | 5.1 The system checks that the message is not empty.<br>5.2 The system saves the message in the current conversation.<br>5.3 The system translates the message into SSL by matching it with the stored phrases, or by reordering its words using simple SSL word-order rules, such as the SVO order, and fingerspelling words that are not in the dictionary.<br>5.4 The system displays the message as Arabic text in the conversation. |

### Exception Condition
- **1.1** Access to the microphone has not been allowed. The system asks the healthcare staff to allow it. If access is not allowed, the healthcare staff can type the message instead.
- **5.1** The message field is empty. The "Send" button stays disabled until a message is entered.

---

## Table 22: Type Message to Deaf User Use Case Description

### Use Case Name
Type Message to Deaf User

### Scenario
The healthcare staff manually types an Arabic message and sends it to the Deaf user.

### Triggering Event
The healthcare staff wants to type a message.

### Brief Description
The healthcare staff types an Arabic message using the device's keyboard to communicate with the Deaf user and sends it. The system translates it into an SSL avatar animation sequence, which is shown to the Deaf user in the View Message in SSL use case.

### Actors
Healthcare Staff.

### Related Use Case
None.

### Stakeholders
Healthcare Staff, Deaf or Hard-of-Hearing User.

### Preconditions
A conversation has been started by the Deaf user.

### Postconditions
The message is translated into an SSL avatar animation sequence and is displayed in the conversation as Arabic text.

### Flow of Activities

| User | System |
|---|---|
| The healthcare staff selects Staff mode. | 1.1 The system displays the message field. |
| The healthcare staff selects the text input field and types the Arabic message. | 2.1 The system displays the typed Arabic text in the input field. |
| The healthcare staff reviews the message and edits it if needed. | |
| The healthcare staff taps "Send". | 4.1 The system checks that the message is not empty.<br>4.2 The system saves the message in the current conversation.<br>4.3 The system translates the message into SSL by matching it with the stored phrases, or by reordering its words using simple SSL word-order rules, such as the SVO order, and fingerspelling words that are not in the dictionary.<br>4.4 The system displays the message as Arabic text in the conversation. |

### Exception Condition
- **4.1** The message field is empty. The "Send" button stays disabled until a message is entered.
