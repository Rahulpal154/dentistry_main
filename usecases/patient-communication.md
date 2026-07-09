# 📝 Use case - Patient Communication

This use case describes the patient communication screen. The application does not support two-way communication; this screen displays system notifications sent to patients, as well as notes/comments about the patient written by a doctor. Doctor comments are internal only and are not sent to the patient (visible only to the doctor/dentists in the system).

## 🔗 Related Documents
- Mockup (Default): <img src="../mock-assets/patient-communications-screen/patient-communication-default-state.png" width=15 height=15 > Patient Communication Default State Mockup: [patient-communication-default-state.png](../mock-assets/patient-communications-screen/patient-communication-default-state.png)
- Mockup (Recording): <img src="../mock-assets/patient-communications-screen/patient-communication-voice-recording-state.png" width=15 height=15 > Patient Communication Voice Recording State Mockup: [patient-communication-voice-recording-state.png](../mock-assets/patient-communications-screen/patient-communication-voice-recording-state.png)
- 🗂️ Specification: [Specification Link](#)
- ◀️ Prior step: [Patient List View](./patient-list-view.md)
- ▶️ Next step: [Appointment List View](./appointment-list-view.md)
- ▶️ Next step: [Appointment Creation and Update](./appointment-create-edit.md)

## 👥 User roles
| Role | Description |
| :--- | :--- |
| **Doctor** | A registered doctor accessing the patient records system to view automated system notifications and write/manage internal notes and comments for a patient. |

## 📜 Workflow

### Step 1 — Patient Communication (Default State)
<img src="../mock-assets/patient-communications-screen/patient-communication-default-state.png" width=360 height=800>

| ID | Action | Result |
| :--- | :--- | :--- |
| 1.1 | Open the **Patient Communication** screen from the patient list or patient profile. | The system displays the **Patient Communication** screen in its default state, showing the message history. |
| 1.2 | View patient name and phone number on the top bar. | The system displays the patient's name and phone number. If the patient is under 18, it displays the emergency contact/guardian's phone number instead. |
| 1.3 | Review the message thread. | The system displays chat bubbles in chronological order, showing white bubbles for system notifications (sender **"Toothsome"**) and blue chat bubbles for internal doctor comments (showing the doctor's name above). Each bubble has an associated timestamp. |
| 1.4 | Click on the text field below the message list. | The system opens the keyboard to allow the user to type text messages. |
| 1.5 | Click on the image icon next to the text field. | The system opens the local device's file picker to upload an image from the phone gallery or PC drive. |
| 1.6 | Upload an image. | The system displays the uploaded image as a thumbnail preview in the message thread. |
| 1.7 | Click on an uploaded image thumbnail in the message thread. | The system expands the image to a full-screen view. |
| 1.8 | Click on the mic icon in the text entry bar. | The system starts recording audio and changes the screen to the **Voice Recording State**. |
| 1.9 | Click on the calendar icon in the top navigation bar. | The system navigates the user to the **New Appointment** screen (refer to [Appointment Creation and Update](./appointment-create-edit.md)). |
| 1.10 | Click on the patient name in the top bar view. | The system opens the patient's personal details from the bottom sheet. |
| 1.11 | Click on the call icon in the top bar view. | The system copies the displayed phone number of the patient (or guardian if under 18) to the system clipboard. |
| 1.12 | Long-press a doctor comment (blue chat bubble). | The system displays a context menu with **Edit**, **Delete**, and **Share** options. |
| 1.13 | Select **Share** from the long-press options on a doctor comment. | The system opens the native share panel to allow the doctor to share the note/comment details via external apps (e.g., WhatsApp). |

### Step 2 — Voice Recording State
<img src="../mock-assets/patient-communications-screen/patient-communication-voice-recording-state.png" width=360 height=800>

| ID | Action | Result |
| :--- | :--- | :--- |
| 2.1 | Speak into the microphone. | The system records the voice audio and displays the active waveform/recording indicator. |
| 2.2 | Click on the stop/send button. | The system stops recording, saves the audio note, and adds it to the chat thread as an internal doctor comment/note with a timestamp. |

## 🪗 Validations

### Field Specifications
| Field Group | Field | Mandatory | Type | Rules | Error Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Message Entry | **Type message** | No | Free text | Maximum 500 characters. | N/A |
| Media Upload | **Upload Image** | No | Image File | Supported formats: JPG, PNG, WEBP. Maximum size 5MB. | **"Unsupported file format"** or **"File size exceeds 5MB limit"** |
| Voice Input | **Voice Recording** | No | Audio | Maximum duration 5 minutes. | **"Recording exceeds maximum duration of 5 minutes"** |

### Button States
| Button | State | Condition |
| :--- | :--- | :--- |
| **Mic** | Enabled | Displayed when the text entry field is empty. Clicking it triggers voice recording. |
| **Send** | Enabled | Displayed when text is typed in the entry field. Clicking it submits the comment. |
| **Image** | Enabled | Always enabled on this screen. |
| **Image Thumbnail** | Enabled | Clicking it opens the image in a full-screen view. |
| **Calendar** | Enabled | Always enabled in the top navigation bar. |
| **Patient Name** | Enabled | Always enabled in the top bar. |
| **Call** | Enabled | Always enabled in the top bar. |
| **Edit** | Enabled | Displayed only on long-press of doctor's own comments. |
| **Delete** | Enabled | Displayed only on long-press of doctor's own comments. |
| **Share** | Enabled | Displayed only on long-press of doctor's own comments. |

## 💡 Status Logic
| Name | Condition |
| :--- | :--- |
| **Guardian Phone Number Display** | If patient's age is less than 18 (minor), the top bar phone number field displays the **Emergency contact/guardian's phone number**. Otherwise, it displays the patient's primary **Phone number**. |
| **System Message: New Appointment** | Sent automatically to the patient whenever a new appointment is created. |
| **System Message: 24hr Reminder** | Sent automatically to the patient 24 hours before the scheduled appointment start time. |
| **System Message: 2hr Reminder** | Sent automatically to the patient 2 hours before the scheduled appointment start time. |
| **Sender Identification** | Displays **"Toothsome"** above white system bubbles, and the specific doctor's name above blue comments. |

## ⚠️ Special Rules
1. **System Notifications**:
   - Sent from the system to the patient and displayed in white chat bubbles.
   - Sender name is shown as **"Toothsome"**, styled similarly to WhatsApp threads.
2. **Doctor Comments (Internal Notes)**:
   - Entered by a doctor as internal notes and displayed in blue chat bubbles. These comments are only visible to doctors in the system and are not sent to the patient.
   - The dentist's name is displayed above the comment bubble to enable multi-doctor practices to track all dentists' comments and notes in one place.
3. **Chat Bubble Options**:
   - Long-pressing a doctor's comment bubble displays a context menu containing options: **Edit**, **Delete**, and **Share**.
   - Clicking **Share** allows the doctor to send message details to third-party applications (e.g., WhatsApp).
4. **Time Association**:
   - Each chat bubble (both system notifications and doctor comments) must display an associated timestamp when the message was sent.
5. **Uploaded Images**:
   - Uploaded images must be displayed in a preview state (thumbnail preview) within the message/comment feed UI.
   - Clicking on an image thumbnail preview must expand the image to a full-screen view. The full-screen view must include a close action to return to the default screen state.
