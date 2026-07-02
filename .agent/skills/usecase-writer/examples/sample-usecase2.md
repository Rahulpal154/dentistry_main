# 📝 Use case - Machine Dashboard

## 🔗 Related Documents
- Mockup: <img src="https://user-images.githubusercontent.com/89390233/223328679-a98bc301-d68b-4d35-b766-9ba6194619c0.png" width=15 height=15 > Mockup: [Link](https://www.figma.com/design/XCGeyy5YQqGfbMOE8oracF/Vandhana-2.01?node-id=1186-2197&t=M4fauVQi3B2NDyL3-1)
- Prototype: [Link](https://www.figma.com/proto/XCGeyy5YQqGfbMOE8oracF/Vandhana-2.01?node-id=1186-3126&viewport=233%2C81%2C0.12&t=M4fauVQi3B2NDyL3-0&scaling=scale-down&content-scaling=fixed&starting-point-node-id=1186%3A3126)
- 🗂️ Specification: [Machine Column Layout & Sorting Update](../Scope/4.1%264.2%20%20Machine%20Column%20layout%20%26%20sorting%20update.md)
- ◀️ Prior step: [](#)
- ▶️ Next step: [Register New Machine](./add-new-machine.md)

## 👥 User roles
| Role | Description |
| :--- | :--- |
| **Super Admin** | Role with full access to view the machine list, apply filters, perform searches, use interactive sorting, and navigate to register a new machine or view machine details. |
| **Admin** | Role with full access to view the machine list, apply filters, perform searches, use interactive sorting, and navigate to register a new machine or view machine details. |
| **Supervisor** | Role with view-only access to the machine dashboard, search, filter, and view details, but without permission to register new machines. |

## 📜 Workflow

### Step 1 — Navigate to Machine Dashboard screen
<img src="../Machine mock assets/machine-list.png" width=800 height=400 >

| ID | Action | Result |
| :--- | :--- | :--- |
| 1.1 | Click on **Machine management** from side navigation bar. | The user navigates to the **Machine Dashboard** screen, displaying the list of all registered machines. |

### Step 2 — Filter, search, and sort machine list
<img src="../Machine mock assets/machine-list.png" width=800 height=400 >

| ID | Action | Result |
| :--- | :--- | :--- |
| 2.1 | Select option from **Machine Allocation Status** filter dropdown. | The system filters the list to show only machines matching the selected status (**All**, **Allocated**, or **Unallocated**). |
| 2.2 | Enter search query in **Search** bar. | The system displays only machines with matching Machine ID or machine model. |
| 2.3 | Select option from **Certification Status** filter dropdown. | The system filters the list to show only machines matching the selected certification status (**All**, **Active**, **Expired**, or **Expiring Soon**). |
| 2.4 | Select a contract from the **Contract** filter dropdown. | The system filters the list to show only machines allocated to the selected contract. |
| 2.5 | Click on any column header in the machine list data table. | The system toggles the sorting of the table rows based on the clicked column in ascending or descending order. |
| 2.6 | Click on any **Machine ID** link in the table. | The user navigates to the **View Machine Details** screen for that machine. |

### Step 3 — Navigate to Register New Machine screen (Super Admin / Admin only)
<img src="../Machine mock assets/machine-list.png" width=800 height=400 >

| ID | Action | Result |
| :--- | :--- | :--- |
| 3.1 | Click on **ADD** button. | The user navigates to the **Register New Machine** screen. |

## 🪗 Validations

### Field specifications
| Field Group | Field | Mandatory | Type | Rules | Error Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Filters | **Search** | No | Search Bar | Interactive text field. Filters list by **Machine ID** or machine model. | N/A |
| Filters | **Machine Allocation Status** | No | Dropdown | Options: **All**, **Allocated**, **Unallocated**. Default is **All**. | N/A |
| Filters | **Certification Status** | No | Dropdown | Options: **All**, **Active**, **Expired**, **Expiring Soon**. Default is **All**. | N/A |
| Filters | **Contract** | No | Dropdown | Options: **All** and all registered contracts. Default is **All**. If query yields no matches, display **"No result found"** in list. | N/A |
| Data Table | **S.No.** | Yes (*) | Number | Sequential row number. | N/A |
| Data Table | **Machine ID** | Yes (*) | Link | Text combination: `[Manufacturer][Machine Unique Serial Number]-[Weight Category]`. Click navigates to the details view. | N/A |
| Data Table | **Machine Allocation Status** | Yes (*) | Text | Displays machine status: **Allocated** or **Unallocated**. | N/A |
| Data Table | **Contract** | Yes (*) | Text | Name of the contract. Displays hyphen (**-**) if unallocated. | N/A |
| Data Table | **Operator** | Yes (*) | Text | Name of the operator. Displays hyphen (**-**) if unallocated. | N/A |
| Data Table | **Machine Service Status** | Yes (*) | Text | Displays status: **Serviceable** or **Non Serviceable**. | N/A |
| Data Table | **Certification Status** | Yes (*) | Status Chip | Displays certification status: **Active** (more than 2 months left), **Expiring Soon** (exactly 2 months or less remaining), or **Expired** (0 days remaining). | N/A |
| Pagination | **Items per page** | No | Dropdown | Options to change items displayed per page. Default is 25. Filter and pagination states must be preserved on backward/forward navigation. | N/A |

### Table sorting
| Column | Sort Behavior | Sorting Rule |
| :--- | :--- | :--- |
| **S.No.** | Interactive | Sorts sequentially by row number. |
| **Machine ID** | Interactive | Sorts by manufacturer and the 4-digit unique serial number. **Default Sort Order** is ascending by the machine's serial number. |
| **Machine Allocation Status** | Interactive | Sorts alphabetically. |
| **Contract** | Interactive | Sorts alphabetically. |
| **Operator** | Interactive | Sorts alphabetically. |
| **Machine Service Status** | Interactive | Sorts alphabetically. |
| **Certification Status** | Interactive | Sorts by certification status severity or alphabetically. |

### Button states
| Button | State | Condition |
| :--- | :--- | :--- |
| **ADD** | Enabled | For **Super Admin** and **Admin** roles. |
| **ADD** | Hidden | For **Supervisor** role. |