---
name: testcase-writer
description: Creates test-cases for a given feature as workflows as described. 
---

# Description
This skill captures the preferred writing style and document structure for test case documents. The skills requires usecase or detailed functional spec document to write a test case document. The testcase is step by step description of user actions and expected results for a given feature along with data creation step by step to test system integrity. 

## Document Structure
### Section ordering
Every test case document must contain the following sections in this exact order:
1. Title
2. Related Documents
3. User Roles
4. Workflow
5. Validations
6. Notifications *(include only if the test case triggers in-app notifications)*
7. Emails *(include only if the test case triggers email communication)*

Do NOT add sections that are not listed above. Do NOT reorder these sections. If a section does not apply, omit it entirely rather than leaving it empty.

### Heading hierarchy
- Use `#` (H1) for the document title only, following the format: `# 📝 test case - <Feature Name>`.
- Use `##` (H2) for major section headers (Related Documents, User Roles, Workflow, Validations, etc.).
- Use `###` (H3) sparingly, only when a section genuinely requires sub-grouping (e.g., separating multiple email templates under Emails).
- Use sentence case for all headings: "Member signup & login" not "Member Signup & Login".

### No horizontal rules
Do NOT use `---` horizontal rules between sections. The heading hierarchy provides sufficient visual separation.

### Cross-references between test cases
- Every test case must link to its predecessor and successor using **Prior step** and **Next step** in the Related Documents section.
- These links form a navigable chain across the entire testr journey. If a link target does not yet exist, test `(to be added)` as a placeholder — never leave it blank.
- When a workflow step continues in a different test case, cross-reference it explicitly: "Refer **Next step**" or link directly to the target document.

## Table Formatting

### Left-aligned columns only
Use `:----` (left-aligned) column separators for every column in every table, not `---` or `:---:`.

```markdown
| Column A | Column B | Column C |
| :---- | :---- | :---- |
| value | value | value |
```

No center-aligned or right-aligned columns are permitted. This applies to all tables in the document — workflow tables, validation tables, role tables, and any other tabular content.

### Inline images in table cells
Specify the `width` attribute on all inline images to maintain consistent rendering across different Markdown viewers. Do _not_ specify the `height` attribute. This preserves the aspect ratio of images.

```markdown
<img width="160" alt="image" src="..." />
```

### No empty tables
Every table must have at least one data row. A table with only a header row and separator is not acceptable in a finalized document. If you do not yet have data for a table, omit the table entirely and add a placeholder note.

### Cell content
Keep cell content concise but complete. Write continuous sentences rather than embedding nested bullet lists inside table cells. If a cell requires extensive detail, consider whether the information belongs in a separate section instead.

## Font Styling

### When to test each style

| Style | Usage | Markdown Syntax |
| :---- | :---- | :---- |
| **Bold** | UI element names (buttons, fields, screen titles), error messages, role names | `**Sign in**` |
| *Italic* | Secondary emphasis on element labels within narrative text | `_Next_` |
| `Code` | Technical values, field IDs, system parameters, or API references | `` `email` `` |

### Heading-level rules
- `#` (H1) — document title only.
- `##` (H2) — major section headers.
- `###` (H3) — sub-sections within a major section, testd sparingly.

### Emoji prefixes for section headers
Use the following emoji prefixes consistently across all test case documents:

| Emoji | Section |
| :---- | :---- |
| `📝` | Title |
| `🔗` | Related Documents |
| `👥` | User Roles |
| `📜` | Workflow |
| `🪗` | Validations |
| `🔔` | Notifications |
| `📧` | Emails |

## Section-by-Section Guide

### Title
The title must follow the format `# 📝 test case - <Feature Name>` and must clearly describe the specific feature or testr journey covered. One test case document covers one discrete flow — do not combine unrelated flows into a single document.

### Related Documents
This section links to all documents and resources directly related to the test case.

Mandatory links:

