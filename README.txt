=====================================================================
 PROJECT PROCEDURE GUIDES  -  README AND HANDOVER NOTES
 Optum | Team L0
 Contributed by: Mr. Kowsik Peddavarapu
=====================================================================

CONTENTS
  1. What this is
  2. Files in this folder
  3. For users: how to open and use the guide
  4. For the next owner: how to update (step by step)
  5. The five CSV files
  6. Common changes (examples)
  7. Password
  8. Check before sharing
  9. Error messages and problems
 10. Points still to be confirmed
 11. Limits
 12. Handover checklist


1. WHAT THIS IS
---------------------------------------------------------------------
A website in one HTML file. A user selects a project key and sees:

  Recap            Quick Project Recap points
  Scenario Guide   Each scenario with its outcome and comment
  Decision Finder  Answer questions to get PASS / HOLD and the comment

It works in Microsoft Edge by double-click. No internet, installation
or Python is needed.

Projects at the time of writing (Anthem Family):
  2001260596, 2001260605, 2001260604


2. FILES IN THIS FOLDER
---------------------------------------------------------------------
  Final_Guide
    Project_Procedure_Guides.html   the website. Share ONLY this file.
    README.txt                      this document. For the owner.
    data
      families.csv                  project keys and family names
      recap.csv                     quick recap points
      scenarios.csv                 scenario guide
      rules.csv                     decision finder rules
      updates.csv                   notices shown under "What's new"

IMPORTANT: changing a CSV file does NOT change the website by itself.
You must run "Update data" (section 4).


3. FOR USERS
---------------------------------------------------------------------
  1. Download the HTML file to the desktop.
  2. Right-click it > Open with > Microsoft Edge.
  3. Select the project key.
  4. Use Recap, Scenario Guide or Decision Finder.

Users do not need the data folder or the password.

Useful features:
  - Scenario Guide: search box, category buttons, star for favourites,
    click a card to see details and copy the comment.
  - Name + DOB > "Other Scenarios" opens the Decision Finder.
  - A "check DOB based" result has a button to the DOB scenarios.
  - Dark / Light button at the top.
  - "What's new" button at the top lists every row of updates.csv.
  - "Ask ChartMate" button (bottom right) is a guided assistant. It walks
    through the same questions with buttons, or finds a scenario from typed
    words. It does not use AI; every answer comes from the CSV rules.


4. FOR THE NEXT OWNER: HOW TO UPDATE
---------------------------------------------------------------------
You need: Microsoft Edge, Excel, and the password.

  STEP 1  Make a backup. Copy the whole Final_Guide folder and add
          today's date to the copy's name.
  STEP 2  Open the CSV file(s) in the data folder with Excel.
  STEP 3  Make your changes (sections 5 and 6).
  STEP 4  Save as "CSV UTF-8 (Comma delimited)". Keep the same file
          name. CLOSE Excel.
  STEP 5  Open Project_Procedure_Guides.html in Edge.
  STEP 6  Scroll to the bottom and click "Update data".
  STEP 7  Enter the password and click Unlock.
  STEP 8  Click "Choose Files". Open the data folder, hold Ctrl, click
          ALL FIVE CSV files, then click Open.
  STEP 9  A new HTML file is created. Save it in Final_Guide with the
          name Project_Procedure_Guides.html and choose "Yes" to
          replace the old file.
          (If it went to Downloads, move it here. If the name has
          "(1)", rename it to the original name.)
  STEP 10 Close the old page, open the new file, and check it
          (section 8).
  STEP 11 Send the new HTML file to users. Old copies do not update
          automatically.


5. THE FIVE CSV FILES
---------------------------------------------------------------------
General rules
  - Do not rename, remove or move columns.
  - Add new rows below the existing rows.
  - Spell the family name the same way in all four files.
    (Capital letters do not matter.)
  - Always select all five files when updating, even if only one
    changed.

A) families.csv  (one row for each project key)
     ProjectKey      numbers only, never repeated
     ProjectFamily   family name shown on screen
     Title           blank = "Member Validation Process"
     Description     blank = standard sentence

   All keys in one family show the same recap, scenarios and rules.
   In Excel, make sure a key has not changed to a form like 2.0E+09.

B) recap.csv  (one row for each point, shown in file order)
     ProjectFamily
     Status          PASS   = green  (tick)
                     HOLD   = red    (cross)
                     FLAG   = amber  (warning)
                     REVIEW or blank = blue (note)
     Title           the point
     Action          what to do

C) scenarios.csv  (one row for each scenario)
     ProjectFamily
     ScenarioType    NAME, DOB, NAME_DOB or SPECIAL
     Scenario        name of the scenario (not repeated in a family)
     Outcome         PASS, MEMBER VALIDATE, HOLD, FLAG or REVIEW
     Comment         the comment to use
     ff, ALL         not used
     Reason          optional
     EncOutcome      encounter result, may be blank
     ChartOutcome    chart result, may be blank
     SecondaryIDAllowed   optional, for example YES or NO
     __PowerAppsId__ not used
     Note            optional warning shown to users

   A row with a blank Scenario or blank Outcome is not shown.

