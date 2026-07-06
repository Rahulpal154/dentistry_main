# 📝 test case - Appointment creation and update

## 🔗 Related documents
- 📷 Mockup (New Appointment): [Create New Appointment Mockup](../mock-assets/appointment-create-edit/create-new-appointment.png)
- 📷 Mockup (Edit Appointment): [Edit Existing Appointment Mockup](../mock-assets/appointment-create-edit/edit-existing-appointment.png)
- 🗂️ Usecase document: [Appointment Creation and Update](../usecases/appointment-create-edit.md)
- 📊 Test data: [Synthetic Patient Data](testdata/patient-test-data.md)
- ◀️ Prior step: [Appointment list view](appointment-list-view-tc.md)
- ▶️ Next step: (to be added)

## 👥 User roles
- **Doctor**

## 📜 Workflow
| ID | Case | Expected Result | Actual Result | Status |
| :---- | :---- | :---- | :---- | :---- |
| 1. | Navigate to the appointment creation screen from the **Patient Communication** screen | The system opens the **New Appointment** form screen. The **Doctor** field is prefilled with the logged-in doctor's name, and the **Patient** field is prefilled with the active patient's name and phone number. | | <input type="checkbox" id=""> |
| 2. | Navigate to the appointment creation screen from the **Appointment List View** using the **+** (add) FAB icon | The system opens the **New Appointment** form screen. The **Doctor** field is prefilled with the logged-in doctor's name, and the **Patient** field remains blank. | | <input type="checkbox" id=""> |
| 3. | Open the **Doctor** dropdown list on the creation screen | The dropdown displays all doctors linked to the clinic of the logged-in user. | | <input type="checkbox" id=""> |
| 4. | Select a doctor from the **Doctor** dropdown list | The field displays the selected doctor's name. | | <input type="checkbox" id=""> |
| 5. | Open the **Procedure** dropdown list | The dropdown displays a predefined list of configured procedures from Settings. | | <input type="checkbox" id=""> |
| 6. | Select a procedure from the **Procedure** dropdown list | The field displays the selected procedure. | | <input type="checkbox" id=""> |
| 7. | Search and select a patient in the **Patient** searchable dropdown (when blank) | Typing in the field dynamically filters the registered patient list by name and phone number. Selecting a patient displays their name and phone number. | | <input type="checkbox" id=""> |
| 8. | Try to select or enter a date in the past in the **Date** field | The system blocks the selection or displays the error message **"Appointment date cannot be in the past"**. | | <input type="checkbox" id=""> |
| 9. | Try to select or enter a date more than 18 months in the future in the **Date** field | The system blocks the selection or displays the error message **"Appointment date cannot be more than 18 months in the future"**. | | <input type="checkbox" id=""> |
| 10. | Select a valid date (e.g., tomorrow's date) in the **Date** field | The field displays the selected date, and all validation errors on the field disappear. | | <input type="checkbox" id=""> |
| 11. | Select a start time (e.g., 10:00 AM) in the **Start time** field | The field displays the selected start time. The system automatically calculates and prefills the **End time** based on the selected procedure's duration (e.g., 10:30 AM for a 30-minute procedure). | | <input type="checkbox" id=""> |
| 12. | Click on the **End time** picker to change the value | The field displays the modified end time (e.g., 11:00 AM). | | <input type="checkbox" id=""> |
| 13. | Try to set an end time that is before the start time | The system blocks the submission or displays the error message **"End time must be after start time"**. | | <input type="checkbox" id=""> |
| 14. | Verify that the **Add Appointment** button remains disabled when any mandatory field is missing | The **Add Appointment** button is disabled. | | <input type="checkbox" id=""> |
| 15. | Fill out all mandatory fields with valid values and click the **Add Appointment** button | The system creates the appointment, triggers an automated WhatsApp message with details to the patient's number, and displays the success toast **"Appointment created successfully"**. | | <input type="checkbox" id=""> |
| 16. | Verify navigation after creation when initiated from the **Patient Communication** screen | The doctor remains on the **Patient Communication** screen. | | <input type="checkbox" id=""> |
| 17. | Verify navigation after creation when initiated from the **Appointment List View** | The system navigates the user back to the **Appointment List View** focused on the day the appointment was created. | | <input type="checkbox" id=""> |
| 18. | Navigate to the edit screen by clicking **Reschedule** in the patient card click bottom sheet in the **Appointment List View** | The system opens the **Edit Appointment** screen with Doctor, Patient, Procedure, Date, Start time, and End time prefilled with the active appointment's details. | | <input type="checkbox" id=""> |
| 19. | Change the procedure on the edit screen | The **Procedure** field displays the new procedure, and the **End time** field is automatically recalculated. | | <input type="checkbox" id=""> |
| 20. | Click the **Update Appointment** button on the edit screen | The system updates the appointment details, triggers a WhatsApp message informing the patient of the date/time changes, displays the success message **"Appointment updated successfully"**, and navigates the user back to the **Appointment List View**. | | <input type="checkbox" id=""> |

## 🪗 Validations

1. **Doctor***
   - Input type: Dropdown list
   - Mandatory / Optional: Mandatory
   - UI Constraints / Edge cases: Prefills with logged-in doctor's name by default. Contains doctors linked to the clinic.

2. **Procedure***
   - Input type: Dropdown list
   - Mandatory / Optional: Mandatory
   - UI Constraints / Edge cases: Prefilled from Settings. Changing it automatically updates the **End time**.

3. **Patient***
   - Input type: Searchable Dropdown
   - Mandatory / Optional: Mandatory
   - UI Constraints / Edge cases: Searchable by name or number. Prefilled if navigated from Patient Communication.

4. **Date***
   - Input type: Date Input / Date Picker
   - Mandatory / Optional: Mandatory
   - Error messages: **"Date is required"**, **"Appointment date cannot be in the past"**, or **"Appointment date cannot be more than 18 months in the future"**
   - UI Constraints / Edge cases: Past dates and dates > 18 months in the future are disabled or raise validations.

5. **Start time***
   - Input type: Time Picker
   - Mandatory / Optional: Mandatory
   - UI Constraints / Edge cases: Pre-populates the **End time** when selected.

6. **End time***
   - Input type: Time Picker
   - Mandatory / Optional: Mandatory
   - Error messages: **"End time is required"** or **"End time must be after start time"**
   - UI Constraints / Edge cases: Autofilled based on `Start Time + Procedure Duration`. Must validate to be chronologically after the start time.

7. Button States
   - **Add Appointment**: Disabled by default; becomes enabled when all mandatory fields are valid.
   - **Update Appointment**: Disabled if any field fails validation; enabled when all fields are valid.
