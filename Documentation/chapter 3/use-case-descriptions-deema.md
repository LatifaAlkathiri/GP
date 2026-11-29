# Detailed Use Case Descriptions

## Table 8: Create Account Use Case Description

| | |
|---|---|
| **Use case name** | Create Account |
| **Scenario** | The Deaf or hard-of-hearing user creates a new account in Banan. |
| **Triggering event** | The Deaf or hard-of-hearing user wants to create an account. |
| **Brief Description** | The Deaf or hard-of-hearing user creates an account by entering their first name, last name, email and password. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | None. |
| **Stakeholders** | Deaf or Hard-of-Hearing User. |
| **Preconditions** | None. |
| **Postconditions** | The new user account is created and saved, and the user is taken to the home page. |

**Flow of activities**

| User | System |
|---|---|
| 1. The user selects the "New Account " tab. | 1.1 The system displays the registration page. |
| 2. The user enters first name, last name, email and password, confirms the password |  |
| 3. The user taps the "Create Account" button. | 3.1 The system validates the entered information.<br>3.2 The system creates and saves the new account.<br>3.3 The system directs the user to the home page. |

**Exception condition**

- 3.1 A required field is empty. The system highlights the empty fields.
- 3.1 The email is already registered. The system displays an error message.
- 3.1 The entered information is not valid. The system displays an error message.

---

## Table 9: Log In Use Case Description

| | |
|---|---|
| **Use case name** | Log In |
| **Scenario** | The Deaf or hard-of-hearing user provides their email and password to enter the system. |
| **Triggering event** | The Deaf or hard-of-hearing user wants to access their account. |
| **Brief Description** | The Deaf or hard-of-hearing user logs in by entering their email address and password. The system validates the entered information and directs the user to the home page. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | Extended by Reset Password. |
| **Stakeholders** | Deaf or Hard-of-Hearing User. |
| **Preconditions** | The Deaf or hard-of-hearing user has an existing account. |
| **Postconditions** | The user is logged in and directed to the home page. |

**Flow of activities**

| User | System |
|---|---|
| 1. The user selects the "Log In" tab. | 1.1 The system displays the login page. |
| 2. The user enters their email address and password. |  |
| 3. The user submits the login information. | 3.1 The system validates the entered email address and password.<br>3.2 The system logs the user in.<br>3.3 The system directs the user to the home page. |

**Exception condition**

- 3.1 The email address or password is incorrect. The system displays an error message.
- 3.1 One or more required fields are empty. The system highlights the empty fields.

---

## Table 10: Log Out Use Case Description

| | |
|---|---|
| **Use case name** | Log Out |
| **Scenario** | The Deaf or hard-of-hearing user logs out from their account. |
| **Triggering event** | The Deaf or hard-of-hearing user wants to log out of their account. |
| **Brief Description** | The Deaf or hard-of-hearing user selects the "Log Out " option. The system ends the current session and directs the user to the login page. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | None |
| **Stakeholders** | Deaf or Hard-of-Hearing User. |
| **Preconditions** | The user must be logged in to their account. |
| **Postconditions** | The User is successfully logged out of the system and the log in page is displayed. |

**Flow of activities**

| User | System |
|---|---|
| 1.The User selects the “My Account" page. | 1.1 The system displays the account page. |
| 2.The user selects "log out". | 2.1The system ends the current user session.<br>2.2The system directs the user to the login page. |

**Exception condition**

- None

---

## Table 11: View Account Use Case Description

| | |
|---|---|
| **Use case name** | View Account |
| **Scenario** | The Deaf or hard-of-hearing user views their account information. |
| **Triggering event** | The Deaf or hard-of-hearing user wants to see their account information. |
| **Brief Description** | The Deaf or hard-of-hearing user opens the "My Account" page and the system displays the user's name, email and profile picture. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | Extended by Edit Account and Delete Account. |
| **Stakeholders** | Deaf or Hard-of-Hearing User. |
| **Preconditions** | The user must be logged in to their account. |
| **Postconditions** | The account information is displayed. |

**Flow of activities**

| User | System |
|---|---|
| 1.The User selects the “My Account" page. | 1.1 The system retrieves the user’s information.<br>1.2 The system displays the name, email and profile picture. |

**Exception condition**

