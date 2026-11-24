## 1.3 Solution
Banan "‫ "بَنان‬is a mobile application designed for hospitals. It supports two-way communication
between healthcare staff and Deaf or hard-of-hearing users. The application requires users to
create an account so that only the account owner can access the conversation messages, which
may contain medical information, and so that the paid AI services are protected from
unauthorized use. Each communication problem identified in this proposal is addressed by a
specific part of the proposed solution, as shown in Table 1.


                                  Table 1: Problems and Proposed Solutions


                      Problem                                          Proposed Solution

                                                        The healthcare staff can type or speak an Arabic
 Communication can be difficult when sign-language
                                                        message, and the application presents the
 support is not immediately available or when
                                                        corresponding SSL content through avatar
 healthcare staff are not familiar with Saudi Sign
                                                        animations without requiring the healthcare staff to
 Language (SSL) [4][7].
                                                        be fluent in sign language.

                                                        Banan uses a dedicated SSL dictionary that links
 Spoken Arabic cannot be accessed by Deaf users,
                                                        healthcare-specific Arabic words and phrases to their
 while written Arabic alone may not meet the
                                                        corresponding avatar animations. Fingerspelling is
 communication needs of users who rely mainly on
                                                        used when a word or phrase is not available in the
 SSL.
                                                        dictionary.

                                                        The user can respond through predefined quick-
 The Deaf user needs an accessible way to respond       phrase cards, typed Arabic text, or an AI-generated
 directly to the healthcare staff.                      response suggestion. The final response can be
                                                        displayed as Arabic text to the healthcare staff.

                                                        The healthcare staff can review and edit the Speech-
                                                        to-Text output before sending it. The Deaf user can
 Errors in speech recognition or in the AI-suggested    review and edit a typed message or the AI-suggested
 response may affect the communicated message.          response before sending it. Quick-phrase cards are
                                                        sent directly with one tap, since they contain short
                                                        fixed phrases.








Communication from the Healthcare Staff to the Deaf User

The healthcare staff can enter an Arabic message by either typing it or speaking into the
microphone. When the healthcare staff speaks, the application converts the spoken Arabic into
text using a Speech-to-Text component. The healthcare staff can then review and edit the
generated text before sending it. If the healthcare staff types the message, the text proceeds
directly to text processing after it is sent.

The Arabic text is then processed by the system through text normalization and tokenization or
segmentation. If the full message is stored as a phrase, its animation is retrieved directly.
Otherwise, the words are reordered using simple SSL word-order rules, as explained in the
Saudi Sign Language Dictionary section. Then, each word or phrase is searched for in Banan's
Saudi Sign Language Dictionary.

When a matching word or phrase is found, the application retrieves its corresponding avatar
animation. The matched animations are then played sequentially to present the complete message
to the Deaf user.

If a word or phrase is not available in the dictionary, the system uses fingerspelling animations
by displaying the corresponding sign for each Arabic letter in sequence. Fingerspelling is used
only for unmatched content.

Communication from the Deaf User to the healthcare staff

The Deaf or hard-of-hearing user can respond using predefined Arabic quick-phrase cards, namely "نعم"، "لا"، "أعد من فضلك"، "لم أفهم"، "أشعر بالألم" and "شكراً", by typing an Arabic message, or by using the AI-suggested response. Each time the healthcare staff sends a
message, AI assistance analyzes the messages from both sides of the current conversation to
suggest a context-relevant Arabic response, displayed above the input field. When the user
selects it, it is placed in the input field, where the user can review and edit it before sending, or
the user can ignore it. Quick-phrase cards are sent to the healthcare staff immediately when
tapped, without a review step.

Switching Between Deaf Mode and Staff Mode:

Banan runs on the Deaf user's phone, which is shared with the healthcare staff during the
conversation. The conversation screen has two modes. Deaf mode shows the avatar, the Arabic
text of the staff's message, the quick-phrase cards and the AI-suggested response. Staff mode
shows the Deaf user's messages as Arabic text and the input field with the microphone button.
Every conversation starts in Deaf mode. After that, each user taps their mode button when the
phone is handed to them. When the Deaf user opens Deaf mode after a new healthcare staff
message, the avatar animation of that message plays automatically. Each message is saved with
the sender type of the mode in which it was sent.






