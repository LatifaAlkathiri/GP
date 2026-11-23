## 3.5.2 Detailed Use Case Description
                                Table 4: Create Account Use Case Description

Use case name        Create Account

Scenario             A user creates a new account in Banan.

Triggering event     The Deaf or hard-of-hearing user wants to create an account.


Brief Description    The user creates an account by entering (first name, last name, email, password).

Actors               Deaf or Hard-of-Hearing User.

Related use case     None.

Stakeholders         Deaf or Hard-of-Hearing User.

Preconditions        None

Postconditions       The new user account is created and saved, and the user is taken to main application page.

                                         User                                           System
                         1.   The user selects the "New Account "
                                                                      1.1 The system displays the registration
                              tab.
                                                                      page.
                         2.   The user enters first name, last
Flow of activities            name, email and password, confirms
                              the password
                                                                      3.1 The system validates the entered
                                                                      information.
                         3.   The user clicks the "Create
                                                                      3.2 The system creates and saves the new
                              Account" button.
                                                                      account.
                                                                      3.3 The system directs the user to the main
                                                                      application page.
                     3.1 A required field is empty. The system highlights the empty fields.
Exception
                     3.1 The email is already registered. The system displays an error message.
condition
                     3.1 The entered information is not valid. The system displays an error message.








                                     Table 5: Log in Use case description

Use case name    Log In

                 The Deaf or Hard-of-Hearing userwill provide his/her email and password to enter the
Scenario
                 system.

Triggering
                 The Deaf or hard-of-hearing user wants to access their account.
event


Brief            The Deaf or Hard-of-Hearing user logs in by entering their email address and password. The
Description      system validates the entered information and directs the user to the main application page.


Actors           Deaf or Hard-of-Hearing User.


Related use
                 Extended by Reset password.
case


Stakeholders     Deaf or Hard-of-Hearing User.




Preconditions    Deaf or Hard-of-Hearing user has an existing account.




Postconditions   The user is logged in and directed to the main application page.

                                      User                                           System

                 1. The user selects the "Log In" tab.
                                                                  1.1 The system displays the login page.

Flow of          2. The user enters their email address and
activities       password.

                                                                  3.1 The system validates the entered email
                                                                  address and password.
                 3. The user submits the login information.       3.2 The system logs the user in.
                                                                  3.3 The system directs the user to the main
                                                                  application page.

Exception        3.1 The email address or password is incorrect. The system displays an error message.
condition        3.1 One or more required fields are empty. The system highlights the empty fields.









                                   Table 6: Log Out Use Case Description

Use case name    Log Out

                 The User logs out from their account.
Scenario


Triggering
                 The Deaf or hard-of-hearing user wants to log out of their account.
event


Brief            The user selects the "Log Out " option. The system ends the current session and directs the user
Description      to the login page.


Actors           Deaf or Hard-of-Hearing User.


Related use
                 None
case


Stakeholders     Deaf or Hard-of-Hearing User.




Preconditions    The user must be logged in to their account.




Postconditions   The User is successfully logged out of the system and the log in page is displayed.

                                     User                                              System


                 1.The User selects the “My Account" page.        1.1 The system displays the account page.
Flow of
activities
                                                                  2.1The system ends the current user session.
                 2.The user selects "log out".                    2.2The system directs the user to the login
                                                                  page.



Exception
                 None
condition








                                Table 7:View Account Use Case Description

                 View Account
Use case name
                 The Deaf user views their account information.
Scenario

                 The user wants to see their account information.
Triggering
event

                 The user opens the "My Account" page and the system displays the user's name, email
Brief            and profile picture.
Description


Actors           Deaf or Hard-of-Hearing User.


Related use
                 Extended by Edit Account and Delete Account.
case


Stakeholders     Deaf or Hard-of-Hearing User.



Preconditions    The user must be logged in to their account.



                 The account information is displayed.
Postconditions

                                     User                                        System
Flow of
                                                                1.1 The system retrieves the user’s
activities
                                                                information.
                 1.The User selects the “My Account" page.
                                                                1.2 The system displays the name, email
                                                                and profile picture.

Exception
                 None.
condition








                               Table 8: Delete Account Use Case Description

Use case name    Delete Account

Scenario         The User deletes their account.