- None.

---

## Table 12: Delete Account Use Case Description

| | |
|---|---|
| **Use case name** | Delete Account |
| **Scenario** | The Deaf or hard-of-hearing user deletes their account. |
| **Triggering event** | The Deaf or hard-of-hearing user wants to delete their account. |
| **Brief Description** | The Deaf or hard-of-hearing user selects "Delete Account " and confirms, and the system deletes the account. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | Extends View Account. |
| **Stakeholders** | Deaf or Hard-of-Hearing User. |
| **Preconditions** | The user must be logged in to their account. |
| **Postconditions** | The user's account is deleted, and the log in page is displayed. |

**Flow of activities**

| User | System |
|---|---|
| 1. The user selects the "Delete Account" option. | 1.1 The System displays a confirmation message. |
| 2. The user confirms the account deletion. | 2.1 The System permanently deletes the account.<br>2.2 The system directs the user to the log in page |

**Exception condition**

- 2. The user taps "Cancel" instead of confirming. The system closes the confirmation message and the account is not deleted.

---

## Table 13: Edit Account Use Case Description

| | |
|---|---|
| **Use case name** | Edit Account |
| **Scenario** | The Deaf or hard-of-hearing user edits previously entered information on the User profile. |
| **Triggering event** | The Deaf or hard-of-hearing user wants to make changes to their profile. |
| **Brief Description** | The Deaf or hard-of-hearing user edits name, email, profile picture. After that, the system saves the changes. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | Extends View Account. |
| **Stakeholders** | Deaf or Hard-of-Hearing User. |
| **Preconditions** | The user must be logged in to their account. |
| **Postconditions** | The account information is updated. |

**Flow of activities**

| User | System |
|---|---|
| 1. User selects the “Edit Information” button. | 1.1 System shows the user’s name, email, profile picture and enables editing. |
| 2. User makes changes to their profile information. |  |
| 3. User confirms the adjustments. | 3.1 System validates the new information input.<br>3.2 System saves the changes.<br>3.3 System displays the updated account page. |

**Exception condition**

- 3.1 The user’s new email already exists in the system. The system displays an error message.
- 3.1 The user’s new information field is not filled. The system highlights the empty fields.
- 3.1 The entered information is not valid. The system displays an error message.

---

## Table 14: Reset Password Use Case Description

| | |
|---|---|
| **Use case name** | Reset Password |
| **Scenario** | The Deaf or hard-of-hearing user resets their forgotten password. |
| **Triggering event** | The Deaf or hard-of-hearing user wants to reset their password. |
| **Brief Description** | The Deaf or hard-of-hearing user resets their password by entering their email and receiving a password reset link from Firebase. The user then sets a new password on the Firebase reset page. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | Extends Log In. |
| **Stakeholders** | Deaf or Hard-of-Hearing User. |
| **Preconditions** | The user must have an account.<br>The user is on the login page. |
| **Postconditions** | The new password is saved for the user's account. |

**Flow of activities**

| User | System |
|---|---|
| 1. The user selects the “Forgot Password?” button. | 1.1 The system displays the forgot password page. |
| 2. The user enters the registered email and taps "Send". | 2.1 The system sends a password reset link to the email if it is registered.<br>2.2 The system asks the user to check their email. |
| 3. The user opens the email and taps the password reset link. | 3.1 Firebase checks that the link is valid and opens the password reset page in the browser. |
| 4. The user enters a new password and taps "Save". | 4.1 Firebase validates and updates the password.<br>4.2 Firebase displays a message that the password has been changed. |
| 5. The user returns to the application. | 5.1 The system displays the login page. |

**Exception condition**

- 2.1 The email format is not valid. The system displays an error message.
- 3.1 The password reset link has expired or has already been used. Firebase displays an error message, and the user can request a new link.
- 4.1 The new password is not valid. Firebase displays an error message.

---

## Table 15: Start Conversation Use Case Description

| | |
|---|---|
| **Use case name** | Start Conversation |
| **Scenario** | The Deaf user starts a conversation with a healthcare staff. |
| **Triggering event** | The Deaf user wants to communicate with healthcare staff at the hospital. |
| **Brief Description** | The home page shows an introduction message for the healthcare staff. The Deaf user starts a conversation, and the system opens the conversation screen. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | None. |
| **Stakeholders** | Deaf or Hard-of-Hearing User, healthcare staff. |
| **Preconditions** | The user must be logged in to their account. |
| **Postconditions** | A new conversation is started, and the conversation screen is displayed in Deaf mode. |