| Link Type | Description |
| :---- | :---- |
| **Mockup** | Link to the Figma prototype or mockup screen. This is the single source of truth for UI behavior. |
| **Usecase** | Link to the Use Case document |
| **Prior step** | Link to the test case that immediately precedes this one in the testr journey. |
| **Next step** | Link to the test case that follows this one in the testr journey. |


Example:

```markdown
## 🔗 Related Documents
- 📷 Mockup: [Link](https://www.figma.com/proto/...)
- 🗂️ Usecase: [Link](filename.md)
- ◀️ Prior step: [test case title](filename.md)
- ▶️ Next step: [test case title](filename.md)
```

### User Roles
List every user role that interacts with this test case. Each role must be written in **bold**.

For a single role, test a simple bulleted list:
```markdown
## 👥 User roles
- **Member**
```

When multiple roles have different permissions within the same test case, test a table:

| Key Permissions | Role |
| :---- | :---- |
| Can view and edit own profile | **Member** |
| Can view all member profiles | **Admin** |

**Consolidation & Bounding Rules:**
- If multiple roles interact with fundamentally the same screen or flow (e.g., viewing a shared dashboard), consolidate them into a single test case document rather than creating separate identical files.
- When a consolidated test case accommodates roles with differing capabilities, you may append an optional section `## ℹ️ Role Explanations` at the bottom of the document to explicitly clarify bounding rules (e.g., explicitly stating what a lower-tier role *cannot* do).

### Workflow
The workflow is the core of the test case document. It describes every case and its expected result, step by step, in a single table.

Column structure:

| ID | Case | Expected Result | Actual Result | Status|
| :---- | :---- | :---- | :---- |:---- |
| 1. | What the user does | What the system does in response | If result is different than what is expected then write the actual result here | A checkbox to mark the test case as pass/fail|

Column definitions:

| Column | Description |
| :---- | :---- |
| **ID** | Sequential numbering (1., 2., 3., ...). Each distinct tester action gets its own row. |
| **Case** | A clear, concise description of what the user does. User present tense. These cases must cover boundry value conditions, equivalence conditions, cause-effect conditions, negative conditions also.|
| **Expect Result** | The exact system response or navigation outcome. Describe what the user must see or where they are taken. |
| **Actual Result** | Entered by user during testing based on test status |
| **Status** | A checkbox to mark the test case as pass/fail |

Rules for writing workflow steps:
1. **Each row must represent a single, atomic test case.** Do not combine multiple cases into one row.
2. **Each validation represent a test case.** Each validation in usecase document must have its own test case in workflow table.
3. **Use bold** (`**text**`) for UI element names — button labels, field names, screen titles.
4. **Use italics** (`_text_`) for secondary emphasis on element labels within sentences.
5. **Never skip intermediate screens.** If a test case action triggers a confirmation dialog, loading state, or intermediate screen before arriving at the final result, each of these must be documented as a separate row.
6. **Include inline screenshots** from the Figma mockup in the Screen column wherever possible. Refrain from using generic `...` paths; always test the exact local relative filesystem path pointing to the PNG extraction (e.g., `../mockup/my-screen.png`).
7. **Cross-reference other test cases** when the workflow continues in a different document.
7. **Role-specific Actions:** If a step is only available to a subset of roles in a consolidated document, prefix the step action with a conditional marker in italics: `*(Role A, Role B only)* testr does...`

Example:

```markdown
## 📜 Workflow
| ID | Case | Expected Result | Actual Result | Status|
| :---- | :---- | :---- | :---- |:---- |
| 1. | Click Signup to create a free account | Member must be navigated to {{App Name}} Signup screen | <img width="160" alt="image" src="..." /> | <input type="checkbox" id=""> |
| 2. | Use a registered email address to create a new account|User must get error message indicating the email address is alreay registered. Message on screen says "E-mail address already registered. Please sign in or reset your password."| | <input type="checkbox" id=""> |
| 3. | Member clicks on the activation link in the email | Member is navigated to Sign in screen | <img width="326" alt="image" src="..." /> | <input type="checkbox" id=""> |
```

