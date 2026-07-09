# 📝 test case - Patient communication

## 🔗 Related documents
- 📷 Mockup (Default): [Patient Communication Default State](../mock-assets/patient-communications-screen/patient-communication-default-state.png)
- 📷 Mockup (Recording): [Patient Communication Voice Recording State](../mock-assets/patient-communications-screen/patient-communication-voice-recording-state.png)
- 🗂️ Usecase document: [Patient Communication](../usecases/patient-communication.md)
- 📊 Test data: [Synthetic Patient Data](testdata/patient-test-data.md)
- ◀️ Prior step: [Patient list view](patient-list-view-tc.md)
- ▶️ Next step: (to be added)

## 👥 User roles
- **Doctor**

## 📜 Workflow
| ID | Case | Expected Result | Actual Result | Status |
| :---- | :---- | :---- | :---- | :---- |
| 1. | Open the **Patient Communication** screen from the patient list or patient profile | The system displays the **Patient Communication** screen in its default state, showing the message history. The **Patients** icon in the bottom navigation bar remains visually highlighted. | | <input type="checkbox" id=""> |
| 2. | Verify the top bar display for an adult patient (e.g., patient **Amit Sharma**, ID 1) | The top bar displays the patient's name formatted as **Amit Sharma** and their primary phone number **+91 9876543210**. | | <input type="checkbox" id=""> |
| 3. | Verify the top bar display for a minor patient (e.g., patient **Rahul Verma**, ID 3) | The top bar displays the patient's name formatted as **Rahul Verma** and their emergency contact/guardian's phone number **+91 9812345678** (since the patient's age is less than 18). | | <input type="checkbox" id=""> |
| 4. | Review the message thread thread default structure | The system displays chat bubbles in chronological order, showing white bubbles for system notifications (sender **"Toothsome"**) and blue chat bubbles for internal doctor comments (showing the doctor's name above). | | <input type="checkbox" id=""> |
| 5. | Verify the timestamps on chat bubbles | Each chat bubble (both system notifications and doctor comments) displays an associated timestamp indicating when the message was sent. | | <input type="checkbox" id=""> |
| 6. | Verify the rendering of uploaded images in the chat feed | Uploaded images are displayed as thumbnail previews within the message/comment feed UI. | | <input type="checkbox" id=""> |
| 7. | Click on an uploaded image thumbnail preview | The system expands the image to a full-screen modal view. | | <input type="checkbox" id=""> |
| 8. | Click on the close button in the full-screen image view | The system closes the full-screen modal view and returns the user to the default screen state. | | <input type="checkbox" id=""> |
| 9. | Click on the text entry field at the bottom of the screen | The system focuses the input field, displays a blinking cursor, and opens the device keyboard. | | <input type="checkbox" id=""> |
| 10. | Click on the image icon next to the text entry field | The system opens the local device's file picker to upload an image from the phone gallery or PC drive. | | <input type="checkbox" id=""> |
| 11. | Try to select and upload an unsupported file format (e.g., a PDF document) | The system blocks the upload and displays the error message **"Unsupported file format"** below the media upload section. | | <input type="checkbox" id=""> |
| 12. | Try to select and upload an image file larger than 5MB | The system blocks the upload and displays the error message **"File size exceeds 5MB limit"** below the media upload section. | | <input type="checkbox" id=""> |
| 13. | Click the mic icon next to the text entry bar when the text field is empty | The system starts recording voice audio, displays a real-time waveform/recording status indicator, and transitions the screen to the **Voice Recording State**. | | <input type="checkbox" id=""> |
| 14. | Speak into the microphone and click the stop/send button | The system stops recording, saves the audio note, and adds it to the chat thread as an internal doctor comment/note with a timestamp. | | <input type="checkbox" id=""> |
| 15. | Keep recording voice audio beyond the 5-minute limit | The system automatically stops recording, blocks further audio capture, and displays the error message **"Recording exceeds maximum duration of 5 minutes"**. | | <input type="checkbox" id=""> |
| 16. | Click on the calendar icon in the top navigation bar | The system opens the appointment creation form as a bottom sheet. | | <input type="checkbox" id=""> |
| 17. | Click on the patient name in the top bar view | The system opens the patient's personal details form as a bottom sheet. | | <input type="checkbox" id=""> |
| 18. | Click on the call icon in the top bar view | The system copies the displayed phone number of the patient (or guardian if under 18) to the system clipboard and displays a temporary confirmation toast. | | <input type="checkbox" id=""> |
| 19. | Long-press an internal doctor comment (blue chat bubble) | The system displays a context menu containing options: **Edit**, **Delete**, and **Share**. | | <input type="checkbox" id=""> |
| 20. | Select **Share** from the long-press options on a doctor's comment | The system opens the native share panel to allow the doctor to share the note/comment details via external applications (e.g., WhatsApp). | | <input type="checkbox" id=""> |

## 🪗 Validations

1. **Type message**
   - Input type: Free text
   - Accepted characters: Alphanumeric characters, spaces, and punctuation/special characters
   - Character limits: Maximum 500 characters
   - Mandatory / Optional: Optional
   - UI Constraints / Edge cases: Submitting the message adds it to the message feed as an internal comment visible only to doctors.

2. **Upload Image**
   - Input type: Image file upload
   - Mandatory / Optional: Optional
   - Accepted characters: JPG, PNG, and WEBP formats
   - Character limits / File size limits: Maximum size 5MB
   - Error messages: **"Unsupported file format"** or **"File size exceeds 5MB limit"**
   - UI Constraints / Edge cases: Displayed as a thumbnail preview in the message feed UI. Clicking the thumbnail preview expands the image to a full-screen view.

3. **Voice Recording**
   - Input type: Audio recording
   - Mandatory / Optional: Optional
   - Character limits / Duration limits: Maximum duration 5 minutes
   - Error messages: **"Recording exceeds maximum duration of 5 minutes"**
   - UI Constraints / Edge cases: Real-time waveform/recording visualization state is shown while recording. Saving/sending creates an internal voice note comment with a timestamp.

4. Button States
   - **Mic**: Enabled when the text entry field is empty. Clicking it triggers voice recording.
   - **Send**: Enabled when text is typed in the entry field. Clicking it submits the comment.
   - **Image**: Always enabled on this screen.
   - **Calendar**: Always enabled in the top navigation bar.
   - **Patient Name**: Always enabled in the top bar.
   - **Call**: Always enabled in the top bar.
   - **Edit**: Displayed and enabled only on long-press of doctor's own comments.
   - **Delete**: Displayed and enabled only on long-press of doctor's own comments.
   - **Share**: Displayed and enabled only on long-press of doctor's own comments.

## 🔔 Notifications

1. **New Appointment Notification**
   - Trigger condition: A new appointment is created for the patient.
   - Target recipient: Patient (visible on the doctor's communication screen).
   - Notification text: Displays automated message text sent from the system indicating appointment creation.
   - Sender name: **"Toothsome"**
   - Color / UI: Displayed in a white chat bubble with a timestamp.

2. **24-Hour Reminder**
   - Trigger condition: 24 hours prior to the scheduled appointment start time.
   - Target recipient: Patient (visible on the doctor's communication screen).
   - Notification text: Displays automated appointment reminder text.
   - Sender name: **"Toothsome"**
   - Color / UI: Displayed in a white chat bubble with a timestamp.

3. **2-Hour Reminder**
   - Trigger condition: 2 hours prior to the scheduled appointment start time.
   - Target recipient: Patient (visible on the doctor's communication screen).
   - Notification text: Displays automated urgent appointment reminder text.
   - Sender name: **"Toothsome"**
   - Color / UI: Displayed in a white chat bubble with a timestamp.
