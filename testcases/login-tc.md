# 📝 test case - Login

## 🔗 Related documents
- 📷 Mockup: [Mobile Input Mockup](../mock-assets/login-mobile-number-input.png) | [OTP Entry Mockup](../mock-assets/otp-entry-screen.png)
- 🗂️ Usecase document: [Login](../usecases/login.md)
- ◀️ Prior step: (to be added)
- ▶️ Next step: [Patient list view](patient-list-view.md)

## 👥 User roles
- **Doctor**

## 📜 Workflow
| ID | Case | Expected Result | Actual Result | Status |
| :---- | :---- | :---- | :---- | :---- |
| 1. | Open the application and view the **Login** screen | The **Phone number** input field is empty and focused by default. The **Get OTP** button is disabled. | | <input type="checkbox" id=""> |
| 2. | Try to type non-numeric characters in the **Phone number** input field | The field rejects non-numeric characters and remains empty. | | <input type="checkbox" id=""> |
| 3. | Enter fewer than 10 digits (e.g., 9 digits) in the **Phone number** input field | The field displays the entered digits, and the **Get OTP** button remains disabled. | | <input type="checkbox" id=""> |
| 4. | Enter exactly 10 digits of a phone number that is not registered | The field displays the entered digits, and the **Get OTP** button becomes enabled. | | <input type="checkbox" id=""> |
| 5. | Click on the **Get OTP** button with an unregistered phone number | The system checks the database, detects the phone number is not registered, and displays the error message **User not registered** below the **Phone number** input field. The user remains on the **Login** screen. | | <input type="checkbox" id=""> |
| 6. | Enter exactly 10 digits of a registered doctor's phone number | The field displays the entered digits, and the **Get OTP** button becomes enabled. | | <input type="checkbox" id=""> |
| 7. | Click on the **Get OTP** button with a registered phone number | The system confirms the phone number is registered, triggers the SMS gateway to send a 6-digit verification code, and navigates the user to the **Enter verification code** screen. | | <input type="checkbox" id=""> |
| 8. | View the **Enter verification code** screen | A 30-second countdown timer starts automatically, the **Resend OTP** button is disabled, and the cursor focus auto-targets the first verification code input box. | | <input type="checkbox" id=""> |
| 9. | Enter digits in the verification code boxes | The input boxes display the entered digits, and focus auto-tabs to the next box upon each entry. The **Submit** button remains disabled. | | <input type="checkbox" id=""> |
| 10. | Press backspace in a verification code input box | The digit is deleted, and the focus moves to the previous box. | | <input type="checkbox" id=""> |
| 11. | Enter exactly 6 digits of an incorrect OTP | The input boxes display the digits, and the **Submit** button becomes enabled. | | <input type="checkbox" id=""> |
| 12. | Click on the **Submit** button with an incorrect OTP | The system displays the error message **Invalid OTP**, clears the input boxes, and keeps the user on the **Enter verification code** screen. | | <input type="checkbox" id=""> |
| 13. | Try to click the **Resend OTP** button while the 30-second countdown timer is active | The button remains disabled and does not trigger any action. | | <input type="checkbox" id=""> |
| 14. | Wait for the countdown timer to reach 0 | The timer stops, and the **Resend OTP** button becomes enabled. | | <input type="checkbox" id=""> |
| 15. | Click on the **Resend OTP** button | The system resends the 6-digit verification code via SMS, restarts the 30-second countdown timer, and disables the **Resend OTP** button. | | <input type="checkbox" id=""> |
| 16. | Click on the **← phone number** link | The system navigates the user back to the **Login** screen, keeping the previously entered phone number in the input field. | | <input type="checkbox" id=""> |
| 17. | Enter exactly 6 digits of the correct OTP on the verification screen | The input boxes display the digits, and the **Submit** button becomes enabled. | | <input type="checkbox" id=""> |
| 18. | Click on the **Submit** button with the correct OTP | The system authenticates the **Doctor** and navigates them to the landing dashboard (**Patient list view**). | | <input type="checkbox" id=""> |

## 🪗 Validations

1. **Phone number***
   - Input type: Numeric
   - Accepted characters: Digits only (0-9)
   - Character limits: Exactly 10 digits
   - Mandatory / Optional: Mandatory
   - Error messages: **User not registered** (displayed if the entered 10-digit number is not registered in the system)
   - UI Constraints / Edge cases: Non-numeric inputs must be blocked. Input must be capped at 10 digits.

2. **Verification code***
   - Input type: 6 separate boxes, each accepting a single numeric digit
   - Accepted characters: Digits only (0-9)
   - Character limits: 1 digit per box (6 digits total)
   - Mandatory / Optional: Mandatory
   - Error messages: **Invalid OTP** (displayed on screen if the entered OTP is incorrect)
   - UI Constraints / Edge cases: Focus must auto-target the first box when the screen is viewed. Focus must auto-tab to the next box upon digit entry. Pressing backspace must move focus to the previous box.

3. Button States
   - **Get OTP**: Disabled by default; becomes enabled only when the **Phone number** input has exactly 10 digits.
   - **Submit**: Disabled by default; becomes enabled only when all 6 verification code input boxes are filled.
   - **Resend OTP**: Disabled by default during the 30-second countdown timer (which displays **"Resend OTP in 30s"** or remaining seconds). Enabled once the timer reaches 0.
   - **← phone number**: Always enabled on the OTP verification screen.

4. Countdown Timer
   - The countdown timer must count down from 30 to 0 and show the remaining time (e.g. **"Resend OTP in 30s"**) next to or within the **Resend OTP** button.