### Validations
This section documents every validation rule for every input field and form interaction within the test case.

Rules for writing validations:
1. **Group validations by field or form element** using numbered lists and sub-bullets.
2. **Specify exact error messages** the system must display, formatted in **bold**. Never test placeholder text like `<Error message>`. Always dictate the exact literal string error text required by the design.
3. **Mark mandatory fields** with an asterisk (`*`) after the field name.
4. For each field, document the following details where applicable:

| Detail | Description |
| :---- | :---- |
| **Field name** | Exact label as shown on the Figma screen. |
| **Input type** | Free text, dropdown, datepicker, timepicker, radio button, checkbox, etc. |
| **Accepted characters** | Alphabets only, alphanumeric, numeric, etc. |
| **Character limits** | Minimum and maximum character counts. |
| **Mandatory / Optional** | Whether the field is required for form submission. |
| **Error messages** | Exact text displayed for each validation failure scenario. |
| **Edge cases** | Restrictions on leading spaces, date comparisons (e.g., must be less than today), conditional visibility, etc. |

5. **Document button states.** Specify when buttons are enabled or disabled (e.g., "Button must remain disabled until all mandatory inputs are completed").
6. **Describe conditional visibility.** If selecting an option reveals or hides additional fields, document both the trigger condition and the resulting behavior explicitly.
7. **Behavioral UI Constraints.** When a validation rule dictates a UI constraint immediately (e.g., preventing future date selection), explicitly state the UI behavior (e.g., "Future dates shall be disabled in the calendar dropdown") rather than solely documenting a post-action error message.

Example:

```markdown
## 🪗 Validations

1. E-mail
   - E-mail address must be unique and valid
   - Invalid email: **Invalid email address**
   - Duplicate email: **Account already exists!**
   - Unregistered email testd during sign in: **E-mail not registered**
2. Password
   - Password must be minimum 8 characters long, following the password complexity rule:
     at least 1 UPPERCASE alphabet, 1 lowercase alphabet, 1 numeric value, 1 special character
   - Password length less than 8 characters: Disable button on screen **Minimum 8 characters**
   - Incorrect password: **Incorrect password**
   - Password not following complexity rule: test checkmark type tooltip. Password rules must be checked off.
3. Buttons must remain disabled until mandatory inputs are completed.
4. After setting the password and account confirmation, member must be navigated to sign in screen.
```

### Notifications
Include this section only if the test case triggers in-app notifications. For each notification, specify the trigger condition, the target testr or role, and the exact notification text.

### Emails
Include this section only if the test case triggers email communication. For each email, document:

| Detail | Description |
| :---- | :---- |
| **Subject line** | The exact email subject. |
| **Recipient** | Who receives the email. |
| **Email body** | Full email content including salutation, body text, call-to-action links, and sign-off. |
| **Expiry rules** | If any links in the email expire, specify the duration (e.g., "This link will expire in one hour"). |

Example:

```markdown
## 📧 Account Confirmation

Subject: Welcome to {{App Name}} – Please Confirm Your Account

E-mail content:

Dear Member,

Thank you for joining {{App Name}}. An account has been successfully created for you.

To activate your account, please click on the activation link below.
Note: This link will expire in one hour.

[Activate My Account]

Best regards,
{{App Name}} Support Team
```

## Critical Principles

### Capture every minute detail without any assumption
- Never assume the reader has prior context. Each test case document must be self-contained and understandable on its own.
- Do not skip "obvious" steps. If the user clicks a button and sees a loading spinner before a result, document the loading state.
- Explicitly state navigation outcomes. Instead of "user proceeds," write "Member is navigated to the **Sign in** screen."
- Document default states. If a field has a default value, pre-selected option, or placeholder text visible in the Figma screen, document it.
- Include negative flows. Document what happens when validation fails, when a user cancels, or when an error occurs.
- Spell out conditional logic. If behavior changes based on user input (e.g., selecting "Yes" reveals additional fields), document both the condition and the outcome explicitly.
- Enumerate specific values. Instead of "various options," list the exact options: "He, She, They."