The communication process is:

Healthcare staff→ Deaf User

   •    Spoken Arabic → Speech-to-Text → Healthcare staff review and edit Arabic text.
   •    Typed Arabic → Arabic text.
   •    Arabic text → Text processing → Full message stored as phrase → Corresponding avatar
        animation.
   •    Full message not stored → Word reordering into SSL order (SVO) → Supported words
        or phrases → Banan’s Saudi Sign Language Dictionary.
   •    No matching word or phrase → Fingerspelling animations for the unmatched content.
   •    Sequential playback of the avatar animations and any required fingerspelling animations.

Deaf User → Healthcare Staff

Quick-phrase card → Sent directly → Arabic text display.
Typed Arabic text or selected AI-suggested response → User review and editing → Send→
Arabic text display.

Where AI Is Used
Banan is planned to use AI in the following components:

   1. Speech-to-Text: converts the healthcare staff’s spoken Arabic into editable text. Google
      Cloud Speech-to-Text is the planned service [27].
   2. AI-generated response suggestion: suggests one context-relevant Arabic response based
      on all messages of the current conversation. Google Gemini is the planned service [33],
      and OpenAI API is the alternative [32].
   3. AI motion capture: DeepMotion Animate 3D is used during content preparation to
      transfer the movements shown in the reference videos to the avatar [11].

The processing of Arabic text into SSL output is performed through a constrained NLP pipeline
consisting of text normalization, tokenization or segmentation, full phrase matching, word
reordering based on simple SSL rules, and lookup-based matching against the dictionary. The
system does not generate new signs during application use. It retrieves the stored avatar
animations linked to the dictionary entries and, when fingerspelling is needed, plays the stored
avatar animations for the individual Arabic letters.

The Saudi Sign Language Dictionary

Saudi Sign Language (SSL) is treated in this project as its own language, not a signed version of
Arabic. This is based on linguistic research showing that SSL has a grammar of its own, with a




basic SVO word order that differs from the typical Arabic sentence order (VSO) [35]. For this
reason, the project relies on a dedicated SSL dictionary instead of mapping Arabic words directly
onto signs.

Common healthcare phrases are stored as complete entries in correct SSL order. Other messages
are reordered using a small set of simple rules based on [35] and the SSHI reference videos [10],
and words that are not in the dictionary are fingerspelled.

Banan’s Saudi Sign Language Dictionary will be created by the team. Each supported Arabic
word or phrase will be linked to its corresponding avatar animation. The animations will be
created using DeepMotion Animate 3D [11] based on Saudi Sign Language reference videos
available through SSHI [10] or from verified recordings of certified interpreters. The reference
videos are used to prepare and review the animations, while Banan’s dictionary stores the
resulting avatar animations used by the application.

Avatar Animations

The avatar animations are not created as new signs. DeepMotion Animate 3D [11] is used to
convert the reference videos of signs into 3D motion data for the avatar. Blender [54] is then
used to correct the hand and finger movements where needed.

The team will visually compare each resulting avatar animation with its reference video before
adding it to Banan’s dictionary. The comparison will focus on the hand and finger positions, the
direction of movement, and the sequence of movements. If an animation does not sufficiently
match its reference video, it will be revised before being added to the dictionary.

This is the first validation step. In the second step, after the application is completed, a Deaf user
fluent in SSL will review the signs inside the working application. The signs will also be checked
again by the team during application testing.


During application use, the system retrieves and plays the stored avatar animations. If a word or
phrase does not have a matching animation in the dictionary, the system displays its Arabic
letters sequentially through fingerspelling animations.

To make the transitions between signs smoother during playback, every animation will start and
end in the same neutral pose, and each sign will be blended into the next for a short time.




Limitations




The application is intended to support common and routine interactions in hospitals. It is not
intended to replace professional sign-language interpreters, particularly for complex, emergency,
or highly sensitive medical communication.

In addition, Banan does not perform full grammatical translation from Arabic to SSL. Messages
that match stored phrases are shown in correct SSL order, while other messages are reordered
using a small set of simple rules. Furthermore, the avatar shows hand and body movements only,
without the facial expressions that SSL uses, which may not always feel natural to SSL users.
