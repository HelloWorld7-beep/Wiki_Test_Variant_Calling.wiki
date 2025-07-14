# What is the purpose of the CUI?
The Console User Interface (CUI) is implemented to help users of a workflow avoid command-line and coding while using the pipeline. 

# Visual Walkthrough
This is a walkthrough of the console user interface that's generated from the excel spreadsheet when you run `CUI_Make.py`.
**1. First is the Main Menu page, which the user will see when they run the command `python CUI.py`**

<img width="842" height="420" alt="image" src="https://github.com/user-attachments/assets/6e662264-4bda-411a-a27c-611ab44d1b4d" />

_[Image showing the main menu page and all the options]_  
   
**2. Next, once the user clicks the 'Modify Script Variables' button, it will bring them to this 'Variable Configuration Menu'. This is where they choose a script to customize, i.e. changing the variables within the config file.**

<img width="840" height="421" alt="image" src="https://github.com/user-attachments/assets/d1494316-be70-41bd-9f18-d8a12ffd9360" />

_[Image showing the menu with all the variable configuration page choices]_

**3. Once the user clicks on a script, for example "General Variables", they will be taken to a page where they can enter values for each changeable variable. In order to change a variable, the user should type something into the input box, then hit enter. If the user needs help, there is a [Help] button for each option. They can hit the [Back] button below to return to the previous page, or hit `q` to quit the CUI completely.**

<img width="840" height="422" alt="image" src="https://github.com/user-attachments/assets/1231927d-a398-4ca5-bd73-c2247e614604" />

_[Image showing what happens after typing in "testing123" into a input box then hitting enter. As well as clicking on a help button]_

<img width="839" height="423" alt="image" src="https://github.com/user-attachments/assets/ae853af6-f00b-4fc0-af60-976e227d1367" />

_[Image showing another page that has dropdown options, opened by clicking the < ▼ > button]_

**4. If the user selects "View Current Config Choices" instead, they will be able to view the entire config.sh file with all the modifiable variables, chosen by the workflow creator via the Excel spreadsheet.**

<img width="841" height="422" alt="image" src="https://github.com/user-attachments/assets/46bb880a-5fb8-43bf-844a-dfcc884c8a08" />

_[Image showing the page for viewing the config.sh page, i.e. showing all the currently selected options]_

**5. If the user selects "Run Batch Jobs", they will be brought to a page with buttons that lists all the steps for the workflow. By clicking on a button, it will automatically start running a slurm job via an automatically generate batch script. The user can also click the [Help] buttons on the side for more information about each script, again controlled by the Excel spreadsheet.**

<img width="840" height="424" alt="image" src="https://github.com/user-attachments/assets/98b88ab5-8837-42f6-85ab-f9da28f5e71d" />

_[Image showing what happens after a user clicks on one button to run a batch job, as well as clicking on a help button]_

**6. If the user selects "View/Cancel Job Runs", then they will be brought to a page of buttons with job information displayed on them, where they can press a button to cancel the respective job (equivalent of scancel command) or else click the `Update` button to update the running job information.** 

<img width="840" height="420" alt="image" src="https://github.com/user-attachments/assets/616a993a-42b9-4851-821e-76e39da8234e" />

_[Image showing the page with example running jobs.]_

**7. If the user selects "View Output Files", they will be brought to a page where they can see a list of all the output files that have been generated for each part of the pipeline, based on their current `curr_ID`.

<img width="839" height="421" alt="image" src="https://github.com/user-attachments/assets/27694051-0532-44b7-8f83-fd9ba740a62f" />

_[Image shows the page with some output already generated. Notice how the `curr_ID` is appended, as an ID for the output of the current run.

**8. Finally, if the use selects "View Error/Log Files", they will instead be brought to page where they can see all the run logs that have been generated, part by part.

<img width="839" height="422" alt="image" src="https://github.com/user-attachments/assets/326a22f5-9bd5-4a99-a439-8bb3fd8dbf18" />

_[Image of the message that shows up if no logs have yet been generated for this part]_

<img width="841" height="421" alt="image" src="https://github.com/user-attachments/assets/40c76e52-0370-4cc4-8ce4-b2b41e4c98f7" />

_[Image of what the popup looks like if logs have been generated for this part]_

<img width="842" height="421" alt="image" src="https://github.com/user-attachments/assets/bb5a0fba-7e53-4987-8973-940fdedf3e15" />

_[Image showing an example of viewing a log]_

