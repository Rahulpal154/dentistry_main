# 📝 test case - Register new patient

## 🔗 Related documents
- 📷 Mockup: [Register New Patient Mockup](../mock-assets/register-new-patient.png) | [Figma Navigation](https://www.figma.com/make/bVBpdO1ElDrvJ29s1bW2Ve/Dentistry-by-Lattice?code-node-id=0-9&p=f&t=pTAykBXsgoKjoXq1-0&fullscreen=1)
- 🗂️ Usecase document: [Register New Patient](../usecases/register-new-patient.md)
- ◀️ Prior step: [Patient list view](patient-list-view-tc.md)
- ▶️ Next step: (to be added)

## 👥 User roles
- **Doctor**

## 📜 Workflow
| ID | Case | Expected Result | Actual Result | Status |
| :---- | :---- | :---- | :---- | :---- |
| 1. | Click the **+** button on the **Patient List View** screen | The system navigates the user to the **New Patient** form screen. The form defaults to adult patient mode (header is **New Patient**, the primary **Phone number** is mandatory, and the emergency contact section is labeled **Emergency Contact (optional)**). All fields are empty, and the **Add Patient** button is disabled. | | <input type="checkbox" id=""> |
| 2. | Click on the **Close (X)** button at the top-right of the form | The system discards any changes and navigates the user back to the **Patient List View** screen. | | <input type="checkbox" id=""> |
| 3. | Click the **+** button to return to the **New Patient** form screen | The system navigates the user to the **New Patient** form screen with empty fields. | | <input type="checkbox" id=""> |
| 4. | Focus on the **First name** input field, leave it blank, and move focus to the **Last name** input field | The system displays the error message **"First name is required"** below the **First name** input field. | | <input type="checkbox" id=""> |
| 5. | Enter non-alphabetic characters (e.g., numbers or special characters) in the **First name** input field | The input field rejects the characters and remains empty. | | <input type="checkbox" id=""> |
| 6. | Enter exactly 50 alphabetic characters in the **First name** input field | The input field displays the entered characters successfully, and the error message **"First name is required"** disappears. | | <input type="checkbox" id=""> |
| 7. | Try to type more than 50 characters in the **First name** input field | The input field restricts characters and does not accept any characters beyond the 50-character limit. | | <input type="checkbox" id=""> |
| 8. | Enter non-alphabetic characters in the **Last name** input field | The input field rejects the characters and remains empty. | | <input type="checkbox" id=""> |
| 9. | Enter exactly 50 alphabetic characters in the **Last name** input field | The input field displays the entered characters successfully. | | <input type="checkbox" id=""> |
| 10. | Try to type more than 50 characters in the **Last name** input field | The input field restricts characters and does not accept any characters beyond the 50-character limit. | | <input type="checkbox" id=""> |
| 11. | View the country flag/code selector in the primary **Phone number** input field | The country code defaults to India (**+91**) showing the Indian flag and country code. | | <input type="checkbox" id=""> |
| 12. | Click the country flag/code selector in the primary **Phone number** input field | The system displays a searchable country dropdown listing **India** at the top, followed by **United States**, **United Kingdom**, and **United Arab Emirates**, and all other countries sorted alphabetically below UAE. | | <input type="checkbox" id=""> |
| 13. | Focus on the primary **Phone number** input field, leave it blank, and move focus to the **Date of birth** input field | The system displays the error message **"Phone number is required"** below the primary **Phone number** input field. | | <input type="checkbox" id=""> |
| 14. | Enter fewer than 10 digits (e.g., 9 digits) for the Indian country code in the primary **Phone number** input field, and move focus to another field | The system displays the error message **"Invalid phone number format"** below the primary **Phone number** input field. | | <input type="checkbox" id=""> |
| 15. | Enter exactly 10 digits for the Indian country code in the primary **Phone number** input field | The field displays the 10 digits, and all validation error messages below the field disappear. | | <input type="checkbox" id=""> |
| 16. | Try to type more than 10 digits for the Indian country code in the primary **Phone number** input field | The field restricts input and does not accept digits beyond 10. | | <input type="checkbox" id=""> |
| 17. | Focus on the **Date of birth** input field, leave it blank, and move focus to another field | The system displays the error message **"Date of birth is required"** below the **Date of birth** input field. | | <input type="checkbox" id=""> |
| 18. | Enter or select a future date in the **Date of birth** input field | The system displays the error message **"Date of birth cannot be in the future"** below the field. | | <input type="checkbox" id=""> |
| 19. | Enter or select a date of birth that calculates to age >= 18 (e.g., `01/01/1995`) in the **Date of birth** input field | The system displays the date, calculates the age, and keeps the form in adult patient mode (primary **Phone number** remains mandatory, and emergency contact section remains labeled **Emergency Contact (optional)**). All validation errors on **Date of birth** disappear. | | <input type="checkbox" id=""> |
| 20. | Click the **Relationship** dropdown in the **Emergency Contact (optional)** section | The dropdown opens and displays all options: **Parent**, **Spouse**, **Sibling**, **Child**, **Friend**, **Guardian**, and **Other**. | | <input type="checkbox" id=""> |
| 21. | Fill out all mandatory fields for an adult patient: **First name** "John", **Last name** "Doe", **Phone number** "+91 9500012345", and **Date of birth** "01/01/1995" while leaving the emergency contact details completely blank | The **Add Patient** button becomes enabled. | | <input type="checkbox" id=""> |
| 22. | Click the enabled **Add Patient** button for the adult patient | The system registers the new adult patient **John Doe**, saves the record, and navigates back to the **Patient List View** screen. The newly added patient **John Doe** (with phone number **+91 9500012345** and last visit/registration status **Registered on: [Current Date]**) is displayed at the very top of the patient list. | | <input type="checkbox" id=""> |
| 23. | Click the **+** button to reopen the **New Patient** form | The form displays with empty fields. | | <input type="checkbox" id=""> |
| 24. | Enter or select a date of birth that calculates to age < 18 (e.g., `01/01/2012`) in the **Date of birth** input field | The system dynamically updates the form layout: primary **Phone number** becomes optional (any primary phone number validation error disappears), the emergency contact section header changes to **Guardian Details** (which is now mandatory), and **Name**, **Relationship**, and **Phone number** within it become mandatory fields. | | <input type="checkbox" id=""> |
| 25. | Focus on the guardian **Name** input field, leave it blank, and move focus to the guardian **Relationship** dropdown | The system displays the error message **"Guardian name is required"** below the guardian **Name** input field. | | <input type="checkbox" id=""> |
| 26. | Enter non-alphabetic characters in the guardian **Name** input field | The field rejects the characters and remains empty. | | <input type="checkbox" id=""> |
| 27. | Enter exactly 50 alphabetic characters in the guardian **Name** input field | The field displays the entered characters successfully, and the error message **"Guardian name is required"** disappears. | | <input type="checkbox" id=""> |
| 28. | Try to type more than 50 characters in the guardian **Name** input field | The field restricts characters and does not accept any characters beyond the 50-character limit. | | <input type="checkbox" id=""> |
| 29. | Focus on the guardian **Relationship** dropdown, leave it unselected, and move focus to the guardian **Phone number** input field | The system displays the error message **"Relationship is required"** below the guardian **Relationship** dropdown. | | <input type="checkbox" id=""> |
| 30. | Click the guardian **Relationship** dropdown on the minor patient form | The dropdown opens and displays only restricted options: **Parent**, **Guardian**, and **Other**. Options like **Spouse**, **Sibling**, **Child**, and **Friend** are hidden. | | <input type="checkbox" id=""> |
| 31. | Select **Parent** from the guardian **Relationship** dropdown | The selection is displayed in the field, and the error message **"Relationship is required"** disappears. | | <input type="checkbox" id=""> |
| 32. | Focus on the guardian **Phone number** input field, leave it blank, and move focus to another field | The system displays the error message **"Guardian phone number is required"** below the guardian **Phone number** input field. | | <input type="checkbox" id=""> |
| 33. | Enter fewer than 10 digits for the Indian country code in the guardian **Phone number** field, and move focus to another field | The system displays the error message **"Invalid phone number format"** below the guardian **Phone number** input field. | | <input type="checkbox" id=""> |
| 34. | Enter exactly 10 digits for the Indian country code in the guardian **Phone number** field | The field displays the selected country code and number, and all validation error messages below the field disappear. | | <input type="checkbox" id=""> |
| 35. | Fill out all mandatory fields for a minor patient: **First name** "Baby", **Last name** "Doe", **Date of birth** "01/01/2015", guardian **Name** "Mary Doe", guardian **Relationship** "Parent", and guardian **Phone number** "+91 9500067890" while leaving the primary **Phone number** empty | The **Add Patient** button becomes enabled. | | <input type="checkbox" id=""> |
| 36. | Click the enabled **Add Patient** button for the minor patient | The system registers the new minor patient **Baby Doe**, saves the record, and navigates back to the **Patient List View** screen. The newly added minor patient **Baby Doe** (with the guardian's phone number **+91 9500067890** and last visit/registration status **Registered on: [Current Date]**) is displayed at the very top of the patient list. | | <input type="checkbox" id=""> |

## 🪗 Validations

1. **First name***
   - Input type: Free text
   - Accepted characters: Alphabetic characters and spaces only
   - Character limits: Maximum 50 characters
   - Mandatory / Optional: Mandatory
   - Error messages: **First name is required**
   - UI Constraints / Edge cases: Non-alphabetic characters and special characters must be blocked. Capped at 50 characters.

2. **Last name**
   - Input type: Free text
   - Accepted characters: Alphabetic characters and spaces only
   - Character limits: Maximum 50 characters
   - Mandatory / Optional: Optional
   - Error messages: **Last name must not exceed 50 characters** (if characters entered exceed 50)
   - UI Constraints / Edge cases: Non-alphabetic characters and special characters must be blocked. Capped at 50 characters.

3. **Phone number*** (Basic Info)
   - Input type: Phone input
   - Accepted characters: Digits only
   - Character limits: Capped based on country format (e.g. exactly 10 digits for India)
   - Mandatory / Optional: Mandatory if age is >= 18 (adult); optional if age is < 18 (minor)
   - Error messages: **Phone number is required** (if left blank for adults), or **Invalid phone number format** (if format is incorrect)
   - UI Constraints / Edge cases: Searchable country dropdown defaults to India (**+91**) with Indian flag. Searchable list displays: **India** (top), **United States** (USA), **United Kingdom** (UK), **United Arab Emirates** (UAE), followed by other countries sorted alphabetically below UAE.

4. **Date of birth***
   - Input type: Date picker / input
   - Format: mm/dd/yyyy
   - Mandatory / Optional: Mandatory
   - Error messages: **Date of birth is required**, or **Date of birth cannot be in the future**
   - UI Constraints / Edge cases: System performs dynamic age calculation on change.
     - If calculated age < 18: Primary **Phone number** is optional. Emergency contact section changes header to **Guardian Details** and becomes mandatory. Focus restrictions and dropdown restrictions are applied.
     - If calculated age >= 18: Primary **Phone number** is mandatory. Emergency contact section is labeled **Emergency Contact (optional)** and all fields are optional.

5. **Name*** (Guardian Details / Emergency Contact)
   - Input type: Free text
   - Accepted characters: Alphabetic characters and spaces only
   - Character limits: Maximum 50 characters
   - Mandatory / Optional: Mandatory if age is < 18 (guardian name); optional if age is >= 18 (emergency contact name)
   - Error messages: **Guardian name is required** (if left blank for minors)
   - UI Constraints / Edge cases: Capped at 50 characters.

6. **Relationship*** (Guardian Details / Emergency Contact)
   - Input type: Dropdown selection
   - Mandatory / Optional: Mandatory if age is < 18 (minor); optional if age is >= 18 (adult)
   - Error messages: **Relationship is required** (if left blank for minors)
   - UI Constraints / Edge cases:
     - For adults (age >= 18): Displays all possible values: **Parent**, **Spouse**, **Sibling**, **Child**, **Friend**, **Guardian**, and **Other**.
     - For minors (age < 18): Displays only restricted options: **Parent**, **Guardian**, and **Other**.

7. **Phone number*** (Guardian Details / Emergency Contact)
   - Input type: Phone input
   - Accepted characters: Digits only
   - Character limits: Validated against country format (e.g. 10 digits for India)
   - Mandatory / Optional: Mandatory if age is < 18 (minor); optional if age is >= 18 (adult)
   - Error messages: **Guardian phone number is required** (if left blank for minors), or **Invalid phone number format** (if format is incorrect)
   - UI Constraints / Edge cases: Defaults to India (**+91**), with searchable country selector.

8. Button States
   - **Add Patient**: Disabled by default; becomes enabled only when all mandatory fields (according to adult/minor rules) are filled and valid.
   - **Close (X)**: Always enabled.
