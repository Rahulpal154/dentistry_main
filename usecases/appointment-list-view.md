# 📝 Use case - Appointment List View

This use case describes the patient appointments list view, which allows doctors to see scheduled appointments in a default list format or a day-wise timeline layout.

## 🔗 Related Documents
- Mockup (Default List): <img src="../mock-assets/appointments/appointment-list-view.png" width=15 height=15 > Default List View Mockup: [appointment-list-view.png](../mock-assets/appointments/appointment-list-view.png)
- Mockup (Day Wise): <img src="../mock-assets/appointments/appointment-list-view-day.png" width=15 height=15 > Day Wise View Mockup: [appointment-list-view-day.png](../mock-assets/appointments/appointment-list-view-day.png)
- Mockup (Patient Card Click): <img src="../mock-assets/appointments/appointment-list-view-patient-card-click.png" width=15 height=15 > Patient Card Click Mockup: [appointment-list-view-patient-card-click.png](../mock-assets/appointments/appointment-list-view-patient-card-click.png)
- 🗂️ Specification: [Specification Link](#)
- ◀️ Prior step: [Patient List View](./patient-list-view.md)
- ▶️ Next step: [Patient Communication](./patient-communication.md)
- ▶️ Next step: [Appointment Creation and Update](./appointment-create-edit.md)

## 👥 User roles
| Role | Description |
| :--- | :--- |
| **Doctor** | A registered doctor accessing the patient records system to view, track, and update patient appointments. |

## 📜 Workflow

### Step 1 — Default list view
<img src="../mock-assets/appointments/appointment-list-view.png" width=360 height=800>

| ID | Action | Result |
| :--- | :--- | :--- |
| 1.1 | Click on the **Appointments** icon in the bottom navigation bar. | The system navigates the user by default to the **Patient Appointments List View** in its default list view state. The active navigation item is visually highlighted. |
| 1.2 | Review the appointment counts at the top of the screen. | The system displays the total counts for scheduled appointments categorized under **Today**, **Upcoming**, and **Done**. |
| 1.3 | Scroll the default list of patient cards. | The system dynamically displays appointments for current, older, or future dates. By default, the current date's appointments are loaded first. |
| 1.4 | Click on the status dropdown on a patient appointment card. | The system displays the options list: `upcoming`, `started`, `completed`, and `cancelled`. |
| 1.5 | Select a status option from the dropdown menu on the card. | The system updates the appointment status and refreshes the card and the top counters accordingly. |
| 1.6 | Click on the **Day** toggle option in the view selector at the top. | The system switches the screen layout to the **Day Wise Appointments View**. |
| 1.7 | Click on the **+** (add) floating action button (FAB). | The system navigates the user to the **New Appointment** screen (refer to [Appointment Creation and Update](./appointment-create-edit.md)). |
| 1.8 | Click on a patient's appointment card. | The system opens the **Patient Details / Action** bottom sheet. |

### Step 2 — Day wise appointments view
<img src="../mock-assets/appointments/appointment-list-view-day.png" width=360 height=800>

| ID | Action | Result |
| :--- | :--- | :--- |
| 2.1 | Click on the **Day** toggle option from the default view. | The system displays appointments scheduled for only a single selected day. By default, the current date is selected upon switching. |
| 2.2 | Scroll the timeline list in Day Wise view. | The screen scrolls automatically to focus on the current hour of the current day. A horizontal dotted line indicator represents the current time on the timeline. |
| 2.3 | Click on the date navigation arrows or the date picker at the top. | The system updates the timeline and displays appointments scheduled for the selected date. |
| 2.4 | Click on the **List** toggle option in the view selector. | The system switches the screen layout back to the **Default List View**. |
| 2.5 | Click on the status dropdown on a patient card in the Day Wise view. | The system displays the status options: `upcoming`, `started`, `completed`, and `cancelled` to allow updating the status. |
| 2.6 | Click on a patient card in Day Wise view. | The system opens the **Patient Details / Action** bottom sheet. |
| 2.7 | Click on the **+** (add) floating action button (FAB). | The system navigates the user to the **New Appointment** screen (refer to [Appointment Creation and Update](./appointment-create-edit.md)). |

### Step 3 — Patient card click bottom sheet
<img src="../mock-assets/appointments/appointment-list-view-patient-card-click.png" width=360 height=800>

| ID | Action | Result |
| :--- | :--- | :--- |
| 3.1 | Click on a patient card from either Default or Day Wise view. | The system slides up the bottom sheet displaying the patient's name, appointment type, time slot, scheduled date, and assigned doctor's name at the top. |
| 3.2 | Click on the **Reschedule** button in the bottom sheet. | The system navigates the user to the **Edit Appointment** screen (refer to [Appointment Creation and Update](./appointment-create-edit.md) - Step 2) with prefilled data of the appointment. |
| 3.3 | Click on the **Cancel Appointment** button in the bottom sheet. | The system opens a confirmation dialog warning the doctor. |
| 3.4 | Review the confirmation dialog text and confirm cancellation. | The system validates the status change and sets the appointment status to `cancelled`. Once confirmed, the bottom sheet closes and the list view updates. |
| 3.5 | Click on the **See patient record** option in the bottom sheet. | The system navigates the doctor to the **Patient Communication** screen (refer to [Patient Communication](./patient-communication.md)) for the selected patient. |

## 🪗 Validations

### Field Specifications
| Field Group | Field | Mandatory | Type | Rules | Error Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Appointment Status | **Status** | Yes | Dropdown | Allows values: `upcoming`, `started`, `completed`, and `cancelled`. If the status is changed to `cancelled`, further changes are blocked. | **"Once an appointment is cancelled, its status cannot be changed."** |
| Date Filter | **Date Selector** | Yes | Date Navigator | Allows switching to any past or future date. | N/A |

### Button States
| Button | State | Condition |
| :--- | :--- | :--- |
| **+** (FAB) | Enabled | Always enabled on this screen to create new appointments. |
| **List** (Toggle) | Enabled | Always enabled to switch to the default list layout. |
| **Day** (Toggle) | Enabled | Always enabled to switch to the day-wise timeline layout. |
| **Appointments** (Bottom Nav) | Enabled | Active highlighting indicates the current screen. |
| **Reschedule** | Enabled | Active inside the patient card click bottom sheet. |
| **Cancel Appointment** | Enabled | Active inside the patient card click bottom sheet. |
| **See patient record** | Enabled | Active inside the patient card click bottom sheet. |

## 💡 Status Logic
| Name | Condition |
| :--- | :--- |
| **Today Count** | Displays the count of all scheduled patient appointments where the scheduled date is the current date. |
| **Upcoming Count** | Displays the count of all scheduled patient appointments where the scheduled date is greater than the current date. |
| **Done Count** | Displays the count of all appointments marked as `completed` on the current date. |
| **Status Transition Restrictions** | An appointment status can transition freely among `upcoming`, `started`, and `completed`. Once it is changed to `cancelled`, it cannot be changed again. |
| **Appointment Time Overlaps** | If scheduled appointment times overlap for the same date/doctor, the patient cards display stacked on top of each other with a distinct visual layout offset. |

## ⚠️ Special Rules
1. **Patient Card Content**:
   - Displays patient's name.
   - Displays type of appointment selected during appointment creation.
   - Displays the time slot of the appointment.
   - Displays the assigned doctor's name.
   - Displays the appointment status dropdown.
2. **Day Wise Timeline Alignment**:
   - Upon switching to the Day Wise view, the view automatically scrolls to center the current hour on the screen.
   - A horizontal dotted line indicator is drawn at the position corresponding to the current system time.
3. **Cancellation Warning Dialog**:
   - When the user selects **Cancel Appointment**, the confirmation dialog displays: **"Once an appointment is cancelled, its status cannot be changed."**
