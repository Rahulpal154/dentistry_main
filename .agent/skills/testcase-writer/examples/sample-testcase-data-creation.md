# Related Use Cases
[upload_story.md](https://github.com/LatticeInnovations/baatcheet-main/blob/main/admin_console/stories/upload_story.md)
# Test Procedure: View Story list and Upload story.
- This Test Procedure assumes that there is no author called `Story AuthorA`, `Story AuthorB`.
- If the above mentioned authors already exist (i.e. 2.01, 3.01 fails), use a different naming convention, such as `AuthorA` and `AuthorB`, and proceed with the test procedure.

<details open>
   <summary><h2>1. Check Story List user interface ✅ ❌ </h2></summary>

### Steps
S No | Action                                                          | Expected Result | Actual Result  (if different) | Pass/ Fail
:--  | :--                                                             | :--             | :--                           | :--
1.01 | Access the admin portal, and click on `Stories` in the side nav | `Story list` view opens | | ✅ ❌
1.02 | Check the `Story list` screen for `Filter by status`, `Search`, `Manage featured stories` button, and `Add New` button | Must be displayed above the table | | ✅ ❌
1.03 | Check the column headers of the list                            | (L to R) the headers are: Featured stories, Title, Author, First published on, Last edited, Read time, Status, Language, Tags || ✅ ❌
1.04 | Check that table is paginated	                                 | Pagination controls `<<` `<` `>` `>>` visible below the table; page 1 selected || ✅ ❌
### Post-procedure state
The tester is on the Story list screen, Page 1.

</details>
<details open>
   <summary><h2>2. Creation of Author without uploading story ✅ ❌ </h2></summary>

### Pre-procedure state
- Tester is on "Story list" screen, page 1.

### Steps
S.no | Action                                                          | Expected Result | Actual Result (If different) | Pass/ Fail
:--  | :--                                                             | :--             | :--                          | :-- 
2.01 | Search `Story AuthorA`                                          | No result       || ✅ ❌
2.02 | Click on `Add new` button.                                      | `Story metadata` dialog box must open. | | ✅ ❌
2.03 | Check the `Story metadata` dialog box.                          | `Author's details` and `Story details` must be displayed. || ✅ ❌
2.04 | Click outside the dialog box; click on `Save & close`           | Nothing happens             || ✅ ❌
2.05 | Click on `Cancel` button                                        | Dialog box must be dismissed and navigates to the `Story list` screen. || ✅ ❌
2.06 | Select the first `Avatar` by selecting the pre-set avatar among the options available. | `Avatar` must be selected. || ✅ ❌
2.07 | In the name field, enter `Story AuthorA`                        | `Story AuthorA` name must be taken as input. || ✅ ❌
2.08 | Leave "Age" blank, and select "Prefer not to say" in the "Gender" field | "Age" field must be blank and "Gender" must be selected. || ✅ ❌
2.09 | In the "Location" section, select `India`, `West Bengal`, `Howrah` Chinchwad from the dropdowns. | All options are available in the dropdown. || ✅ ❌
2.10 | Select `Not Applicable` in "Community                           | Checkbox must work. || ✅ ❌
2.11 | Select `Hindi` in the Original language                         | `Hindi` language must be selected. || ✅ ❌
2.12 | In the `Story title` field, enter "It's OK not to be OK"        | Input must be taken. || ✅ ❌
2.13 | Enter `Mental Health` in the `Tags` field.                      | Text must be taken as tag. || ✅ ❌
2.14 | Select `Article` checkbox in the `Story type`.                  | Checkbox must work. || ✅ ❌
2.15 | Click in the dropdown of the `Triggers` and select "Mental health". | "Mental health" must be selected as a chip in "Triggers" field. || ✅ ❌
2.16 | Leave `Keywords` field blank                                    | `Keywords` feild must be blank with no error message. || ✅ ❌
2.17 | In `Speech bubble color` select the second color from the pre-set color among the options available. | Color must be selected. || 
2.18 | Select sixth `Story card background` from the pre-set options available. | `Story card background` must be selected. || ✅ ❌
2.19 | Click on `Cancel` button.                                       | Dialog must be closed and navigate to the `Story list` screen. || ✅ ❌
2.20 | Click on `Save & close` button.                                 | Dialog must be closed and navigate to the `Story list` screen. The metadata must be saved. || ✅ ❌
 ### Post-procedure state
 - Tester is on the `Story list` screen.
 - The first row of the `Story list` table contains the following data.

Featured stories | Title             | Author                | First published on             | Last edited             | Read time         | Status             | Language            | Tags
:--              | :--               | :--                   | :--                            | :--                     | :--               | :--                | :--                 | :--
 `--`              | `It's OK not to be OK` | `Story AuthorA` | `--`                             | `5-12-2023` <br> `5:51pm` | `1 min.`              | `Draft`            | `English`           | `Mental health`

</details>

<details open> <summary><h2>3.Create one more author and upload story ✅ ❌ </h2></summary>

### Test data
In this section, Tester shall create one story metadata with the following details:
Featured stories | Title             | Author                | First published on             | Last edited             | Read time         | Status             | Language            | Tags
:--              | :--               | :--                   | :--                            | :--                     | :--               | :--                | :--                 | :--
 --              | `Everyday Power Blog` | `Story AuthorB` | --                             | `--`                    | `--`              | `Draft`            | `English`           | `Motivation`

### Steps
S.no | Action                                                          | Expected Result | Actual Result (If different) | Pass/ Fail
:--  | :--                                                             | :--             | :--                          | :-- 
3.01 | Search `Story AuthorB`                                          | No result       || ✅ ❌
3.02 | Follow the steps from 2.02 to 2.18, but instead `Story AuthorA` input details for `Story AuthorB` | Locations and Tags are available via dropdowns || ✅ ❌
3.03 | Click on `Save & add sections` button                           | Dialog must be closed and navigate to the `Upload story` screen || ✅ ❌
3.04 | Check the `Upload story` screen.                                | Page must contain the following: <br>`Author details`, <br> `Edit metadata`,<br>`Delete`, <br>`Keywords`, <br>`Tags` ,<br>`Original`, <br>`Triggers`, <br>`Speech bubble color`, <br>`Story card background`, <br>`Language`, <br>`Story Title`, <br>`Tagline`, <br>`Add Section`, <br>`Cancel`, <br> `Preview` || ✅ ❌
3.05 | Check the `Story title` field.                                  | "Everyday Power Blog" text must be taken as input. || ✅ ❌
3.06 | In the `tag line` field, enter `Be positive`.                   | "Be positive" text must be added. || ✅ ❌
3.07 | Click on `Add sections` dropdown.                               | The following options must be displayed:<br> `Add Subtitle`,<br> `Add section`, <br> `Add Photo`
3.08 | Select `Subtitle` from the `Add section` dropdown.              | `Subtitle` card must be added. || ✅ ❌
3.09 | Leave `Audio playback link` empty, enter `Subtitle` as `Stay Motivated always` | "Stay motivated always" text must be taken as input. ||  ✅ ❌
3.10 | Click on `Add section` dropdown and select `Add section`.       | `Section` card must be added. ||  ✅ ❌
3.11 | Enter `Work harder than you think you did yesterday.` in `Section`. | "Work harder than you think you did yesterday." must be taken as input. || ✅ ❌
3.12 | Click on `Preview`                                              | Dialog must be displayed with `Story reading time` with `Cancel` and `Save buttons`. Duration will be entered and shown automatically.  || ✅ ❌
3.13 | Click on `Save` button.                                         | Dialog box must be closed, the `Story reading time` must be saved and must be navigated to the `Preview` screen. || ✅ ❌
3.14 | Click on `Publish` button.                                      | Navigates to the `Story list` with `Story published` snack bar message. Post-procedure state achieved. || ✅ ❌

### Post-procedure state
- Tester is on the `Story list` screen, page 1.
- The first row of the table contains the following data:

Featured stories | Title   | Author   | First published on    | Last edited             | Read time         | Status  | Language          | Tags
:--              | :--     | :--      | :--                   | :--                     | :--               | :--     | :--               | :--
`1`     | `Everyday Power Blog` | `Story AuthorB` | `5-Dec-2023` <br> `5:51pm` | `5-12-2023` <br> `5:51pm`| `1 min.`| `Published`   | `English`     | `Motivation`
`--` | `It's OK not to be OK` | `Story AuthorA` | `--`      | `--`    | `5-12-2023` <br> `5:51pm`| `1 min.`|`Draft`            | `English`    | `Mental health` 
</details>

<details open> 
   <summary><h2>4. Publish the drafted story ✅ ❌ </h2></summary>
   
### Pre-condition
- Tester should be on the `Story list` screen.
- The `story list` should contain the `Draft` story.
### Steps
S.no | Action                                                          | Expected Result | Actual Result (If different) | Pass/ Fail
:--  | :--                                                             | :--             | :--                          | :--
4.01 | Click on `It's OK not to be OK` story.                       | Story details must open. || ✅ ❌
4.02 | Click on the `Edit` button.                                  | "Edit story" screen must be displayed. || ✅ ❌
4.03 | Check the `Story title` field.                               | `It's OK not to be OK` must be displayed. || ✅ ❌
4.04 | Click on `Add sections` dropdown.                               | The following options must be displayed:<br> `Add Subtitle`,<br> `Add section`, <br> `Add Photo`
4.05 | Select `Subtitle` from the `Add section` dropdown.              | `Subtitle` card must be added. || ✅ ❌
4.06 | Leave `Audio playback link` empty, enter `Subtitle` as `Embrace Your Mind, Be Kind` | "Embrace Your Mind, Be Kind" text must be taken as input. ||  ✅ ❌
4.07 | Click on `Add section` dropdown and select `Add section`.       | `Section` card must be added. ||  ✅ ❌
4.08 | Enter `Mental Health Matters, Let's Shatter the Silence. Strong Mind, Strong World. Heal Your Mind, Shine Your Light.` in `Section`. | Input must be taken. || ✅ ❌
4.09 | Click on `Preview`                                              | Dialog must be displayed with `Story reading time` with `Cancel` and `Save buttons`. Duration will be entered and shown automatically.  || ✅ ❌
4.10 | Click on `Save` button.                                         | Dialog box must be closed, the `Story reading time` must be saved and must be navigated to the `Preview` screen. || ✅ ❌
4.11 | Click on `Publish` button.                                      | Navigates to the `Story list` with `Story published` snack bar message. Post-procedure state achieved. || ✅ ❌

### Post-procedure state
- Tester is on the `Story list` screen, page 1.
- The first row of the table contains the following data:

Featured stories | Title   | Author   | First published on    | Last edited             | Read time         | Status  | Language          | Tags
:--              | :--     | :--      | :--                   | :--                     | :--               | :--     | :--               | :--
`1` | `It's OK not to be OK` | `Story AuthorA` | `5-12-2023` <br> `5:55pm`    | `5-12-2023` <br> `5:55pm`| `1 min.`|`Published`            | `English`    | `Mental health` 
`1`     | `Everyday Power Blog` | `Story AuthorB` | `5-Dec-2023` <br> `5:51pm` | `5-12-2023` <br> `5:51pm`| `1 min.`| `Published`   | `English`     | `Motivation`

</details>

<details open> 
   <summary><h2>5. Edit upload story and add story translation ✅ ❌ </h2></summary>
   
### Pre- condition
- Tester is on the `Story list` screen, page 1.
### Steps
S.no | Action                                                          | Expected Result | Actual Result (If different) | Pass/ Fail
:--  | :--                                                             | :--             | :--                          | :--
5.01 | Click on the `Everyday Power Blog` story.                       | Story details must open. || ✅ ❌
5.02 | Click on `Edit` button.                                         | "Edit story" screen must be displayed. || ✅ ❌
5.03 | Click on `Add sections` dropdown.                               | The following options must be displayed:<br> `Add Subtitle`,<br> `Add section`, <br> `Add Photo`
5.04 | Select `Subtitle` from the `Add section` dropdown.              | `Subtitle` card must be added. || ✅ ❌
5.05 | Enter `Subtitle` as `Nothing is impossible.`                    | "Nothing is impossible." text must be taken as input. ||  ✅ ❌
5.06 | Click on `Add section` dropdown and select `Add section`.       | `Section` card must be added. ||  ✅ ❌
5.07 | Enter `This is a powerful testimony about a Sterling Harris Ministry partner who overcame trauma.` in `Section`. | Input must be taken. || ✅ ❌
5.08 | Click on `Preview`                                              | Dialog must be displayed with `Story reading time` with `Cancel` and `Save buttons`. Duration will be entered and shown automatically.  || ✅ ❌
5.09 | Click on `Save` button.                                         | Dialog box must be closed, the `Story reading time` must be saved and must be navigated to the `Preview` screen. || ✅ ❌
5.10 | Click on `Add hindi version` button.                            | Story is translated in `Hindi`. `English` and `Hindi` story content must be displayed on the same page. || ✅ ❌
5.11 | Click on `Cancel` button                                        | Dialog box with `Are you sure you want to cancel?` text with `Yes, cancel` and `No, resume editing` options must be displayed. || ✅ ❌
5.12 | Click on `yes, cancel`.                                         | Dialog box must be closed and must navigate to the "Story details" screen. || ✅ ❌
5.13 | Click on `No, resume editing`.                                  | Dialog box must be closed and navigate to the story editing screen.
4.11 | Click on `Publish` button.                                      | Navigates to the `Story list` with `Story published` snack bar message. Post-procedure state achieved. || ✅ ❌

### Post-procedure state
- Tester is on the `Story list` screen, page 1.
- The first row of the table contains the following data:

Featured stories | Title   | Author   | First published on    | Last edited             | Read time         | Status  | Language          | Tags
:--              | :--     | :--      | :--                   | :--                     | :--               | :--     | :--               | :--
`2`     | `Everyday Power Blog` | `Story AuthorB` | `5-Dec-2023` <br> `5:58pm` | `5-12-2023` <br> `5:58pm`| `1 min.`| `Published`   | `English`, `Hindi`     | `Motivation`
`1` | `It's OK not to be OK` | `Story AuthorA` | `5-12-2023` <br> `5:55pm`    | `5-12-2023` <br> `5:55pm`| `1 min.`|`Published`            | `English`    | `Mental health` 



</details>

<details open> 
   <summary><h2>6. Edit metadata ✅ ❌ </h2></summary>

### pre-condition
- Tester should be on the `Story list` screen.
- Story must be displayed in the `Story list` table.
### Steps
S.no | Action                                                          | Expected Result | Actual Result (If different) | Pass/ Fail
:--  | :--                                                             | :--             | :--                          | :--
6.01 | Click on the `Everyday Power Blog` story.                       | Story details must be displayed. || ✅ ❌
6.02 | Click on `Edit metadata` button.                                | `Edit metadata` dialog box must be displayed. || ✅ ❌
6.03 | Click outside the dialog box and click on `Save & close` button | Nothing happens and dialog must be closed|| ✅ ❌
6.04 | Modify the `Avatar` by selecting the third pre-set avatar among the options available. | `Avatar` must be modified. || ✅ ❌
6.05 | In the Name field, edit name to `Check AuthorB`                 | `Name` must be modified. || ✅ ❌
6.06 | In Age field, edit age to 25.                                   | Age field must be modified. || ✅ ❌
6.07 | Uncheck the `Not applicable` and select `Person with disability` in `Community`. | `Community` must be modified. || ✅ ❌
6.08 | Add `Mental health` tag in the `tags` field.                    | Tag must be added. || ✅ ❌
6.09 | Add `Keywords` such as `Mental health`, and `learning`.         | `keywords` must be modified.       || ✅ ❌
6.10 | Click on `Save & close` button.                                 | Edited details must be saved and must be naviagetd and displayed in the `Story details` screen. Post-procedure state achieved. || ✅ ❌

### Post-procedure state
- The first row of the table contains the following data:

Featured stories | Title   | Author   | First published on    | Last edited             | Read time         | Status  | Language          | Tags
:--              | :--     | :--      | :--                   | :--                     | :--               | :--     | :--               | :--
`2`     | `Everyday Power Blog` | `Check AuthorB` | `5-Dec-2023` <br> `6:58pm` | `5-12-2023` <br> `6:58pm`| `1 min.`| `Published`   | `English`, `Hindi`     | `Motivation`,`Mental health`
`1` | `It's OK not to be OK` | `Story AuthorA` | `5-12-2023` <br> `5:55pm`    | `5-12-2023` <br> `5:55pm`| `1 min.`|`Published`            | `English`    | `Mental health` 

</details>


<details open> 
   <summary><h2>7. Delete Story ✅ ❌ </h2></summary>

### Pre-condition
1. Tester is on `Story list` screen.
2. Story must be uploaded and displayed in the `Story list` table.

### Steps
S.no | Action                                                          | Expected Result | Actual Result (If different) | Pass/ Fail
:--  | :--                                                             | :--             | :--                          | :-- 
7.01 | Click on the `It's OK not to be OK` story from the table.       | Story details must open ||  ✅ ❌
7.02 | Click on `Delete` button.                                       | A dialog box with `Woah! Delete this story?` text along with `Yes, delete` and `No, go back` buttons. || ✅ ❌
7.03 | Click outside the dialog box.                                   | Dialog box must be closed and "Story details" must be displayed. || ✅ ❌
7.04 | Click on `No, go back`.                                         | Dialog box must be closed and "Story details" must be displayed. || ✅ ❌
7.05 | CLick on `Yes, delete`.                                         | Dialog box must be closed, `It's OK not to be OK` story must be deleted and must navigate to the `Story list` screen. || ✅ ❌
7.05 | Search `It's OK not to be OK` in the search.                    | `It's OK not to be OK` must not be displayed. || ✅ ❌
7.06 | Remove search text.                                             | Post-procedure state achieved.               || ✅ ❌

### Post-procedure state
- Tester is on the `Story list` screen, Page 1.
- The first row of the table contains the following data:

Featured stories | Title   | Author   | First published on    | Last edited             | Read time         | Status  | Language          | Tags
:--              | :--     | :--      | :--                   | :--                     | :--               | :--     | :--               | :--
`2`     | `Everyday Power Blog` | `Check AuthorB` | `5-Dec-2023` <br> `6:58pm` | `5-12-2023` <br> `6:58pm`| `1 min.`| `Published`   | `English`, `Hindi`     | `Motivation`,`Mental health`

</details>