Triggering
                 The Deaf or hard-of-hearing user wants to delete their account.
event


Brief
                 The user selects "Delete Account " and confirms, and the system deletes the account.
Description


Actors           Deaf or Hard-of-Hearing User.


Related use
                 Extends View Account.
case


Stakeholders     Deaf or Hard-of-Hearing User.


                 The user must be logged in to their account.
Preconditions



Postconditions   The user's account is deleted, and the log in page is displayed.

                                      User                                             System


                                                                   1.1 The System displays a confirmation
                 1. The user selects the "Delete Account"
Flow of                                                            message.
                 option.
activities

                                                                   2.1 The System permanently deletes
                                                                   the account.
                 2. The user confirms the account deletion.
                                                                   2.2 The system directs the user to the log in
                                                                   page


Exception        2. The user taps "Cancel" instead of confirming. The system closes the confirmation message
condition        and the account is not deleted.









                                       Table 9: Edit Account Use Case

Use case name    Edit Account
                 The user edits previously entered information on the User
Scenario         profile.


Triggering       The user wants to make changes to their profile.
event


Brief
                 The user edits name, email, profile picture. After that, the system saves the changes.
Description


Actors           Deaf or Hard-of-Hearing User.

Related use
                 Extends View Account.
case

Stakeholders     Deaf or Hard-of-Hearing User.


Preconditions    The user must be logged in to their account.


Postconditions   The account information is updated.

                                      User                                             System


                 1. User selects the “Edit                          1.1 System shows the user’s name, email,
                 Information” button.                                   profile picture and enables editing.
Flow of
activities
                 2. User makes changes to
                 their profile information.

                                                                    3.1 System validates the new information
                 3. User confirms the adjustments.                  input.
                                                                    3.2 System saves the changes.
                                                                    3.3 System displays the updated account page.

                 3.1 The user’s new email already exists in the system. The system displays an error message.
Exception
                 3.1 The user’s new information field is not filled. The system highlights the empty fields.
condition
                 3.1 The entered information is not valid. The system displays an error message.








                              Table 10: Reset Password Use Case Description

Use case name    Reset Password

                 The user reset their forgotten password.
Scenario

Triggering
                 The Deaf or hard-of-hearing user wants to reset their password.
event

Brief            The user resets their password by entering their email and receiving a password reset link. Then
Description      the user sets a new password.

Actors           Deaf or Hard-of-Hearing User.

Related use
                 Extends Log In.
case

Stakeholders     Deaf or Hard-of-Hearing User.

                 The user must have an account.
Preconditions
                 The user is on the login page.

Postconditions   The new password is saved for the user's account.

                                      User                                            System

                 1. The user selects “Forgot                      1.1 The system displays the forgot password
                 Password?” button.                               page.

                                                                  2.1 The system sends a password reset link to
                 2. The user enters the registered email and      the email if it is registered.
                 taps "Send".                                     2.2 The system asks the user to check their
Flow of                                                           email.
activities                                                        3.1 The system checks that the link is valid.
                 3. The user opens the email and taps the         3.2 The system displays the new password
                 password reset link.                             page.


                                                                  4.1 The system validates the new password.
                 4. The user enters and confirms a new            4.2 The system updates the password.
                 password and taps "Save".                        4.3 The system directs the user to the login
                                                                  page.


                 3.1 The password reset link has expired or has already been used. The system displays an error
Exception        message.
condition        4.1 The new password is not valid or the two passwords do not match. The system displays an
                 error message.




                            Table 11: Start Conversation Use Case Description

Use case name    Start Conversation

Scenario         The Deaf user starts a conversation with a healthcare staff.
Triggering       The Deaf user wants to communicate with healthcare staff at the hospital.
event
Brief            The home page shows an introduction message for the healthcare staff. The Deaf user starts a
Description      conversation, and the system opens the conversation screen.
Actors           Deaf or Hard-of-Hearing User.
Related use
                 None.
case
Stakeholders     Deaf or Hard-of-Hearing User, healthcare staff.

Preconditions    The user must be logged in to their account.
                 A new conversation is started, and the conversation screen is displayed
Postconditions

                                      User                                             System


                                                                   1.1 The system displays an introduction
                 1.The user opens the main application page.       message that tells the healthcare staff the user
