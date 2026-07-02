# 📝 Use case - Register New Patient

## 🔗 Related Documents
- Mockup: <img src="../mock-assets/register-new-patient.png" width=15 height=15 > Register New Patient Mockup: [register-new-patient.png](../mock-assets/register-new-patient.png)
- Figma link: [Figma Navigation](https://www.figma.com/make/bVBpdO1ElDrvJ29s1bW2Ve/Dentistry-by-Lattice?code-node-id=0-9&p=f&t=pTAykBXsgoKjoXq1-0&fullscreen=1)
- 🗂️ Specification: [Specification Link](#)
- ◀️ Prior step: [Patient List View](./patient-list-view.md)
- ▶️ Next step: [](#)

## 👥 User roles
| Role | Description |
| :--- | :--- |
| **Doctor** | A registered doctor accessing the patient records system to register new patients. |

## 📜 Workflow

### Step 1 — Form access
<img src="../mock-assets/register-new-patient.png" width=700 height=700>

| ID | Action | Result |
| :--- | :--- | :--- |
| 1.1 | Click the **+** button on the **Patient List View** screen. | The system navigates the user to the **New Patient** form screen. The form defaults to adult patient mode. |
| 1.2 | Click on the **Close (X)** button at the top right of the form. | The system discards any changes and navigates the user back to the **Patient List View** screen. |

### Step 2 — Patient data entry

| ID | Action | Result |
| :--- | :--- | :--- |
| 2.1 | Enter characters in the **First name** and **Last name** input fields. | The input fields display the entered characters. |
| 2.2 | Click the country flag/code selector in any phone number input field. | The system displays a searchable country dropdown with **India** at the top, followed by **USA**, **UK**, and **UAE**, with all other countries sorted alphabetically. |
| 2.3 | Select a country and enter phone number digits. | The field displays the country flag, country code, and digits according to the selected country's format. |
| 2.4 | Enter or select a **Date of birth**. | The system displays the selected date, calculates the patient's age, and dynamically updates the form layout and validation rules if the patient is a minor (age < 18). |
| 2.5 | Fill out the emergency/guardian contact section (labeled **Emergency Contact (optional)** for adults, or **Guardian Details** for minors). | The fields display the entered emergency or guardian contact details. |

### Step 3 — Form submission

| ID | Action | Result |
| :--- | :--- | :--- |
| 3.1 | Click the enabled **Add Patient** button after filling out all required fields. | The system registers the new patient, saves the record, and navigates the user back to the **Patient List View** screen. The newly registered patient is displayed at the top of the list. |
| 3.2 | Click the **Add Patient** button when mandatory fields are missing or invalid. | The system blocks submission, highlights the invalid fields, and displays the appropriate error messages below the respective input fields. |

## 🪗 Validations

### Field Specifications
| Field Group | Field | Mandatory | Type | Rules | Error Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Basic Info | **First name** | Yes (*) | Free text | Maximum 50 characters. Alphabetic characters and spaces only. | **"First name is required"** |
| Basic Info | **Last name** | No | Free text | Maximum 50 characters. Alphabetic characters and spaces only. | **"Last name must not exceed 50 characters"** |
| Basic Info | **Phone number** | Cond. | Phone Input | Mandatory if age is >= 18; optional if age is < 18. Must validate format against the selected country code. | **"Phone number is required"** or **"Invalid phone number format"** |
| Basic Info | **Date of birth** | Yes (*) | Date | Format is mm/dd/yyyy. Date must not be in the future. Dynamic age calculation is performed on value change. | **"Date of birth is required"** or **"Date of birth cannot be in the future"** |
| Emergency Contact / Guardian Details | **Name** | Cond. | Free text | Mandatory if age is < 18; optional if age is >= 18. Maximum 50 characters. | **"Guardian name is required"** |
| Emergency Contact / Guardian Details | **Relationship** | Cond. | Dropdown | Mandatory if age is < 18; optional if age is >= 18. Displays all possible values: **Parent**, **Spouse**, **Sibling**, **Child**, **Friend**, **Guardian**, and **Other**. For minor patients (age < 18), options are restricted to: **Parent**, **Guardian**, and **Other** only. | **"Relationship is required"** |
| Emergency Contact / Guardian Details | **Phone number** | Cond. | Phone Input | Mandatory if age is < 18; optional if age is >= 18. Must validate format against the selected country code. | **"Guardian phone number is required"** or **"Invalid phone number format"** |

### Button States
| Button | State | Condition |
| :--- | :--- | :--- |
| **Add Patient** | Disabled | If any mandatory field is empty or fails validation rules. |
| **Add Patient** | Enabled | If all mandatory fields (according to adult/minor rules) are filled and valid. |
| **Close (X)** | Enabled | Always enabled. |

## ⚠️ Special Rules
1. **Dynamic Form Layout**:
   - When **Date of birth** is entered and calculates to an age < 18:
     - The **Phone number** in the primary form is set to non-mandatory.
     - The **Emergency Contact** section changes its header to **Guardian Details** and becomes a mandatory section.
     - The fields **Name**, **Relationship**, and **Phone number** within the **Guardian Details** section become mandatory.
   - When **Date of birth** is entered and calculates to an age >= 18:
     - The **Phone number** in the primary form remains mandatory.
     - The emergency contact section remains labeled **Emergency Contact (optional)** and all its fields are optional.
2. **Relationship Dropdown Options and Restrictions**:
   - All possible dropdown values are: **Parent**, **Spouse**, **Sibling**, **Child**, **Friend**, **Guardian**, and **Other**.
   - For minor patients (age < 18), the dropdown options must restrict and display only: **Parent**, **Guardian**, and **Other**.
3. **Phone Number Country Dropdown Behavior**:
   - Defaults to India (**+91**) showing the Indian flag and country code.
   - User can click the flag/code prefix to open a searchable dropdown list of countries.
   - The dropdown list structure is:
     - **India** (at the top)
     - **United States** (USA)
     - **United Kingdom** (UK)
     - **United Arab Emirates** (UAE)
     - All other countries sorted alphabetically below UAE.
4. **Phone Number Validation**:
   - Validates based on the country code selected (e.g. exactly 10 digits for India).
