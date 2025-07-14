# What is the purpose of the CUI?
The Console User Interface (CUI) is implemented to help users of a workflow avoid command-line and coding. 

# Visual Walkthrough
This is a walkthrough of the console user interface that's generated from the excel spreadsheet when you run `CUI_Make.py`.
**1. First is the Main Menu page, which the user will see when they run the command `python CUI.py`**

<img width="931" alt="image" src="https://github.com/user-attachments/assets/ab9cf2df-433e-48b7-8ff9-1b1027cb8465" />
_[Image showing the main menu page and all the options]_  
   
**2. Next, once the user clicks the 'Modify Script Variables' button, it will bring them to this 'Variable Configuration Menu'. This is where they choose a script to customize, i.e. changing the variables within the config file.**
<img width="929" alt="image" src="https://github.com/user-attachments/assets/3ff43239-cad7-4b09-a8fd-2ddcf33ea1a0" />
_[Image showing the menu with all the variable configuration page choices]_

**3. Once the user clicks on a script, for example "General Variables", they will be taken to a page where they can enter values for each changeable variable. In order to change a variable, the user should type something into the input box, then hit enter. If the user needs help, there is a [Help] button for each option, which can be modified via the Excel spreadsheet. They can hit the [Back] button below to return to the previous page, or hit q to quit the CUI completely.**
<img width="930" alt="image" src="https://github.com/user-attachments/assets/41802729-f525-416a-a9d0-8f2704908cd8" />
_[Image showing what happens after typing in "testing123" into a input box then hitting enter. As well as clicking on a help button]_

**4. If the user selects "View Current Config Choices" instead, they will be able to view the entire config.sh file with all the modifiable variables, chosen by the workflow creator via the Excel spreadsheet.**
<img width="932" alt="image" src="https://github.com/user-attachments/assets/e58c7c91-5d27-4200-8786-3d42c2d58249" />
_[Image showing the page for viewing the config.sh page, i.e. showing all the currently selected options]_

**5. If the user selects "Run Batch Jobs", they will be brought to a page with buttons that lists all the steps for the workflow. By clicking on a button, it will automatically start running a slurm job via an automatically generate batch script. The user can also click the [Help] buttons on the side for more information about each script, again controlled by the Excel spreadsheet.**
<img width="930" alt="image" src="https://github.com/user-attachments/assets/fa34ca9b-d716-40e4-aa37-261ce666eaf9" />
_[Image showing what happens after a user clicks on one button to run a batch job, as well as clicking on a help button]_

**6. If the user selects "View/Cancel Job Runs", then they will be brought to a page where they can press a button to view the running batch jobs (equivalent of squeue --me command) or cancel some job using the ID (equivalent of scancel command)**
<img width="931" alt="image" src="https://github.com/user-attachments/assets/8bac5394-b5f6-4340-9946-54abf4d2d110" />
_[Image showing what happens after the user clicks the button to view the running batch jobs]_
<img width="916" alt="image" src="https://github.com/user-attachments/assets/3a034122-3f9a-4d4b-bf75-8161f49fac77" />
_[Image showing what happens after the user enters a batch job id, then hits enter.]_

**7. Finally, if the use selects "View Error/Log Files", they will instead be brought to page where they can see all their current run logs at the press of a button. By inputting one of the run logs IDs, hitting enter, then pressing either the error or output log button, they can view the scrollable contents of either the error or output log.**
<img width="930" alt="image" src="https://github.com/user-attachments/assets/0b109ec9-7266-405a-b11b-4d97c5c2e772" />
_[Image showing what happens when the user clicks a button to list the current run logs]_
<img width="930" alt="image" src="https://github.com/user-attachments/assets/1f8b0be3-9ba3-4234-97b1-28c7b09804c0" />
_[Image showing what happens after a user inputs a run log ID, hits enter, then selects the button to show the error log.]_





