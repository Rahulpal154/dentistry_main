# 📝 test case - Patient list view

## 🔗 Related documents
- 📷 Mockup: [Patient List View Mockup](../mock-assets/patient-list-view.png)
- 🗂️ Usecase document: [Patient List View](../usecases/patient-list-view.md)
- 📊 Test data: [Synthetic Patient Data](testdata/patient-test-data.md)
- ◀️ Prior step: [Login](login-tc.md)
- ▶️ Next step: [Register new patient](register-new-patient-tc.md)

## 👥 User roles
- **Doctor**

## 📜 Workflow
| ID | Case | Expected Result | Actual Result | Status |
| :---- | :---- | :---- | :---- | :---- |
| 1. | Authenticate successfully via the login workflow and view the landing screen | The system navigates the user by default to the **Patient List View** screen. The **Patients** icon in the bottom navigation bar is visually highlighted. | | <input type="checkbox" id=""> |
| 2. | Verify the initial load time of the screen with the test database of 100 patient records from [patient-test-data.md](testdata/patient-test-data.md) | The screen renders all cards smoothly. Initial rendering completes in under 2 seconds. | | <input type="checkbox" id=""> |
| 3. | Scroll through the list of 100 patient cards | Scrolling is smooth, fluid, and shows no sluggishness. | | <input type="checkbox" id=""> |
| 4. | Verify the default sorting order of the patient list | The list is sorted by **Last Update Date** descending. The first card displayed must be **Amit Sharma** (ID 1, updated `07/03/2026 15:30`), followed by **Amrita Patel** (ID 2, updated `07/03/2026 14:15`), **Rahul Verma** (ID 3, updated `07/03/2026 12:00`), down to **Yuvraj Singh** (ID 100, updated `06/10/2026 14:30`) at the bottom. | | <input type="checkbox" id=""> |
| 5. | Verify the content displayed on an adult patient's card (e.g., patient **Amit Sharma**, ID 1) | The card displays the name formatted as **Amit Sharma**, the phone number as **+91 9876543210**, and the last visited date as **Last visited: 05/01/2026** (or registration date **Registered on: 01/01/2026** if no past visits). | | <input type="checkbox" id=""> |
| 6. | Verify the content displayed on a minor patient's card (e.g., patient **Rahul Verma**, ID 3) | The card displays the name formatted as **Rahul Verma**, the guardian's phone number as **+91 9812345678** (since primary phone number is blank), and the registration date as **Registered on: 10/10/2012**. | | <input type="checkbox" id=""> |
| 7. | Type a partial name prefix `Am` in the **Search** input field | The list filters dynamically in under 1 second. Only patient cards matching the characters `Am` (e.g., **Amit Sharma** and **Amrita Patel**) are displayed. The remaining 98 records are hidden. No input lag is observed. | | <input type="checkbox" id=""> |
| 8. | Enter a search query with spaces `Amit Sh` in the **Search** input field | The list filters dynamically. Only the card for **Amit Sharma** is displayed in the list. | | <input type="checkbox" id=""> |
| 9. | Enter a case-insensitive partial name search `rahul` in the **Search** input field | The list filters dynamically and displays the card for **Rahul Verma** (proving the search is case-insensitive). | | <input type="checkbox" id=""> |
| 10. | Enter a search query for a last name `Tendulkar` in the **Search** input field | The list filters dynamically. Only the card for **Sachin Tendulkar** is displayed in the list. | | <input type="checkbox" id=""> |
| 11. | Enter partial phone digits `9876` in the **Search** input field | The list filters dynamically. Only patient cards with names or phone numbers containing `9876` (e.g., **Amit Sharma** with phone **+91 9876543210**) are displayed. | | <input type="checkbox" id=""> |
| 12. | Enter a country code prefix search `+1` in the **Search** input field | The list filters dynamically. Only patient cards with phone numbers containing `+1` (e.g., **Sneha Roy** with phone **+1 555-0199**) are displayed. | | <input type="checkbox" id=""> |
| 13. | Enter the phone digits of a guardian `9811` in the **Search** input field to check minor matching | The list filters dynamically. The card for **Baby Halder** (who has no primary phone, but has guardian phone **+91 9811122233**) is displayed. | | <input type="checkbox" id=""> |
| 14. | Enter a search query `ZqXy` that does not match any patient name or phone number | The system hides all patient cards and displays the message **"No results found"** in the list area. | | <input type="checkbox" id=""> |
| 15. | Clear the **Search** input field by deleting the entered text | The complete list of 100 patient cards is restored immediately, displaying all records in the default sorting order. | | <input type="checkbox" id=""> |
| 16. | Click on the **+** (add/create) button | The system navigates the user to the **New Patient** form screen. | | <input type="checkbox" id=""> |
| 16.A | From the **New Patient** form screen, complete the registration of a new patient **John Doe** (refer to **Next step** [Register new patient](register-new-patient-tc.md)) | The system registers the new patient **John Doe**, saves the record, and navigates back to the **Patient List View** screen. The newly registered patient **John Doe** is displayed at the very top of the list, above **Amit Sharma** (due to the **Last Update Date** descending sort order). | | <input type="checkbox" id=""> |
| 17. | Navigate back to **Patient List View** and click on a **Patient card** (e.g., **Amit Sharma**) | The system navigates the user to the **Patient Details** screen for **Amit Sharma**. | | <input type="checkbox" id=""> |
| 18. | Click on the **Appointments** icon in the bottom navigation bar | The system navigates the user to the **Clinic Appointment** screen. | | <input type="checkbox" id=""> |
| 19. | Click on the **Dashboards** icon in the bottom navigation bar | The system navigates the user to the **Dashboard** screen. | | <input type="checkbox" id=""> |
| 20. | Click on the **Settings** icon in the bottom navigation bar | The system navigates the user to the **Settings** screen. | | <input type="checkbox" id=""> |
| 21. | Click on the **Patients** icon in the bottom navigation bar from any screen | The system reloads or navigates the user back to the **Patient List View** screen. The **Patients** icon remains visually highlighted. | | <input type="checkbox" id=""> |

## 🪗 Validations

1. **Search bar**
   - Input type: Search input
   - Accepted characters: Alphanumeric characters, spaces, and special characters (e.g., `+`, `-`)
   - Mandatory / Optional: Optional
   - Match rules: Matches substring values from either the **Name** or **Phone number** fields. The matching must be case-insensitive.
   - Dynamic filtering: List must filter dynamically as the user types (debounce or instant search) in under 1 second without visual freeze.
   - Empty state: Displays **"No results found"** if there are no matches.

2. Button / Navigation States
   - **+** (Add): Enabled and clickable.
   - **Patients** (Bottom Nav): Always enabled; active highlight indicates the current screen.
   - **Appointments** (Bottom Nav): Enabled and clickable.
   - **Dashboards** (Bottom Nav): Enabled and clickable.
   - **Settings** (Bottom Nav): Enabled and clickable.
   - **Patient card**: Always enabled for every record in the list.

3. List Sorting Constraints
   - Default sort order: Sorted by **Last Update Date** descending.
   - Calculation of last update date: Maximum of (Patient creation date, Patient update date, Appointment creation date).
