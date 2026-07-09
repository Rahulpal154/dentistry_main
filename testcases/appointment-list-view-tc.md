# 📝 test case - Appointment list view

## 🔗 Related documents
- 📷 Mockup (Default List): [Patient Appointment List View](../mock-assets/appointments/appointment-list-view.png)
- 📷 Mockup (Day Wise): [Patient Appointment Day Wise View](../mock-assets/appointments/appointment-list-view-day.png)
- 📷 Mockup (Patient Card Click): [Patient Appointment Card Click Bottom Sheet](../mock-assets/appointments/appointment-list-view-patient-card-click.png)
- 🗂️ Usecase document: [Appointment List View](../usecases/appointment-list-view.md)
- 📊 Test data: [Synthetic Patient Data](testdata/patient-test-data.md)
- ◀️ Prior step: [Patient list view](patient-list-view-tc.md)
- ▶️ Next step: [Patient communication](patient-communication-tc.md)

## 👥 User roles
- **Doctor**

## 📜 Workflow
| ID | Case | Expected Result | Actual Result | Status |
| :---- | :---- | :---- | :---- | :---- |
| 1. | Click on the **Appointments** icon in the bottom navigation bar | The system navigates the user by default to the **Patient Appointments List View** in its default list view state. The **Appointments** icon in the bottom navigation bar is visually highlighted. | | <input type="checkbox" id=""> |
| 2. | Verify the appointment counts displayed at the top of the screen | The system displays the counts categorized under **Today** (number of scheduled appointments for the current day), **Upcoming** (number of appointments scheduled for dates after today), and **Done** (number of appointments completed on the current date). | | <input type="checkbox" id=""> |
| 3. | Scroll through the default list of patient cards | The system dynamically displays appointments for current, older, or future dates. By default, the current date's appointments are loaded first. | | <input type="checkbox" id=""> |
| 4. | Verify the information displayed on a patient card (e.g., patient **Priya Sharma**) | The card displays the patient's name (**Priya Sharma**), type of appointment (**Braces Adjustment**), scheduled time slot (**10:30 AM – 11:00 AM**), assigned doctor's name (**Surbhi Anand**), and the appointment status dropdown displaying `Upcoming`. | | <input type="checkbox" id=""> |
| 5. | Click on the status dropdown on a patient card | The system displays a dropdown list with the options: `upcoming`, `started`, `completed`, and `cancelled`. | | <input type="checkbox" id=""> |
| 6. | Select `started` from the status dropdown of an appointment | The system updates the appointment status and refreshes the card and the top counters accordingly. | | <input type="checkbox" id=""> |
| 7. | Change the status from `started` to `completed` for an appointment scheduled today | The system updates the status, changes the dropdown value to completed, and increments the **Done** counter at the top of the screen. | | <input type="checkbox" id=""> |
| 8. | Click on the **Day** toggle option in the view selector at the top | The system switches the screen layout to the **Day Wise Appointments View**. By default, the current date is selected. | | <input type="checkbox" id=""> |
| 9. | Verify the timeline rendering in the Day Wise view | The system displays appointments scheduled for only the selected day. The timeline automatically scrolls to align with the current system time, and a horizontal dotted line representing the current time is displayed. | | <input type="checkbox" id=""> |
| 10. | Click the date navigation arrows or select a different date from the date navigator | The system updates the timeline and displays appointments scheduled for the selected date. | | <input type="checkbox" id=""> |
| 11. | Scroll to view overlapping appointments in the timeline list view | If scheduled appointment times overlap for the same date/doctor, the patient cards display stacked on top of each other with a distinct visual layout offset. | | <input type="checkbox" id=""> |
| 12. | Click on the **List** toggle option in the view selector | The system switches the screen layout back to the **Default List View**. | | <input type="checkbox" id=""> |
| 13. | Click on the **+** (add) floating action button (FAB) | The system opens the **New Appointment Creation** form screen. | | <input type="checkbox" id=""> |
| 14. | Click on a patient's appointment card | The system opens the **Patient Details / Action** bottom sheet displaying the patient's name, appointment type, time slot, scheduled date, and assigned doctor's name at the top. | | <input type="checkbox" id=""> |
| 15. | Click on the **Reschedule** button in the bottom sheet | The system opens the **Appointment Form** in edit mode with all fields prefilled with the active appointment's details. | | <input type="checkbox" id=""> |
| 16. | Click on the **Cancel Appointment** button in the bottom sheet | The system opens a confirmation warning dialog showing the message: **"Once an appointment is cancelled, its status cannot be changed."** | | <input type="checkbox" id=""> |
| 17. | Click to confirm the cancellation in the warning dialog | The system sets the appointment status to `cancelled`, updates the list view, and refreshes the top counters. The warning dialog and the bottom sheet are closed. | | <input type="checkbox" id=""> |
| 18. | Try to click the status dropdown for a cancelled appointment | The system blocks further changes, keeping the dropdown disabled or rejecting interaction with the validation message **"Once an appointment is cancelled, its status cannot be changed."** | | <input type="checkbox" id=""> |
| 19. | Click on the **See patient record** option in the bottom sheet | The system navigates the doctor to the **Patient Communication** screen for the selected patient. | | <input type="checkbox" id=""> |

## 🪗 Validations

1. **Status**
   - Input type: Dropdown selection
   - Mandatory / Optional: Mandatory
   - Character limits / Values: Selectable values are `upcoming`, `started`, `completed`, and `cancelled`.
   - Error messages: **"Once an appointment is cancelled, its status cannot be changed."** (when attempting to modify a cancelled status)
   - UI Constraints / Edge cases: Once status is changed to `cancelled`, the status dropdown becomes disabled/read-only.

2. **Date Selector**
   - Input type: Date Navigator / Picker
   - Mandatory / Optional: Mandatory
   - UI Constraints / Edge cases: Allows switching dates dynamically to filter the appointments displayed on the timeline.

3. Button States
   - **+** (FAB): Enabled.
   - **List** (Toggle): Enabled.
   - **Day** (Toggle): Enabled.
   - **Appointments** (Bottom Nav): Active highlight indicates current screen.
   - **Reschedule**: Enabled in bottom sheet. Opens prefilled edit form.
   - **Cancel Appointment**: Enabled in bottom sheet. Opens cancellation confirmation dialog.
   - **See patient record**: Enabled in bottom sheet. Navigates to Patient Communication screen.
