## **3.5.2 Non-Functional Requirements**

**[NFR-1] Usability**

- [NFR-1.1] The system shall provide a simple Arabic interface that a new user can learn to use within 5 minutes.
- [NFR-1.2] The system shall use clear icons alongside short Arabic labels on the main buttons and quick-phrase cards.

**[NFR-2] Performance**

- [NFR-2.1] The system shall load the main screen within 5 seconds on average.
- [NFR-2.2] The system shall start playing the SSL avatar animation within 5 seconds after the Deaf user opens Deaf mode, in at least 90% of attempts under a stable internet connection.
- [NFR-2.3] The system shall display the AI-suggested response within 10 seconds after the healthcare staff sends the message, in at least 90% of attempts under a stable internet connection.

**[NFR-3] Accuracy**

- [NFR-3.1] The system shall display only sign animations that are marked as validated after the team’s review against their reference video.
- [NFR-3.2] The system shall not send any typed, spoken or AI-suggested message before the user reviews and confirms it. Quick-phrase cards are excluded because their text is fixed and they are sent with one tap.

**[NFR-4] Security**

- [NFR-4.1] The system shall protect users' personal information from unauthorized access through authentication and encrypted connections (HTTPS).
- [NFR-4.2] The system shall allow conversation messages to be accessed only through the account of the Deaf user who started the conversation.
- [NFR-4.3] The system shall store the secret keys of the external services (Google Cloud Speech-to-Text and the AI Service) on the server only, not inside the mobile application.

**[NFR-5] Availability and Reliability**

- [NFR-5.1] The system shall be available 24/7, except during scheduled maintenance or outages of the external services it depends on.
- [NFR-5.2] The system shall display a clear error message when the internet connection is lost, without closing the application.

**[NFR-6] Compatibility**

- [NFR-6.1] The system shall run on iOS devices.