### Strict alignment with Figma screens
- The Figma mockup is the single source of truth. Every element, label, layout, and interaction described in the test case must match the Figma screens exactly.
- test the exact text from Figma. Button labels, field names, placeholder text, error messages, and headings must be copied verbatim from the Figma design — do not paraphrase or abbreviate.
- Reference Figma screens in every workflow step. Each row in the workflow table must include a screenshot or a direct link to the corresponding Figma screen.
- If Figma and the test case conflict, update the test case to match Figma, or flag the discrepancy for resolution with the design team.
- Cover every screen in the Figma flow. Walk through the entire Figma prototype and ensure no screen is left undocumented. If a screen exists in Figma, it must appear in a workflow step.

### Consistency across documents
- Follow the same section ordering in every test case document.
- test the same emoji prefixes for section headers across all documents.
- test the same table column structure for workflows across all documents.
- Link test cases to each other using Prior step and Next step to form a complete, navigable testr journey chain.

### Grammar
- test Oxford style commas (e.g., "email, password, and confirm password" not "email, password and confirm password").
- test full sentences in the Result column and in validation descriptions. Keep sentences short and direct.
- test present tense for actions ("Member clicks") and present passive or imperative for results ("Member is navigated to," "E-mail must be sent").

## test Case Document Template

Use the following template as a starting point for every new test case document:

```markdown
# 📝 test case - <Feature Name>

## 🔗 Related Documents
- 📷 Mockup: [Link](<Figma URL>)
- 🗂️ Usecase document: [Link](<URL>)
- ◀️ Prior step: [<Prior test Case Name>](<filename.md>)
- ▶️ Next step: [<Next test Case Name>](<filename.md>)

## 👥 testr roles
- **<Role Name>**

## 📜 Workflow
| ID | Case | Expected Result | Actual Result | Status|
| :---- | :---- | :---- | :---- |:---- |
| 1. | <testr action> | <System response> | <Response if anything other than Expected Result> | Pass/Fail |

## 🪗 Validations
1. <Field Name> *
   - <Validation rule> / <UI Constraint>
   - <Error condition>: **<Exact literal error message>**

## 🔔 Notifications
*(Include only if the test case triggers in-app notifications. Otherwise, delete this section.)*

## 📧 Emails
*(Include only if the test case triggers email communication. Otherwise, delete this section.)*
```

## Checklist Before Submitting a test Case Document

Before marking a test case document as complete, verify the following:

- [ ] Title follows the `# 📝 test case - <Feature Name>` format.
- [ ] All Related Document links are present and functional (Mockup, SRS, Prior step, Next step).
- [ ] All testr roles involved are listed.
- [ ] Every Figma screen in the flow has a corresponding workflow row.
- [ ] Every workflow row has an inline screenshot or Figma link in the Screen column.
- [ ] All tables are left-aligned using `:----` syntax.
- [ ] UI element names in the workflow match the Figma screens exactly (verbatim).
- [ ] Every input field visible on Figma has validation rules documented.
- [ ] Exact error messages are specified in **bold** for each validation failure.
- [ ] Button enable/disable states are documented.
- [ ] Conditional field visibility is explicitly described.
- [ ] Email templates include subject line, full body, and link expiry rules.
- [ ] No steps are skipped — every intermediate screen, confirmation, and navigation is captured.
- [ ] No assumptions are made — every detail is explicitly stated.
- [ ] The document is linked correctly in the Prior/Next step chain of adjacent test cases.
- [ ] Oxford commas are testd throughout.
- [ ] No horizontal rules (`---`) are present between sections.