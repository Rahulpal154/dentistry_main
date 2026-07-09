# 📝 Use case - View Contract Details

## 🔗 Related Documents
- 🗂️ Specification: [Display comprehensive contract metrics](../Scope/2.1%20Display%20comprehensive%20contract%20metrics.md)
- 🗂️ Specification: Display machine-operator logs (Phase-2/Scope/2.2)
- ◀️ Prior step: [Contract List](contract-list.md)
- ▶️ Next step: [](#)

## 👥 User roles
| Role | Description |
| :--- | :--- |
| **Super Admin** | Full access to the View Contract Detail screen. Can view all contract metadata, performance metrics, allocation history, edit contract details, and navigate to linked Machine/Operator detail screens. |
| **Admin** | Can view all contract metadata, performance metrics, allocation history, edit contract details, and navigate to linked Machine/Operator detail screens. |
| **Supervisor** | Can view contract metadata, performance metrics, and allocation history for contracts assigned to them. Can navigate to linked Machine/Operator detail screens. |

## 📜 Workflow

### Step 1 — View contract detail
<img src="../Contract managment assets/view-contract-detail-top.png" width=800 height=500>

| ID | Action | Result |
| :--- | :--- | :--- |
| 1.1 | Click on a contract name link from the Contract list (or Supervisor Dashboard). | The system navigates to the **View Contract Detail** screen. The **← BACK TO CONTRACT LIST** link is displayed at the top. The **EDIT** button is displayed at the top-right for Super Admin and Admin only. |
| 1.2 | Review the **Contract Information** section. | Displays read-only fields: **LOA / Contract Name**, **Contract Allotted By**, **Primary Customer**, **Zone**, **Division**, **Supervisor**, **Contract Start Date**, **Contract Completion Date**, and **Status of Contract** (e.g., Active). |

### Step 2 — View Weld Performance Summary
<img src="../Contract managment assets/view-contract-detail-top.png" width=800 height=500>

| ID | Action | Result |
| :--- | :--- | :--- |
| 2.1 | Review the **Weld Performance Summary** section. | The section displays six metric cards: **Welds tested** (cumulative normal welds inspected), **Welds to be tested** (overall normal weld target), **Good** (normal welds passing quality standards), **Defective** (normal welds flagged as defective), **Test checks** (calibration/non-production test welds inspected), and **Avg/day** (average normal welds tested per day). |

### Step 3 — View Allocation History
<img src="../Contract managment assets/view-contract-detail-bottom.png" width=800 height=500>

| ID | Action | Result |
| :--- | :--- | :--- |
| 3.1 | Review the **Allocation History** section. | The section displays filter controls and a table tracking daily operator-machine activity. |
| 3.2 | Review the Allocation History table columns. | The table displays columns: **Date** ↕, **Operator** ↕, **Machine** ↕, **Section**, **Welds tested**, **Good**, **Defective**, **Test checks**, and **Reason**. |
| 3.3 | Review individual allocation rows. | Each row displays the date, operator name (clickable link in orange), machine ID (clickable link in orange), section, welds tested count, good count, defective count, test checks count, and reason text (or **--** if empty). |
| 3.4 | Click on an **Operator** name link (e.g., **Jitendra**). | The system navigates to the **View Operator Details** screen — for the selected operator. |
| 3.5 | Click on a **Machine** ID link (e.g., **Kalmar-1001-52kg**). | The system navigates to the **View Machine Details** screen — for the selected machine. |

### Step 4 — Filter Allocation History
<img src="../Contract managment assets/view-contract-detail-bottom.png" width=800 height=500>

| ID | Action | Result |
| :--- | :--- | :--- |
| 4.1 | Select a value from the **Operator** dropdown (default: All). | The Allocation History table is filtered to show only rows for the selected operator. |
| 4.2 | Select a value from the **Machine** dropdown (default: All). | The Allocation History table is filtered to show only rows for the selected machine. |
| 4.3 | Select a date in the **From** date picker (dd-mm-yyy). | The Allocation History table is filtered to show only rows on or after the selected date. |
| 4.4 | Select a date in the **To** date picker (dd-mm-yyy). | The Allocation History table is filtered to show only rows on or before the selected date. |
| 4.5 | Click the **RESET FILTER** button. | All Allocation History filters are cleared and the table reverts to showing all rows. |
| 4.6 | Apply multiple filters simultaneously. | The table is filtered based on the intersection of all active filters. |

### Step 5 — Sort Allocation History
<img src="../Contract managment assets/view-contract-detail-bottom.png" width=800 height=500>

| ID | Action | Result |
| :--- | :--- | :--- |
| 5.1 | Click the **Date** column header. | The system sorts the Allocation History table by **Date**. The sort arrow indicator updates. |
| 5.2 | Click the **Operator** column header. | The system sorts the table by **Operator** name. |
| 5.3 | Click the **Machine** column header. | The system sorts the table by **Machine** ID. |

### Step 6 — Pagination
<img src="../Contract managment assets/view-contract-detail-bottom.png" width=800 height=500>

| ID | Action | Result |
| :--- | :--- | :--- |
| 6.1 | Review the pagination controls below the Allocation History table. | The bottom of the table displays: **Rows per page** dropdown (default: 25), current range indicator (e.g., **1–25 of 36**), and pagination arrows (first, previous, next, last). |
| 6.2 | Change the **Rows per page** value. | The table updates to display the selected number of rows per page. |
| 6.3 | Click the next page arrow. | The table displays the next set of rows. The range indicator updates. |

### Step 7 — Edit contract details
<img src="../Contract managment assets/view-contract-detail-top.png" width=800 height=500>

| ID | Action | Result |
| :--- | :--- | :--- |
| 7.1 | _(Super Admin and Admin)_ Click the **EDIT** button at the top-right of the View Contract Detail screen. | The system navigates to the **Edit Contract** screen with the contract fields pre-populated. |

### Step 8 — Navigate back
<img src="../Contract managment assets/view-contract-detail-top.png" width=800 height=500>

| ID | Action | Result |
| :--- | :--- | :--- |
| 8.1 | Click the **← BACK TO CONTRACT LIST** link. | The system navigates back to the Contract list (or Supervisor Dashboard). |

## 🪗 Validations

### Field Specifications
| Field Group | Field | Mandatory | Type | Rules | Error Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Allocation History Filters | **Operator** | No | Dropdown | Single select. Lists all operators allocated to the contract. Default value: **All**. | N/A |
| Allocation History Filters | **Machine** | No | Dropdown | Single select. Lists all machines allocated to the contract. Default value: **All**. | N/A |
| Allocation History Filters | **From** | No | Date Picker | Filters rows on or after the selected date. Format: dd-mm-yyy. | N/A |
| Allocation History Filters | **To** | No | Date Picker | Filters rows on or before the selected date. Format: dd-mm-yyy. | N/A |

`Avg Normal Welds per Day = Total Normal Welds Tested ÷ Number of Days`

### Button States
| Button | State | Condition |
| :--- | :--- | :--- |
| **← BACK TO CONTRACT LIST** | Enabled | Always enabled on the View Contract Detail screen. |
| **EDIT** | Enabled | Visible and enabled for Super Admin and Admin only. Not visible to Supervisor. |
| **RESET FILTER** | Enabled | Always enabled in the Allocation History section. Clears all filters. |

## ⚠️ Special Rules
1. **Weld Performance Summary metrics**: The six cards (**Welds tested**, **Welds to be tested**, **Good**, **Defective**, **Test checks**, **Avg/day**) display cumulative values calculated from all submitted reports associated with the contract.
2. **Hyperlink navigation**: Clicking an **Operator** name in the Allocation History navigates to the **View Operator Details** screen. Clicking a **Machine** ID navigates to the **View Machine Details** screen.
3. **Reason column**: Displays the mandatory 100-character free-text justification submitted by the operator when the daily weld target was not met. Shows **--** if no reason was provided (target was met).
4. **Allocation History table**: Tracks daily activity at the intersection of operators, machinery, and production output. Each row represents one operator-machine pair for a specific date.
5. **Edit button visibility**: The **EDIT** button is visible to Super Admin and Admin only on the View Contract Detail screen.