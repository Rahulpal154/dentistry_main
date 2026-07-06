# 📝 Use case - Appointment Creation and Update

This use case describes how doctors create new patient appointments or edit existing ones, including prefill logic, validation rules, notifications, and navigation flows.

## 🔗 Related Documents
- Mockup (New Appointment): <img src="../mock-assets/appointment-create-edit/create-new-appointment.png" width=15 height=15 > Create New Appointment Mockup: [create-new-appointment.png](../mock-assets/appointment-create-edit/create-new-appointment.png)
- Mockup (Edit Appointment): <img src="../mock-assets/appointment-create-edit/edit-existing-appointment.png" width=15 height=15 > Edit Existing Appointment Mockup: [edit-existing-appointment.png](../mock-assets/appointment-create-edit/edit-existing-appointment.png)
- 🗂️ Specification: [Specification Link](#)
- ◀️ Prior step: [Appointment List View](./appointment-list-view.md)
- ◀️ Prior step: [Patient Communication](./patient-communication.md)
- ▶️ Next step: [](#)

## 👥 User roles
| Role | Description |
| :--- | :--- |
| **Doctor** | A registered doctor accessing the patient records system to create or reschedule appointments. |

## 📜 Workflow

### Step 1 — New appointment creation
<img src="../mock-assets/appointment-create-edit/create-new-appointment.png" width=360 height=800>

| ID | Action | Result |
| :--- | :--- | :--- |
| 1.1 | Navigate to the screen by clicking the calendar icon in the **Patient Communication** screen (refer to [Patient Communication](./patient-communication.md)) or the **+** (add) FAB icon in the **Appointment List View** (refer to [Appointment List View](./appointment-list-view.md)). | The system opens the **New Appointment** form screen. The **Doctor** field is prefilled with the logged-in doctor's name. |
| 1.2 | Verify the **Patient** field. | If the doctor navigated from the **Patient Communication** screen (refer to [Patient Communication](./patient-communication.md)), the patient's name and phone number are prefilled. If they navigated from the **Appointment List View** (refer to [Appointment List View](./appointment-list-view.md)), the field remains blank. |
| 1.3 | Select a doctor from the **Doctor** dropdown list. | The dropdown displays doctors linked to the clinic of the logged-in user. The field displays the selected doctor's name. |
| 1.4 | Select a procedure from the **Procedure** dropdown list. | The dropdown displays configured procedures. The field displays the selected procedure. |
| 1.5 | Search and select a patient in the **Patient** searchable dropdown (if blank). | The dropdown lists registered patients. Typing filters the list by name and phone number. Selecting a patient displays their name and phone number. |
| 1.6 | Select a date using the **Date** picker. | The field displays the selected date. The system validates that the date is not in the past and is not more than 18 months in the future. |
| 1.7 | Select a start time using the **Start time** picker. | The field displays the selected start time. The system automatically calculates and prefills the **End time** based on the selected procedure's duration. |
| 1.8 | Modify the prefilled end time using the **End time** picker (optional). | The field displays the modified end time. |
| 1.9 | Click the enabled **Add Appointment** button. | The system creates the appointment, triggers an automated WhatsApp notification to the patient with the appointment details, displays the success message **"Appointment created successfully"**, and navigates the user back based on the source screen. |

### Step 2 — Edit existing appointment
<img src="../mock-assets/appointment-create-edit/edit-existing-appointment.png" width=360 height=800>

| ID | Action | Result |
| :--- | :--- | :--- |
| 2.1 | Click **Reschedule** in the patient card click bottom sheet in the **Appointment List View** (refer to [Appointment List View](./appointment-list-view.md)). | The system opens the **Edit Appointment** screen with all fields prefilled (Doctor, Patient, Procedure, Date, Start time, and End time) matching the selected appointment. |
| 2.2 | Modify any of the fields (Doctor, Procedure, Date, Start time, or End time). | The fields display the modified values. If the procedure is changed, the end time automatically recalculates. |
| 2.3 | Click the enabled **Update Appointment** button. | The system updates the appointment, triggers an automated WhatsApp notification to the patient informing them of the date/time changes, displays the success message **"Appointment updated successfully"**, and navigates the user back to the **Appointment List View**. |

## 🪗 Validations

### Field Specifications
| Field Group | Field | Mandatory | Type | Rules | Error Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Appointment Details | **Doctor** | Yes | Dropdown | Contains doctors linked to the logged-in doctor's clinic. Defaults to the logged-in doctor's name. | **"Doctor is required"** |
| Appointment Details | **Procedure** | Yes | Dropdown | Preconfigured list from Settings. Selecting a procedure automatically recalculates the **End time**. | **"Procedure is required"** |
| Appointment Details | **Patient** | Yes | Searchable Dropdown | Searchable by name and phone number. Prefilled if navigating from Patient Communication. | **"Patient is required"** |
| Appointment Details | **Date** | Yes | Date Input | Format mm/dd/yyyy. Must not be in the past, and must not be more than 18 months in the future. | **"Date is required"**, **"Appointment date cannot be in the past"**, or **"Appointment date cannot be more than 18 months in the future"** |
| Appointment Details | **Start time** | Yes | Time Picker | Format hh:mm AM/PM. | **"Start time is required"** |
| Appointment Details | **End time** | Yes | Time Picker | Format hh:mm AM/PM. Must be after the start time. Autofills as `Start Time + Procedure Duration`. | **"End time is required"** or **"End time must be after start time"** |

### Button States
| Button | State | Condition |
| :--- | :--- | :--- |
| **Add Appointment** | Disabled | If any mandatory field is blank or fails validation rules. |
| **Add Appointment** | Enabled | When all fields are completed, valid, and date constraints are met. |
| **Update Appointment** | Disabled | If any mandatory field is blank or fails validation rules. |
| **Update Appointment** | Enabled | When all modified fields are completed and valid. |

## 💡 Status Logic
| Name | Condition |
| :--- | :--- |
| **Default Doctor** | Defaults to the logged-in user name. |
| **Patient Prefill** | Prefilled with the patient profile details if navigated from **Patient Communication**. Otherwise, remains blank. |
| **End Time Autofill** | Calculated automatically as `Start Time + Procedure Duration` (preconfigured during procedure setup). |
| **WhatsApp Notification: Creation** | Triggered immediately on creation; sends a WhatsApp message with appointment details to the patient's number. |
| **WhatsApp Notification: Reschedule** | Triggered immediately on update; sends a WhatsApp message to the patient informing them of the date/time changes. |

## ⚠️ Special Rules
1. **Navigation after Creation**:
   - If navigated from the **Patient Communication** screen, the user remains on the **Patient Communication** screen after success.
   - If navigated from the **Appointment List View**, the user is navigated back to the **Appointment List View** focused on the day the appointment was created.
2. **Navigation after Update**:
   - The user is navigated back to the **Appointment List View** screen after success.
3. **Date Span Restriction**:
   - The appointment date cannot be in the past or more than 18 months in the future (allowing annual check-ups).
4. **Success Messages**:
   - Displays **"Appointment created successfully"** upon creation.
   - Displays **"Appointment updated successfully"** upon update.