Flow of                                                            is Deaf or hard of hearing and will
activities                                                         communicate through Banan.


                 2. The user shows the screen to the healthcare    2.1 The system creates a new conversation.
                 staff and clicks "Start Conversation".            2.2 The system displays the conversation
                                                                   screen in deaf mode.



Exception
                 None.
condition








                             Table 12: End Conversation Use Case Description
Use case name    End Conversation

Scenario         The Deaf user ends the current conversation.
Triggering       The Deaf user wants to end the conversation with the healthcare staff.
event
                 The user ends the conversation. The system deletes the conversation messages and returns to
Brief
                 the home page.
Description

Actors           Deaf or Hard-of-Hearing User.
Related use
                 None.
case
Stakeholders     Deaf or Hard-of-Hearing User, Healthcare staff.

Preconditions    A conversation has been started.
                 The conversation is ended, its messages are deleted and the home page is displayed.
Postconditions

                                     User                                            System


                                                                   1.1 The system asks the user to confirm
Flow of          1. The user clicks "End Conversation".
                                                                   ending the conversation.
activities

                                                                   2.1 The system deletes all the messages.
                                                                   2.2 The system deletes the conversation.
                 2. The user confirms.
                                                                   2.3 The system displays the home page



Exception        2. The user taps "Cancel" instead of confirming. The system closes the confirmation message,
condition        the conversation remains active and no messages are deleted.








                      Table 13: Type Message to Healthcare Staff Use Case Description


Use case name    Type Message to Healthcare Staff.

Scenario         The Deaf or hard-of-hearing user types an Arabic message and sends it to the Healthcare staff.
Triggering
                 The Deaf or hard-of-hearing user wants to type an Arabic message.
event
Brief            The Deaf or hard-of-hearing user enters an Arabic message using the text input field, edits it if
Description      needed and sends it. The message appears to the healthcare staff as Arabic text.
Actors           Deaf or Hard-of-Hearing User.
Related use
                 None.
case
Stakeholders     Healthcare staff, Deaf or Hard-of-Hearing User.

Preconditions    A conversation has been started.

Postconditions   The message is sent and displayed to the healthcare staff as Arabic text.

                                      User                                             System


                                                                   1.1 The system displays the message field and
                 1.   The user selects the Deaf mode
                                                                   activates the text input.



                                                                   2.1 The system displays the entered Arabic
                 2.   The user types an Arabic message in the
                                                                   text.
                      message field
Flow of
activities


                 3.   The user edits the message if needed.


                                                                   4.1 The system checks that the message is not
                                                                   empty.
                                                                   4.2 The system saves the message in the
                 4.   The user clicks "Send".
                                                                   current conversation.
                                                                   4.3 The system sends the message.
                                                                   4.4 The system displays the message as
                                                                   Arabic text to the healthcare staff.

Exception
                 4.1 The message field is empty. The "Send" button stays disabled until a message is entered.
condition






                            Table 14: Select Quick Phrase Use Case Description

Use case name    Select Quick Phrase

Scenario         The Deaf or hard-of-hearing user selects predefined quick-phrase cards.


Triggering
                 The user wants to send using a quick-phrase card.
event


Brief            The system displays the available predefined quick-phrase cards, and the user selects one, and
Description      it is sent directly to the Healthcare staff.


Actors           Deaf or Hard-of-Hearing User.


Related use
                 None
case


Stakeholders     Deaf or Hard-of-Hearing User, Healthcare staff.



                 A conversation has started.
Preconditions




Postconditions   The phrase is sent and displayed to the Healthcare staff as an Arabic text.

                                     User                                            System

                     1. The user selects Deaf mode               1.1 The system displays predefined quick
                                                                 phrases.
Flow of
activities                                                       2.1 The system saves the phrase as a message
                                                                 in the current conversation.
                 2. The user taps one of the quick phrases       2.2 The system sends the phrase to the
                                                                 healthcare staff.
                                                                 2.3 The system displays the phrase as Arabic
                                                                 text to the healthcare staff.


Exception
                 None.
condition







                         Table 15: Send AI-Suggested Message Use Case Description

Use case name    Send AI-Suggested Message

                 The Deaf or hard-of-hearing user replies to the healthcare staff using the AI-suggested Arabic
