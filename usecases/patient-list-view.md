# 📝 Use case - Patient List View
This use case describes the patient list view. By default, a newly registered patient appears at the top of the list view.

## 🔗 Related Documents
- Mockup: <img src="../mock-assets/patient-list-view.png" width=15 height=15 > Patient List View Mockup: [patient-list-view.png](../mock-assets/patient-list-view.png)
- 🗂️ Specification: [Specification Link](#)
- ◀️ Prior step: [Login](./login.md)
- ▶️ Next step: [Register New Patient](./register-new-patient.md)

## 👥 User roles
| Role | Description |
| :--- | :--- |
| **Doctor** | A registered doctor accessing the patient records system. |

## 📜 Workflow
<img src="../mock-assets/patient-list-view.png" width=360 height=800>

### Step 1 — Accessing Patient List View

| ID | Action | Result |
| :--- | :--- | :--- |
| 1.1 | Authenticate successfully via the login workflow. | The system navigates the user by default to the **Patient List View** screen. |
| 1.2 | Review the list of patient cards. | The system displays all active patient records. By default, the patient cards are sorted by **Last Update Date** in descending order (most recently updated/created/scheduled record first). |

### Step 2 — Search

| ID | Action | Result |
| :--- | :--- | :--- |
| 2.1 | Enter text into the **Search** input field. | The system dynamically filters the patient cards in the list, searching on both the patient's **Name** and **Phone number** fields. |
| 2.2 | Enter a search term that doesn't yield any matches. | The system displays the message **"No results found"** in the list area. |
| 2.3 | Clear the **Search** input field. | The system restores the complete list of patient cards. |

### Step 3 — Navigation

| ID | Action | Result |
| :--- | :--- | :--- |
| 3.1 | Click on the **+** (add/create) button. | The system navigates the user to the **Patient Creation Form** screen. |
| 3.2 | Click on a **Patient card** in the list. | The system navigates the user to the **Patient Details** screen for the selected patient. |
| 3.3 | Click on the **Appointments** icon in the bottom navigation bar. | The system navigates the user to the **Clinic Appointment** screen. |
| 3.4 | Click on the **Dashboards** icon in the bottom navigation bar. | The system navigates the user to the **Dashboard** screen. |
| 3.5 | Click on the **Settings** icon in the bottom navigation bar. | The system navigates the user to the **Settings** screen. |
| 3.6 | Click on the **Patients** icon in the bottom navigation bar. | The system reloads/navigates the user to the current **Patient List View** screen. |

## 🪗 Validations

### Field Specifications
| Field Group | Field | Mandatory | Type | Rules | Error Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Search | **Search** | No | Search Bar | Matches substring values from either the **Name** or **Phone number** fields. | N/A |

### Button States
| Button | State | Condition |
| :--- | :--- | :--- |
| **+** (Add) | Enabled | Always enabled on this screen. |
| **Patients** (Bottom Nav) | Enabled | Always enabled (current screen). |
| **Appointments** (Bottom Nav) | Enabled | Always enabled. |
| **Dashboards** (Bottom Nav) | Enabled | Always enabled. |
| **Settings** (Bottom Nav) | Enabled | Always enabled. |
| **Patient card** | Enabled | Always enabled for each patient record in the list. |

## ⚠️ Special Rules
1. **Patient Card Content**:
   - Displays patient's **Name** (formatted as **First Name** <space> **Last name**).
   - Displays patient's **Phone number**. If the patient's age is less than 18, the system displays the **Emergency contact number** (guardian's phone number) instead.
   - Displays last visit information based on past appointments: **"Last visited: [Date]"** (excluding future scheduled appointments).
   - If the patient has no past appointments, displays the registration date: **"Registered on: [Date]"**.
2. **List View Sorting**:
   - The default sort order is by **Last Update Date** descending.
   - The last update date is determined as the maximum of:
     - The patient profile creation date.
     - The patient profile update date.
     - The creation date of any scheduled appointment associated with the patient.
   - This ensures that newly registered patients or those with newly created appointments are pushed to the top of the list.
3. **Bottom Navigation**:
   - The bottom navigation bar must persist across screens (Patients, Appointments, Dashboards, Settings) to provide quick access. The active item (**Patients** on this screen) must be visually highlighted.
