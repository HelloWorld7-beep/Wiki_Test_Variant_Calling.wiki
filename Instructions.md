# How To Use This Workflow?
1. To begin, first git clone this repository.
2. Then go to the main repository, i.e. the "HPC-Variant-Calling" folder using cd.
3. Next, type `python CUI.py`
4. Now, a "**[1] Main Menu**" page should have popped up.
5. Click the [Modify Script Variables] button. 
6. Then on the "**[2] Variable Configuration Menu**" page hit the [General] button.
   1. For the "anvil_username" value, type in the username you used to ssh into Anvil, for instance x-someusername. Then hit enter, and you should get completion message. This will automatically fill in your Anvil allocation ID.
   2. If you want to choose a specific allocation ID instead, then input the ID into "my_ID".
   3. For the rest of the values on this page, configure them to your wishes. If you need help, then click the [Help] button to the right of each variable.
7. Now, click the [Back] button at the bottom to return to the "**[2] Variable Configuration Menu**" page. Then select another script to modify, with the same steps as the "General" page. If you do not modify a value, then it will continue as the default, which you can check using the [Help] buttons.
8. In order to check the values that were inputted, on the "**[1] Main Menu**" page you can select the [View Current Config Choices] buttons which will take you to the "**[3] View All Configurations**" page, a scrollable view of the config file, which holds all the variable values.
9. To run one of the batch script jobs, i.e. complete a step in the workflow, click the [Run Batch Jobs] button. Then on this "**[4] Run Batch Jobs**" page, select any part to run the corresponding script. If you need help on any part, then simply select the [Help] button on the right.
   1. After selecting a script, a message should pop up, something like "Running batch job for batch_run_smth"
10. Next, on the main page click the [View/Cancel Job Runs] to view or cancel your current jobs in the "**[5] Viewing & Cancelling Running Jobs**" page. 
   i. Press [Show the running jobs] to show the jobs.
   ii. Once the jobs are shown, to cancel a job copy and paste the "run_id" into the input box, i.e. the numerical value underneath "JOBID". Then hit enter, and you should get a message that says "Cancelled!"
   iii. Tip: To copy/paste anything within the CUI, hold shift and drag to select any text. Then press ctrl+c to copy, and ctrl+v to paste.
11. Finally, from the main menu page select the [View Error/Log Files] to go to the "**[6] Viewing Error & Output Logs**" page.
   1. On this page, you can first click the [Show the possible logs to view] button to show all the current possible logs to view.
   2. From there, copy the number after the .e or .o, for example "11960160" from ./scripts/logs/run_A.e11960160.
   3. Input this number into the "run_ID" input box and hit enter.
   4. The click either [Show the error log] to view the error log for that job, or [Show the output log] to view the output log for that run.