Scenario
                 response.
Triggering       The user wants to reply using an AI-suggested response after the healthcare staff sends a
event            message.
                 After each healthcare staff message, the AI service generates one reply suggestion based on the
Brief
                 current conversation. The user selects it, it is placed in the reply field, and the user can edit it
Description
                 before sending it to the healthcare staff.

Actors           Deaf or Hard-of-Hearing User, AI Service (API).
Related use
                 None.
case
Stakeholders     Deaf or Hard-of-Hearing User, Healthcare staff.

Preconditions    A conversation has started. The healthcare staff has sent at least one message.


Postconditions   The message is sent and displayed to the healthcare staff as Arabic text.

                                     User                                              System

                                                                  1.1 The system sends all messages of the current
                                                                  conversation to the AI service
                 1. The user receives the healthcare staff        1.2 The AI service generates one suggested
                 message in Deaf mode.                            response and returns it to the system.
                                                                  1.3 The system displays the suggested response
                                                                  above the message field.

Flow of                                                           2.1 The system places the selected response in
                 2. The user selects a suggested response.
                                                                  the input field as editable Arabic text.
activities
                                                                  3.1 The system displays the updated text in the
                 3. The user edits the response if needed
                                                                  input field.
                                                                  4.1 The system validates that the message is not
                                                                  empty.
                                                                  4.2 The system saves the message in the current
                 4. The user clicks "Send".                       conversation.
                                                                  4.3 The system sends the message to the
                                                                  healthcare staff
                                                                  4.4 The system displays the message as Arabic
                                                                  text to the healthcare staff.

Exception        4.1 The message field is empty. The "Send" button stays disabled until a message is entered.
condition





                          Table 16: Compose Message via Speech Use Case Description

Use case name    Compose Message via Speech
                 The healthcare staff speaks an Arabic message into the device microphone, and the system
Scenario
                 converts it to editable text and sends it to the Deaf user.
Triggering
                 The healthcare staff wants to send a message by speaking.
event
                 The healthcare staff speaks an Arabic message into the device microphone. The system converts
Brief
                 the speech into editable Arabic text using the Speech-to-Text API and displays it in the input
Description
                 field. The healthcare staff reviews the text, edits it if needed, and sends it.
Actors           Healthcare Staff , Speech-to-Text (API).
Related use
                 None.
case
Stakeholders     Healthcare Staff, Deaf or Hard-of-Hearing User.

Preconditions    The Deaf user has started a conversation, and it is active.
                 The message is sent to be converted into SSL animations and is displayed in the conversation as
Postconditions
                 Arabic text.

                                         User                                                  System

                     1.     The healthcare staff selects Staff mode      1.1 The system opens a streaming connection with
                            and taps the microphone button.              the Speech-to-Text API and starts listening.
                                                                         2.1 The system streams the audio to the Speech-to-
                                                                         Text API in real time.
                     2.     The healthcare staff speaks the message in   2.2 The Speech-to-Text API processes the audio and
                            Arabic                                       returns the recognized Arabic text.
                                                                         2.3 The system displays the recognized text in the
                                                                         input field while the healthcare staff is speaking.
Flow of              3.     The healthcare staff taps the microphone     3.1 The system closes the streaming connection
activities                  button again to stop speaking.               with the Speech-to-Text API.

                     4.     The healthcare staff edits the generated
                                                                         4.1 The system updates the text in the input field.
                            text if needed.

                                                                         5.1 The system checks that the message is not
                                                                         empty.
                                                                         5.2 The system saves the message in the current
                                                                         conversation.
                     5.     The healthcare staff clicks "Send".
                                                                         5.3 The system sends the message to be converted
                                                                         into SSL animations.
                                                                         5.4 The system displays the message as Arabic text
                                                                         in the conversation.

                 1.1 Access to the microphone has not been allowed. The system asks the user to allow it. If
Exception
                 access is not allowed, the healthcare staff can type the message instead.
condition
                 5.1 The message field is empty. The "Send" button stays disabled until a message is entered.







                          Table 17: Type Message to Deaf User Use Case Description
Use case name    Type Message to Deaf User

Scenario         The healthcare staff manually types an Arabic message and sends it to the Deaf user.


Triggering
                 The healthcare staff wants to type a message.