D) rules.csv  (one row for each combination of answers)
     ProjectFamily
     MainScenario    for example First Name Missing, or Other
     followupquestion0 to 3
                     blank, or typed exactly:
                       First Name Status
                       LastName Status
                       MiddleName Status
                       DOB
     followupanswer0 to 3
                     Match, Missing or Mismatch
     Outcome         PASS, HOLD, FLAG, REVIEW or blank
     Comment         if it contains "check DOB based", users get a
                     button to the DOB scenarios
     Encounter       may be blank
     Chart           may be blank
     Reason          optional
     __PowerAppsId__ not used
     Note            optional warning shown to users

   A row with a blank MainScenario is not used.
   If two rows have the same answers, the first one is used.
   A combination with no row shows "NO RULE".
   For Middle Initial Mismatch, the middle name question is not asked.


E) updates.csv  (one row for each notice, shown in file order)
     id              not used, leave blank
     title           short heading
     description     the message
     color           dot colour, for example #22c55e
   Every row is listed under the "What's new" button at the top.
   A row with both title and description blank is skipped.


6. COMMON CHANGES
---------------------------------------------------------------------
Add a key to Anthem Family
   families.csv: add one row, for example
     <new key>,Anthem Family,Member Validation Process,<description>
   Nothing else is needed.

Add a new project family
   1. families.csv   one row per project key, with the new family name
   2. recap.csv      the recap points for that family
   3. scenarios.csv  the scenarios for that family
   4. rules.csv      the rules for that family
   Tip: copy the Anthem rows to the bottom, change the family name,
   then edit them. Check every copied row.

Change a comment or outcome
   Find the row in scenarios.csv and/or rules.csv and edit it. The same
   case may appear in both files and in recap.csv, so check all three.

Remove a key or a project
   Delete its row in families.csv. To remove a whole family, also delete
   all its rows from the other three files.


7. PASSWORD
---------------------------------------------------------------------
  - Needed only for "Update data". Opening the guide needs no password.
  - DO NOT write the password in this file or in any file here.
  - Give it to the next owner separately (in person or through the
    approved company method).
  - The next owner should change it: Update data > enter password >
    Change password > save the new file over the old one.
  - Forgotten password: it cannot be shown again. The person with the
    source folder (v2) and Python can reset it with:
        python v2/build.py --reset-password
    This rebuilds the file from Final_Guide\data. Then set a new one.
  - The password stops ordinary users only. It does not hide the data,
    and a technical person could get around it in their own copy.


8. CHECK BEFORE SHARING
---------------------------------------------------------------------
  [ ] All project keys appear, with the correct family name
  [ ] Recap points are correct
  [ ] Scenario Guide opens and the counts look right
  [ ] Test several Decision Finder results against rules.csv
  [ ] "Update data" asks for the password
  [ ] Name and photo of the contributor appear


9. ERROR MESSAGES AND PROBLEMS
---------------------------------------------------------------------
If there is a mistake, "No file was created" is shown and your current
website stays as it is.

  "Please also select: ..."
        Select all five CSV files together. Keep their exact names.
  "family ... is not listed in families.csv"
        Spelling differs, or the family is missing from families.csv.
  "project key ... is listed twice"
        Remove the repeated row.
  "project key ... must contain digits only"
        Remove letters or spaces; check Excel's number format.
  "unknown outcome"
        Use PASS, HOLD, FLAG, REVIEW or leave it blank.
  "unknown question"
        Type the question exactly as shown in section 5D.
  "answer ... must be Match, Missing or Mismatch"
        Correct the answer.
  "scenario ... is listed twice"
        Rename or remove one of them.
  "column ... must be named ..."
        A column was moved or renamed. Restore it from your backup.
  "save this file in Excel as CSV UTF-8"
        Save again with that file type.

  My change does not appear
        You may be opening the old file, or you did not replace it.
        Repeat steps 5 to 10.
  Email blocks the file
        Use the company's approved sharing method (Teams / SharePoint).


10. POINTS STILL TO BE CONFIRMED  (when this README was written)
---------------------------------------------------------------------
  - First Name Missing: the Scenario Guide says HOLD, but some rules
    give PASS.
  - No rule for Last Name Mismatch + First Name Mismatch + Middle Name
    Mismatch (shows NO RULE).
  - Gender Mismatch: the recap shows a red cross, but the scenario says
    Member Validate with a comment.
  - DOB Missing + No Secondary ID: SecondaryIDAllowed is YES.
  - Provider Invoice uses the same comment as CNA/NPV.
  - Some comments have spelling mistakes (for example "Intial"). Change
    them only if the process owner agrees.


11. LIMITS
---------------------------------------------------------------------
  - The Decision Finder supports only First Name, Last Name, Middle
    Name and DOB questions.
  - Changes to design, company, team, contributor or photo cannot be
    made with CSV files. They need the source folder (v2).
  - This is an internal work procedure. Keep it inside the company.


12. HANDOVER CHECKLIST
---------------------------------------------------------------------
  [ ] Gave the whole Final_Guide folder to the next owner
  [ ] Gave the source folder v2 (needed for design changes and
      password reset)
  [ ] Shared the password separately
  [ ] Next owner did one practice update with a backup
  [ ] Next owner changed the password
  [ ] Went through the points in section 10

  Previous owner : ______________________
  New owner      : ______________________
  Handover date  : ______________________
