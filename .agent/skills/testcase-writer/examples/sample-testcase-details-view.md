# 📝 test case - View contract details

## 🔗 Related documents
- 📷 Mockup: [Link](#)
- 🗂️ Usecase document: [Link](../Usecases/view-contract-details.md)
- ◀️ Prior step: [Contract list](contract-list.md)
- ▶️ Next step: (to be added)

## 👥 User roles
| Key permissions | Role |
| :---- | :---- |
| Full access to the View Contract Detail screen. Can view all contract metadata, performance metrics, allocation history, edit contract details, and navigate to linked Machine/Operator detail screens. | **Super Admin** |
| Can view all contract metadata, performance metrics, allocation history, edit contract details, and navigate to linked Machine/Operator detail screens. | **Admin** |
| Can view contract metadata, performance metrics, and allocation history for contracts assigned to them. Can navigate to linked Machine/Operator detail screens. Cannot edit contract details. | **Supervisor** |

## 📜 Workflow
| ID | Case | Expected Result | Actual Result | Status |
| :---- | :---- | :---- | :---- | :---- |
| 1. | Click on a contract name link from the Contract list | The system navigates to the **View Contract Detail** screen. The **← BACK TO CONTRACT LIST** link is displayed at the top. | | Pass |
| 2. | *(Supervisor)* Click on a contract name link from the Supervisor Dashboard | The system navigates to the **View Contract Detail** screen. The **← BACK TO CONTRACT LIST** link is displayed at the top. | | Pass |
| 3. | *(Super Admin, Admin)* Verify the **EDIT** button is displayed | The **EDIT** button must be displayed at the top-right of the View Contract Detail screen. | | Pass |
| 4. | *(Supervisor)* Verify the **EDIT** button is NOT displayed | The **EDIT** button must NOT be visible on the View Contract Detail screen for Supervisor. | | Pass |
| 5. | Review the **Contract Information** section | The section displays read-only fields: **LOA / Contract Name**, **Contract Allotted By**, **Primary Customer**, **Zone**, **Division**, **Supervisor**, **Contract Start Date**, **Contract Completion Date**, and **Status of Contract** (e.g., Active). | | Pass |
| 6. | Verify the **LOA / Contract Name** field displays the correct value | The field must display the contract name as stored in the system (e.g., **01 Jan 2025/Test_Okhla Office**). The field must be read-only. | | Pass |
| 7. | Verify the **Contract Allotted By** field displays the correct value | The field must display the name of the person who allotted the contract (e.g., **Nikhil**). The field must be read-only. | | Pass |
| 8. | Verify the **Primary Customer** field displays the correct value | The field must display the primary customer name (e.g., **VIPL1**). The field must be read-only. | | Pass |
| 9. | Verify the **Zone** field displays the correct value | The field must display the zone name (e.g., **Okhla Office**). The field must be read-only. | | Pass |
| 10. | Verify the **Division** field displays the correct value | The field must display the division name (e.g., **OKHLA**). The field must be read-only. | | Pass |
| 11. | Verify the **Supervisor** field displays the correct value | The field must display the supervisor name (e.g., **Sanjay Kumar**). The field must be read-only. | | Pass |
| 12. | Verify the **Contract Start Date** field displays the correct value | The field must display the contract start date (e.g., **01 Jan 2025**). The field must be read-only. | | Pass |
| 13. | Verify the **Contract Completion Date** field displays the correct value | The field must display the contract completion date (e.g., **05 Jun 2026**). The field must be read-only. | | Pass |
| 14. | Verify the **Status of Contract** field displays the correct value | The field must display the current status (e.g., **Active**). The field must be read-only. | | Pass |
| 15. | Verify the **Weld Performance Summary** section is displayed | The section must display six metric cards: **Welds tested**, **Welds to be tested**, **Good**, **Defective**, **Test checks**, **Avg/day** and **Percentage Completed** . | | Pass |
| 16. | Verify the **Welds tested** card displays the correct value | The card must display the cumulative count of normal welds inspected since contract inception (e.g., **613**). | | Pass |
| 17. | Verify the **Welds to be tested** card displays the correct value | The card must display the overall normal weld target for the contract (e.g., **3187**). | | Pass |
| 18. | Verify the **Good** card displays the correct value | The card must display the count of normal welds passing quality standards (e.g., **598**). | | Pass |
| 19. | Verify the **Defective** card displays the correct value | The card must display the count of normal welds flagged as defective (e.g., **15**). | | Pass |
| 20. | Verify the **Test checks** card displays the correct value | The card must display the count of calibration/non-production test welds inspected (e.g., **10**). | | Pass |
| 21. | Verify the **Avg/day** card displays the correct value | The card must display the average normal welds tested per day (e.g., **59.8**). Calculated as: `Avg Normal Welds per Day = Total Normal Welds Tested ÷ Number of Days`. | | Pass |
| **21.A**| Verify the **Percentage Completed (%)** card displays the correct value | The card must display the percentage of weld complition. Calculated as: `Percentage Completed (%) = (Total Normal Welds Tested ÷ Target Normal Welds to be Tested) × 100`. | | Pass |
| 22. | Verify the relationship between **Welds tested**, **Good**, and **Defective** values | **Welds tested** must equal the sum of **Good** + **Defective** (e.g., 613 = 598 + 15). | | Pass |
| 23. | Verify the **Allocation History** section is displayed | The section must display filter controls and a table tracking daily operator-machine activity. | | Pass |
| 24. | Verify the Allocation History table columns | The table must display columns: **Date** ↕, **Operator** ↕, **Machine** ↕, **Section**, **Welds tested**, **Good**, **Defective**, **Test checks**, and **Reason**. | | Pass |
| 25. | Verify individual allocation row data | Each row must display the date, operator name (clickable link in orange), machine ID (clickable link in orange), section, welds tested count, good count, defective count, test checks count, and reason text (or **--** if empty). | | Pass |
| 26. | Click on an **Operator** name link in the Allocation History table (e.g., **Jitendra**) | The system navigates to the **View Operator Details** screen for the selected operator. | | Pass |
| 27. | Click on a **Machine** ID link in the Allocation History table (e.g., **Kalmar-1001-52kg**) | The system navigates to the **View Machine Details** screen for the selected machine. | | Pass |
| 28. | Verify the **Operator** name links are displayed in orange | All operator names in the Allocation History table must be displayed as clickable orange hyperlinks. | | Pass |
| 29. | Verify the **Machine** ID links are displayed in orange | All machine IDs in the Allocation History table must be displayed as clickable orange hyperlinks. | | Pass |
| 30. | Verify the **Reason** column when target was not met | The **Reason** column must display the mandatory 100-character free-text justification submitted by the operator (e.g., **Manpower Shortage**). | | Pass |
| 31. | Verify the **Reason** column when target was met | The **Reason** column must display **--** when no reason was provided (target was met). | | Pass |
| 32. | Verify the **Operator** filter dropdown default value | The **Operator** dropdown must display **All** as the default value. | | Pass |
| 33. | Verify the **Machine** filter dropdown default value | The **Machine** dropdown must display **All** as the default value. | | Pass |
| 34. | Select a value from the **Operator** dropdown | The Allocation History table is filtered to show only rows for the selected operator. | | Pass |
| 35. | Select a value from the **Machine** dropdown | The Allocation History table is filtered to show only rows for the selected machine. | | Pass |
| 36. | Select a date in the **From** date picker (dd-mm-yyy) | The Allocation History table is filtered to show only rows on or after the selected date. | | Pass |
| 37. | Select a date in the **To** date picker (dd-mm-yyy) | The Allocation History table is filtered to show only rows on or before the selected date. | | Pass |
| 38. | Select a **From** date later than the **To** date | The table must display no results or handle the invalid range gracefully. | | Pass |
| 39. | Apply multiple Allocation History filters simultaneously (e.g., **Operator** + **From** + **To**) | The table is filtered based on the intersection of all active filters. Only rows matching all criteria are shown. | | Pass |
| 40. | Apply filters that result in no matching allocation rows | The table must display an appropriate empty state or message. | | Pass |
| 41. | Click the **RESET FILTER** button | All Allocation History filters are cleared (dropdowns revert to **All**, date pickers are cleared) and the table reverts to showing all rows. | | Pass |
| 42. | Click the **RESET FILTER** button when no filters are applied | The button must be clickable with no errors. The table remains unchanged. | | Pass |
| 43. | Verify the **Operator** dropdown lists only operators allocated to the contract | The dropdown must display only operators who have been allocated to the current contract. | | Pass |
| 44. | Verify the **Machine** dropdown lists only machines allocated to the contract | The dropdown must display only machines that have been allocated to the current contract. | | Pass |
| 45. | Click the **Date** column header to sort | The system sorts the Allocation History table by **Date**. The sort arrow indicator updates. | | Pass |
| 46. | Click the **Date** column header again to toggle sort direction | The system toggles the sort direction for **Date** (ascending ↔ descending). | | Pass |
| 47. | Click the **Operator** column header to sort | The system sorts the Allocation History table by **Operator** name. The sort arrow indicator updates. | | Pass |
| 48. | Click the **Machine** column header to sort | The system sorts the Allocation History table by **Machine** ID. The sort arrow indicator updates. | | Pass |
| 49. | Verify the pagination controls below the Allocation History table | The bottom of the table must display: **Rows per page** dropdown (default: 25), current range indicator (e.g., **1–25 of 36**), and pagination arrows (first, previous, next, last). | | Pass |
| 50. | Verify the default **Rows per page** value | The **Rows per page** dropdown must display **25** as the default value. | | Pass |
| 51. | Change the **Rows per page** value | The table updates to display the selected number of rows per page. The range indicator updates accordingly. | | Pass |
| 52. | Click the next page arrow | The table displays the next set of rows. The range indicator updates. | | Pass |
| 53. | Click the previous page arrow | The table displays the previous set of rows. The range indicator updates. | | Pass |
| 54. | Click the first page arrow | The table navigates to the first page. The range indicator updates. | | Pass |
| 55. | Click the last page arrow | The table navigates to the last page. The range indicator updates. | | Pass |
| 56. | Click the previous page arrow when on the first page | The previous page arrow must be disabled or non-clickable. | | Pass |
| 57. | Click the next page arrow when on the last page | The next page arrow must be disabled or non-clickable. | | Pass |
| 58. | *(Super Admin, Admin)* Click the **EDIT** button | The system navigates to the **Edit Contract** screen with the contract fields pre-populated. | | Pass |
| 59. | *(Super Admin, Admin)* Verify the **Edit Contract** screen fields are pre-populated | All contract fields on the Edit Contract screen must display the existing contract data. |QA: Division value not displyed. <br> https://github.com/LatticeInnovations/PAUT_main/issues/1502 | Pass|
| 60. | Click the **← BACK TO CONTRACT LIST** link | The system navigates back to the Contract list (or Supervisor Dashboard for Supervisor). | | Pass |
| 61. | *(Supervisor)* Click the **← BACK TO CONTRACT LIST** link | The system navigates back to the Supervisor **Dashboard** screen. | | Pass |
| 62. | Verify the **Weld Performance Summary** metrics are cumulative | The six cards (**Welds tested**, **Welds to be tested**, **Good**, **Defective**, **Test checks**, **Avg/day**) must display cumulative values calculated from all submitted reports associated with the contract. |https://github.com/LatticeInnovations/PAUT_main/issues/1501 | Pass |
| 63. | Verify the Allocation History table tracks daily operator-machine activity | Each row must represent one operator-machine pair for a specific date, displaying the date, operator, machine, section, and production/quality data. |https://github.com/LatticeInnovations/PAUT_main/issues/1501 | Pass |

## 🪗 Validations
- Refer to use case for validation [Link](../Usecases/view-contract-details.md)