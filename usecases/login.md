# 📝 Use case - Login

## 🔗 Related Documents
- Mockup: <img src="../mock-assets/login-mobile-number-input.png" width=15 height=15 > Mobile Input Mockup: [login-mobile-number-input.png](../mock-assets/login-mobile-number-input.png)
- Mockup: <img src="../mock-assets/otp-entry-screen.png" width=15 height=15 > OTP Entry Mockup: [otp-entry-screen.png](../mock-assets/otp-entry-screen.png)
- ◀️ Prior step: [](#)
- ▶️ Next step: [Patient List View](./patient-list-view.md)

## 👥 User roles
| Role | Description |
| :--- | :--- |
| **Doctor** | A registered doctor accessing the patient records system. |

## 📜 Workflow

### Step 1 — Mobile number entry
<img src="../mock-assets/login-mobile-number-input.png" width=360 height=800>

| ID | Action | Result |
| :--- | :--- | :--- |
| 1.1 | Enter digits in the **Phone number** input field. | The field displays the entered digits. |
| 1.2 | Enter exactly 10 digits in the **Phone number** input field. | The system validates the entry and enables the **Get OTP** button. |
| 1.3 | Click on the **Get OTP** button. | The system checks if the phone number is registered. |
| 1.4 | System confirms the phone number is registered. | The system sends a 6-digit verification code via SMS and navigates to the **Enter verification code** screen (Step 2). |
| 1.5 | System detects the phone number is not registered. | The system displays the error message **"User not registered"** below the **Phone number** input field. The user remains on the current screen. |

### Step 2 — OTP verification
<img src="../mock-assets/otp-entry-screen.png" width=360 height=800>

| ID | Action | Result |
| :--- | :--- | :--- |
| 2.1 | View the OTP verification screen. | A 30-second countdown timer starts automatically and the **Resend OTP** button is disabled. |
| 2.2 | Enter digits into the 6 verification code input boxes. | The input boxes display the entered digits, and the system enables the **Submit** button once all 6 boxes are filled. |
| 2.3 | Click on the **Submit** button after entering the correct OTP. | The system authenticates the user and navigates them to the landing dashboard. |
| 2.4 | Click on the **Submit** button after entering an incorrect OTP. | The system displays the error message **"Invalid OTP"** (or appropriate message for wrong OTP) and keeps the user on the current screen. |
| 2.5 | Click on the **Resend OTP** button after the 30-second countdown timer expires. | The system resends the 6-digit verification code via SMS, resets the 30-second countdown timer, and disables the **Resend OTP** button again. |
| 2.6 | Click on the **← phone number** link. | The system navigates the user back to the Mobile number entry screen (Step 1). |

## 🪗 Validations

### Field Specifications
| Field Group | Field | Mandatory | Type | Rules | Error Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Mobile number entry | **Phone number** | Yes (*) | Number | Must be exactly 10 digits. | **"User not registered"** |
| OTP verification | **Verification code** | Yes (*) | Number | 6 separate boxes, each accepting a single digit. | **"Invalid OTP"** |

### Button States
| Button | State | Condition |
| :--- | :--- | :--- |
| **Get OTP** | Disabled | If the **Phone number** input field has fewer or more than 10 digits, or is empty. |
| **Get OTP** | Enabled | If the **Phone number** input field has exactly 10 digits. |
| **Submit** | Disabled | If the 6 OTP input boxes are not all filled. |
| **Submit** | Enabled | If all 6 OTP input boxes are filled. |
| **Resend OTP** | Disabled | During the active 30-second countdown timer. |
| **Resend OTP** | Enabled | Once the 30-second countdown timer reaches 0. |
| **← phone number** | Enabled | Always enabled on the OTP verification screen. |

## ⚠️ Special Rules
1. **Countdown Timer**: The countdown timer must count down from 30 to 0 and show the remaining time (e.g. **"Resend OTP in 30s"**) next to or within the **Resend OTP** button.
2. **Auto-Focus and Auto-Tab**: Upon entering the OTP verification screen, focus must auto-target the first box. When a digit is entered, focus must auto-tab to the next box. Pressing backspace must move the focus to the previous box.
3. **SMS Gateway Trigger**: SMS verification messages are only triggered upon clicking **Get OTP** (with a registered number) or clicking **Resend OTP**.