**Flow of activities**

| User | System |
|---|---|
| 1.The user opens the main application page. | 1.1 The system displays an introduction message that tells the healthcare staff the user is Deaf or hard of hearing and will communicate through Banan. |
| 2. The user shows the screen to the healthcare staff and taps "Start Conversation". | 2.1 The system creates a new conversation.<br>2.2 The system displays the conversation screen in deaf mode. |

**Exception condition**

- None.

---

## Table 16: End Conversation Use Case Description

| | |
|---|---|
| **Use case name** | End Conversation |
| **Scenario** | The Deaf user ends the current conversation. |
| **Triggering event** | The Deaf user wants to end the conversation with the healthcare staff. |
| **Brief Description** | The Deaf or hard-of-hearing user ends the conversation. The system deletes the conversation messages and returns to the home page. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | None. |
| **Stakeholders** | Deaf or Hard-of-Hearing User, Healthcare staff. |
| **Preconditions** | A conversation has been started. |
| **Postconditions** | The conversation is ended, its messages are deleted and the home page is displayed. |

**Flow of activities**

| User | System |
|---|---|
| 1. The user taps "End Conversation". | 1.1 The system asks the user to confirm ending the conversation. |
| 2. The user confirms. | 2.1 The system deletes all the messages.<br>2.2 The system deletes the conversation.<br>2.3 The system displays the home page |

**Exception condition**

- 2. The user taps "Cancel" instead of confirming. The system closes the confirmation message, the conversation remains active and no messages are deleted.

---

## Table 17: Type Message to Healthcare Staff Use Case Description

| | |
|---|---|
| **Use case name** | Type Message to Healthcare Staff |
| **Scenario** | The Deaf or hard-of-hearing user types an Arabic message and sends it to the Healthcare staff. |
| **Triggering event** | The Deaf or hard-of-hearing user wants to type an Arabic message. |
| **Brief Description** | The Deaf or hard-of-hearing user enters an Arabic message using the text input field, edits it if needed and sends it. The message appears to the healthcare staff as Arabic text. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | None. |
| **Stakeholders** | Healthcare staff, Deaf or Hard-of-Hearing User. |
| **Preconditions** | A conversation has been started. |
| **Postconditions** | The message is sent and displayed to the healthcare staff as Arabic text. |

**Flow of activities**

| User | System |
|---|---|
| 1. The user selects the Deaf mode. | 1.1 The system displays the message field and activates the text input. |
| 2. The user types an Arabic message in the message field | 2.1 The system displays the entered Arabic text. |
| 3. The user edits the message if needed. |  |
| 4. The user taps "Send". | 4.1 The system checks that the message is not empty.<br>4.2 The system saves the message in the current conversation.<br>4.3 The system sends the message.<br>4.4 The system displays the message as Arabic text to the healthcare staff. |

**Exception condition**

- 4.1 The message field is empty. The "Send" button stays disabled until a message is entered.

---

## Table 18: Select Quick Phrase Use Case Description

| | |
|---|---|
| **Use case name** | Select Quick Phrase |
| **Scenario** | The Deaf or hard-of-hearing user selects a predefined quick-phrase card. |
| **Triggering event** | The Deaf or hard-of-hearing user wants to send a message using a quick-phrase card. |
| **Brief Description** | The system displays the available predefined quick-phrase cards, and the user selects one, and it is sent directly to the healthcare staff. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | None. |
| **Stakeholders** | Deaf or Hard-of-Hearing User, Healthcare staff. |
| **Preconditions** | A conversation has started. |
| **Postconditions** | The phrase is sent and displayed to the healthcare staff as Arabic text. |

**Flow of activities**

| User | System |
|---|---|
| 1. The user selects Deaf mode. | 1.1 The system displays predefined quick phrases. |
| 2. The user taps one of the quick phrases. | 2.1 The system saves the phrase as a message in the current conversation.<br>2.2 The system sends the phrase to the healthcare staff.<br>2.3 The system displays the phrase as Arabic text to the healthcare staff. |

