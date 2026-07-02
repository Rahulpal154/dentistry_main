---
name: usecase-writer
description: Creates use-cases for a given feature/workflow.
---
# Writing Style & Structure for Use Case Documents
This skill captures the preferred writing style and document structure for use case documents to write an usecase based on provide draft and screen wise flows.

## Document Structure
### Section ordering
Every use case document must contain the following sections in this exact order:

1. Title
2. Related Documents
3. User roles
4. Workflow
5. Validations
6. Status Logic *(include only if the use case involves status transitions)*
7. Specific Rules / Deletion Rules *(include only if applicable)*

Do NOT add sections that are not listed above. Do NOT reorder these sections. If a section does not apply, omit it entirely rather than leaving it empty.

### Heading hierarchy
- Use `#` (H1) for the document title only, following the format: `# 📝 Use case - <Feature Name>`.
- Use `##` (H2) for major section headers (Related Documents, User roles, Workflow, Validations, etc.).
- Use `###` (H3) for sub-steps in the workflow and sub-groups in Validations (e.g., Field Specifications, Button States).
- Use sentence case for all headings except for exact feature names.

### No horizontal rules
Do NOT use `---` horizontal rules between sections. The heading hierarchy provides sufficient visual separation.

### Cross-references between use cases
- Every use case must link to its predecessor and successor using **Prior step** and **Next step** in the Related Documents section.
- These links form a navigable chain across the entire user journey. If a link target does not yet exist, use `[](#)` as a placeholder — never leave it blank.

## Table Formatting

### Left-aligned columns only
Use `:---` (left-aligned) column separators for every column in every table, not `---` or `:---:`.

```markdown
| Column A | Column B | Column C |
| :--- | :--- | :--- |
| value | value | value |
```

No center-aligned or right-aligned columns are permitted. This applies to all tables in the document.

### Inline images
Specify the `width` and `height` attributes on all inline mockup images above workflow tables.

```markdown
<img src="..." width=800 height=500>
```

For smaller icons in text, use appropriate sizes like `width=15 height=15`.

### No empty tables
Every table must have at least one data row.

## Font Styling

### When to use each style

| Style | Usage | Markdown Syntax |
| :--- | :--- | :--- |
| **Bold** | UI element names (buttons, fields, screen titles, status chips), error messages, role names | `**CREATE SCREENING SITE**` |
| *Italic* | Secondary emphasis or placeholder notes | `*Optional*` |

### Emoji prefixes for section headers
Use the following emoji prefixes consistently across all use case documents:

| Emoji | Section |
| :--- | :--- |
| `📝` | Title |
| `🔗` | Related Documents |
| `👥` | User roles |
| `📜` | Workflow |
| `🪗` | Validations |
| `💡` | Status Logic |
| `⚠️` | Deletion Rules / Special Rules |

## Section-by-Section Guide

### Title
The title must follow the format `# 📝 Use case - <Feature Name>` and must clearly describe the specific feature covered.

### Related Documents
This section links to all documents and resources directly related to the use case.

Mandatory links:

| Link Type | Description |
| :--- | :--- |
| **Mockup** | Link to the Figma prototype or mockup screen. Add a small mockup icon before the text. |
| **Specification** | Link to the detailed functional specification document. |
| **Prior step** | Link to the use case that immediately precedes this one. |
| **Next step** | Link to the use case that follows this one. |

Example:
```markdown
## 🔗 Related Documents
- Mockup: <img src="..." width=15 height=15 > Mockup: [Link](...)
- 🗂️ Specification: [Link](...)
- ◀️ Prior step: [Previous Use Case](previous.md)
- ▶️ Next step: [](#)
```

### User roles
List every user role that interacts with this use case along with its description in a table.

| Column | Description |
| :--- | :--- |
| **Role** | The name of the user role (in bold). |
| **Description** | A brief explanation of the role's access and capabilities in this context. |

Example:
```markdown
## 👥 User roles
| Role | Description |
| :--- | :--- |
| **Country Administrator** | Full access to create and manage campaigns across all regions. |
```

### Workflow
The workflow describes the user journey step by step. Break the workflow into distinct steps using `###` headers.