event

                 The healthcare staff types an Arabic message using the device's keyboard to communicate with
Brief            the Deaf user and sends it.
Description      The system sends it to be converted into SSL animations, which are shown to the Deaf user in
                 the View Message in SSL use case.

Actors           Healthcare Staff.
Related use
                 None.
case
Stakeholders     Healthcare Staff, Deaf or Hard-of-Hearing User.

Preconditions    A conversation has been started by the Deaf user.

                 The message is sent to be converted into SSL animations and is displayed in the conversation as
Postconditions
                 Arabic text.

                                         User                                                 System


                     1.    The healthcare staff selects Staff Mode        1.1 The system displays the message field.



                     2.    The healthcare staff selects the text input    2.1 The system displays the typed Arabic text in
                           field and types the Arabic message             the input field.
Flow of
activities
                     3.    The healthcare staff reviews the message
                           and edits it if needed.
                                                                          4.1 The system checks that the message is not
                                                                          empty.
                                                                          4.2 The system saves the message in the current
                     4.    The healthcare staff clicks "Send".            conversation.
                                                                          4.3 The system sends the message to be converted
                                                                          into SSL animations.
                                                                          4.4 The system displays the message as Arabic
                                                                          text in the conversation.

Exception
                 4.1 The message field is empty. The "Send" button stays disabled until a message is entered.
condition






                           Table 18: View Message in SSL Use Case Description

Use case name    View Message in SSL

                 The Deaf or hard-of-hearing user views the healthcare staff 's message translated into SSL by
Scenario
                 the avatar.
Triggering
                 The healthcare staff sends a message.
event

Brief            The Deaf or hard-of-hearing user views the sequential playback of SSL avatar animations
Description      representing the Healthcare Staff's message.

Actors           Deaf or Hard-of-Hearing User.
Related use
                 None.
case
Stakeholders     Deaf or Hard-of-Hearing user, Healthcare Staff.

                 A conversation has been started.
Preconditions
                 The healthcare Staff has sent a message.
                 The user has viewed the healthcare staff 's message as SSL animation together with its Arabic
Postconditions
                 text.

                                      User                                              System
                                                                   1.1 The system automatically receives the
                                                                   healthcare staff’s Arabic message and starts the
                                                                   translation.
                                                                   1.2 The system analyzes the Arabic text, reorders
                                                                   the words using simple SSL word-order rules if the
                                                                   message is not a stored phrase, and maps the words
                                                                   and phrases to the Saudi Sign Language (SSL)
                     1.   The user switches to Deaf mode.
                                                                   dictionary.
Flow of                                                            1.3 The system generates the corresponding SSL
activities                                                         avatar animation sequence.
                                                                   1.4 The system displays the Arabic text of the
                                                                   message and plays the animations automatically in
                                                                   order, with a short blend between each two
                                                                   animations., blending each animation into the next.
                                                                   When fingerspelling is required, the system displays
                                                                   the Arabic-letter sign animations one after another.


                                                                   2.1 The system restarts the animation sequence
                     2.   The user selects "Replay" if needed.     from the first animation and plays it in order.



Exception
                 None.
condition







                      Table 19:View Message as Text Use Case Description

Use case name         View Message as Text
Scenario              The healthcare staff views the Deaf user's message as Arabic text.
Triggering event      The Deaf user sends a message to the healthcare staff.
                      After the Deaf user sends a typed message, a quick phrase or an AI-suggested
Brief Description     message, the healthcare staff selects Staff mode and reads the message as Arabic text,
                      together with the Deaf user's name and the time it was sent.
Actors                Healthcare Staff.
Related use case      None.
Stakeholders          Healthcare Staff, Deaf or Hard-of-Hearing User.
                      A conversation has been started by the Deaf user.
Preconditions
                      The Deaf user has sent at least one message.
Postconditions        The healthcare staff has viewed the Deaf user's message as Arabic text.
                                          User                                     System

                      1. The healthcare staff selects Staff       1.1 The system displays the conversation
                      mode.                                       screen in Staff mode.
Flow of activities
                                                                  1.2 The system displays the Deaf user's
                                                                  messages as Arabic text , with the user's
                                                                  name and the time each message was
                                                                  sent.

Exception condition   None.