**Exception condition**

- None.

---

## Table 19: Send AI-Suggested Message Use Case Description

| | |
|---|---|
| **Use case name** | Send AI-Suggested Message |
| **Scenario** | The Deaf or hard-of-hearing user replies to the healthcare staff using the AI-suggested Arabic response. |
| **Triggering event** | The Deaf or hard-of-hearing user wants to reply using an AI-suggested response after the healthcare staff sends a message. |
| **Brief Description** | After each healthcare staff message, the AI service generates one reply suggestion based on the current conversation. The user selects it, it is placed in the reply field, and the user can edit it before sending it to the healthcare staff. |
| **Actors** | Deaf or Hard-of-Hearing User, AI Service (API). |
| **Related use case** | None. |
| **Stakeholders** | Deaf or Hard-of-Hearing User, Healthcare staff. |
| **Preconditions** | A conversation has started.<br>The healthcare staff has sent at least one message. |
| **Postconditions** | The message is sent and displayed to the healthcare staff as Arabic text. |

**Flow of activities**

| User | System |
|---|---|
| 1. The user receives the healthcare staff message in Deaf mode. | 1.1 The system sends all messages of the current conversation to the AI service<br>1.2 The AI service generates one suggested response and returns it to the system.<br>1.3 The system displays the suggested response above the message field. |
| 2. The user selects the suggested response. | 2.1 The system places the selected response in the input field as editable Arabic text. |
| 3. The user edits the response if needed | 3.1 The system displays the updated text in the input field. |
| 4. The user taps "Send". | 4.1 The system validates that the message is not empty.<br>4.2 The system saves the message in the current conversation.<br>4.3 The system sends the message to the healthcare staff<br>4.4 The system displays the message as Arabic text to the healthcare staff. |

**Exception condition**

- 4.1 The message field is empty. The "Send" button stays disabled until a message is entered.

---

## Table 20: Compose Message via Speech Use Case Description

| | |
|---|---|
| **Use case name** | Compose Message via Speech |
| **Scenario** | The healthcare staff speaks an Arabic message into the device microphone, and the system converts it to editable text and sends it to the Deaf user. |
| **Triggering event** | The healthcare staff wants to send a message by speaking. |
| **Brief Description** | The healthcare staff speaks an Arabic message into the device microphone. The system converts the speech into editable Arabic text using the Speech-to-Text API and displays it in the input field. The healthcare staff reviews the text, edits it if needed, and sends it. |
| **Actors** | Healthcare Staff, Speech-to-Text (API). |
| **Related use case** | None. |
| **Stakeholders** | Healthcare Staff, Deaf or Hard-of-Hearing User. |
| **Preconditions** | The Deaf user has started a conversation, and it is active. |
| **Postconditions** | The message is translated into an SSL avatar animation sequence and is displayed in the conversation as Arabic text. |

**Flow of activities**

| User | System |
|---|---|
| 1. The healthcare staff selects Staff mode and taps the microphone button. | 1.1 The system opens a streaming connection with the Speech-to-Text API and starts listening. |
| 2. The healthcare staff speaks the message in Arabic. | 2.1 The system streams the audio to the Speech-to-Text API in real time.<br>2.2 The Speech-to-Text API processes the audio and returns the recognized Arabic text.<br>2.3 The system displays the recognized text in the input field while the healthcare staff is speaking. |
| 3. The healthcare staff taps the microphone button again to stop speaking. | 3.1 The system closes the streaming connection with the Speech-to-Text API. |
| 4. The healthcare staff edits the generated text if needed. | 4.1 The system updates the text in the input field. |
| 5. The healthcare staff taps "Send". | 5.1 The system checks that the message is not empty.<br>5.2 The system saves the message in the current conversation.<br>5.3 The system translates the message into SSL by matching it with the stored phrases, or by reordering its words using simple SSL word-order rules, such as the SVO order, and fingerspelling words that are not in the dictionary.<br>5.4 The system displays the message as Arabic text in the conversation. |

**Exception condition**

- 1.1 Access to the microphone has not been allowed. The system asks the healthcare staff to allow it. If access is not allowed, the healthcare staff can type the message instead.
- 5.1 The message field is empty. The "Send" button stays disabled until a message is entered.