For each step:
1. Provide a heading: `### Step <Number> — <Step Name>`
2. Include a representative mockup image immediately below the heading.
3. Provide a table detailing the actions and results.

Workflow Table Column structure:

| ID | Action | Result |
| :--- | :--- | :--- |

Column definitions:
- **ID**: Step numbering (e.g., 1.1, 1.2).
- **Action**: A clear, concise description of what the user does. Use bold for UI elements.
- **Result**: The exact system response or navigation outcome.

Example:
```markdown
### Step 1 — Accessing Screening Site List
<img src="../path/to/image.jpg" width=800 height=500>

| ID | Action | Result |
| :--- | :--- | :--- |
| 1.1 | Click on **Screening site** in the left-hand navigation menu. | The system opens the **Screening Sites** list view in a new browser tab. |
```

### Validations
This section documents every validation rule for input fields, form interactions, and button states.

Use `###` headers to group validations, such as `### Field Specifications` and `### Button States`.

#### Field Specifications Table
| Column | Description |
| :--- | :--- |
| **Field Group** | Logical grouping of fields (e.g., Basic Info, Dates, Location). |
| **Field** | Exact label as shown on the Figma screen (in bold). |
| **Mandatory** | `Yes (*)` or `No` or `Cond.` (Conditional). |
| **Type** | Free text, Date, Searchable Dropdown, Radio, etc. |
| **Rules** | Minimum/maximum character counts, cross-field logic, uniqueness, etc. |
| **Error Message** | Exact text displayed for validation failure scenarios (in bold quotes like **"Error message"**). |

#### Button States Table
| Column | Description |
| :--- | :--- |
| **Button** | Exact label of the button or icon name (in bold). |
| **State** | The state being described (e.g., Disabled, Enabled). |
| **Condition** | The rules that trigger this state. |

### Logic
Include this section if the feature involves states/statuses, logical calculations, for fetching values

| Column | Description |
| :--- | :--- |
| **Name** | The name of the status/field (in bold). |
| **Condition** | The exact logic . |

### Deletion Rules / Special Rules
Include any specific rules for deletion or complex business logic as an ordered list.

Example:
```markdown
## ⚠️ Deletion Rules
A screening site can **only** be deleted if:
1. The **To Date** has passed (Site is Closed).
2. **No patient screening data** is attached to the site.
Otherwise, the delete icon is disabled with a tooltip: **"Active sites with screening data cannot be deleted"**.
```

### Non Functional Specfication
Include this section only for non-functional specifications, 


## Critical Principles

### Strict alignment with Mockups
- The Mockup is the single source of truth. Every element, label, layout, and interaction described in the use case must match the screens exactly.
- Use the exact text from Mockups. Button labels, field names, and headings must be copied verbatim.

### Grammar
- Use full sentences in the Result column and in validation descriptions. Keep sentences short and direct.
- Use present tense for actions and results.

## Use Case Document Template

Use the following template as a starting point for every new use case document, Review `examples/` directory for samples of usecases. 

```markdown
# 📝 Use case - <Feature Name>

## 🔗 Related Documents
- Mockup: <img src="..." width=15 height=15 > Mockup: [Link](<Figma URL>)
- 🗂️ Specification: [Link](<URL>)
- ◀️ Prior step: [<Prior Use Case Name>](<filename.md>)
- ▶️ Next step: [](#)

## 👥 User roles
| Role | Description |
| :--- | :--- |
| **<Role Name>** | <Description> |

## 📜 Workflow

### Step 1 — <Step Name>
<img src="..." width=800 height=500>

| ID | Action | Result |
| :--- | :--- | :--- |
| 1.1 | <User action> | <System response> |

## 🪗 Validations

### Field Specifications
| Field Group | Field | Mandatory | Type | Rules | Error Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <Group> | **<Field Name>** | Yes (*) | <Type> | <Rule> | **"<Error message>"** |

### Button States
| Button | State | Condition |
| :--- | :--- | :--- |
| **<Button Name>** | Disabled | <Condition> |

## 💡 Logic
*(Include only if the use case involves status transitions. Otherwise, delete this section.)*
| Name | Condition |
| :--- | :--- |
| **<Status>** | <Condition> |

## ⚠️ Deletion Rules
*(Include only if applicable. Otherwise, delete this section.)*
```