---

## Table 21: Type Message to Deaf User Use Case Description

| | |
|---|---|
| **Use case name** | Type Message to Deaf User |
| **Scenario** | The healthcare staff manually types an Arabic message and sends it to the Deaf user. |
| **Triggering event** | The healthcare staff wants to type a message. |
| **Brief Description** | The healthcare staff types an Arabic message using the device's keyboard to communicate with the Deaf user and sends it. The system translates it into an SSL avatar animation sequence, which is shown to the Deaf user in the View Message in SSL use case. |
| **Actors** | Healthcare Staff. |
| **Related use case** | None. |
| **Stakeholders** | Healthcare Staff, Deaf or Hard-of-Hearing User. |
| **Preconditions** | A conversation has been started by the Deaf user. |
| **Postconditions** | The message is translated into an SSL avatar animation sequence and is displayed in the conversation as Arabic text. |

**Flow of activities**

| User | System |
|---|---|
| 1. The healthcare staff selects Staff mode. | 1.1 The system displays the message field. |
| 2. The healthcare staff selects the text input field and types the Arabic message. | 2.1 The system displays the typed Arabic text in the input field. |
| 3. The healthcare staff reviews the message and edits it if needed. |  |
| 4. The healthcare staff taps "Send". | 4.1 The system checks that the message is not empty.<br>4.2 The system saves the message in the current conversation.<br>4.3 The system translates the message into SSL by matching it with the stored phrases, or by reordering its words using simple SSL word-order rules, such as the SVO order, and fingerspelling words that are not in the dictionary.<br>4.4 The system displays the message as Arabic text in the conversation. |

**Exception condition**

- 4.1 The message field is empty. The "Send" button stays disabled until a message is entered.

---

## Table 22: View Message in SSL Use Case Description

| | |
|---|---|
| **Use case name** | View Message in SSL |
| **Scenario** | The Deaf or hard-of-hearing user views the healthcare staff's message translated into SSL by the avatar. |
| **Triggering event** | The healthcare staff sends a message. |
| **Brief Description** | The Deaf or hard-of-hearing user views the sequential playback of SSL avatar animations representing the healthcare staff's message. |
| **Actors** | Deaf or Hard-of-Hearing User. |
| **Related use case** | None. |
| **Stakeholders** | Deaf or Hard-of-Hearing User, Healthcare Staff. |
| **Preconditions** | A conversation has been started.<br>The healthcare staff has sent a message, and it has been translated into an SSL avatar animation sequence. |
| **Postconditions** | The user has viewed the healthcare staff's message as SSL animations together with its Arabic text. |

**Flow of activities**

| User | System |
|---|---|
| 1. The user switches to Deaf mode. | 1.1 The system retrieves the SSL avatar animation sequence of the healthcare staff's message.<br>1.2 The system displays the Arabic text of the message and plays the sign and fingerspelling animations automatically in order, blending each animation into the next. |
| 2. The user selects "Replay" if needed. | 2.1 The system restarts the animation sequence from the first animation and plays it in order. |

**Exception condition**

- None.

---

## Table 23: View Message as Text Use Case Description

| | |
|---|---|
| **Use case name** | View Message as Text |
| **Scenario** | The healthcare staff views the Deaf user's message as Arabic text. |
| **Triggering event** | The Deaf user sends a message to the healthcare staff. |
| **Brief Description** | After the Deaf user sends a typed message, a quick phrase or an AI-suggested message, the healthcare staff selects Staff mode and reads the message as Arabic text, together with the Deaf user's name and the time it was sent. |
| **Actors** | Healthcare Staff. |
| **Related use case** | None. |
| **Stakeholders** | Healthcare Staff, Deaf or Hard-of-Hearing User. |
| **Preconditions** | A conversation has been started by the Deaf user.<br>The Deaf user has sent at least one message. |
| **Postconditions** | The healthcare staff has viewed the Deaf user's message as Arabic text. |

**Flow of activities**

| User | System |
|---|---|
| 1. The healthcare staff selects Staff mode. | 1.1 The system displays the conversation screen in Staff mode.<br>1.2 The system displays the Deaf user's messages as Arabic text, with the user's name and the time each message was sent. |

**Exception condition**

- None.
