# How To Use This Workflow

Follow the steps below to set up and operate the workflow efficiently:

## Setup

**1. Clone the Repository**
- Use `git clone` to download this repository to your local machine.

**2. Navigate to the Repository Folder**
- Change directories into the main repository folder:
  ```bash
  cd HPC-Variant-Calling
  ```

**3. Start the Program**
- Run the following command to start the interface:
  ```bash
  python CUI.py
  ```
- The "**[1] Main Menu**" page will then appear.

## Running Jobs

**4. Configure Script Variables**
- Click on the **[Modify Script Variables]** button, which will take you to the "**[2] Variable Configuration Menu**" page. 
- On that page, first click the **[General]** button. Then modify the following values:
   - **curr_ID**: Enter the ID you want to denote your current run through the workflow.
      - After entering your curr_ID, the CUI will automatically create a folder in the `1_qual_control/raw_data/` directory.
   - **anvil_username**: Enter the username you use for SSH access to Anvil (e.g., `x-someusername`). Press Enter to receive a completion message. This will automatically fill in your Anvil allocation ID.
   - **my_ID**: If you want to specify a different allocation ID, enter it here.
   - **Other Variables**: Adjust the additional mandatory values on this page. For help, click the **[Help]** button next to each variable.

**5. Modify Other Script Variables (Optional)**
- Click the **[Back]** button at the bottom to return to the "**[2] Variable Configuration Menu**".
- Select another script to modify, following the same steps as above.
- If you do not change a value, the default will be used. You can view defaults via the **[Help]** buttons.

**6. Add Data**
- Open another tab of the command line (that you haven't ssh'd into yet).
- Use `sftp` to transfer your data into the `1_qual_control/raw_data/curr_ID` folder (replace `curr_ID` with the value you chose).  
  If you need help with SFTP, refer to this page: [SFTP guide](https://github.com/HelloWorld7-beep/Wiki_Test_Variant_Calling/wiki/Miscellaneous#how-to-use-sftp)

**7. Modify Other Script Variables (Optional)**
- Click the **[Back]** button at the bottom to return to the "**[2] Variable Configuration Menu**".
- Select another script to modify, following the same steps as above.
- If you do not change a value, the default will be used. You can view defaults via the **[Help]** buttons.

**8. Review Your Configuration**
- On the "**[1] Main Menu**" page, click **[View Current Config Choices]**.
- This opens the "**[3] View All Configurations**" page, where you can scroll through all the updated variable values from the config file.

**9. Run Batch Script Jobs**
- From the main menu, click **[Run Batch Jobs]**, which opens the "**[4] Run Batch Jobs**" page. 
- From there, select any task to execute the corresponding script.
  - For help with any task, click the **[Help]** button next to it.
  - After starting a script, a message (e.g., "Running batch job for batch_run_smth") will confirm the action.

## Other Functionality

**10. View or Cancel Running Jobs**
- From the main menu, select **[View/Cancel Job Runs]**. This will take you to the "**[5] Viewing & Cancelling Running Jobs**" page. From there:
  - Click **[Show the running jobs]** to display them.
  - To cancel a job, copy the `run_id` (the number under "JOBID"), paste it into the input box, and press Enter. You should see a "Cancelled!" message.
  - **Tip:** To copy/paste text in the CUI, hold Shift and drag to select, then use `Ctrl+C` to copy and `Ctrl+V` to paste.

**11. View Error and Log Files**
- From the main menu, select **[View Error/Log Files]** to open the "**[6] Viewing Error & Output Logs**" page.
  - Click **[Show the possible logs to view]** to list all available logs.
  - Copy the number after `.e` or `.o` (e.g., `11960160` from `./scripts/logs/run_A.e11960160`).
  - Enter this number in the `run_ID` input box and press Enter.
  - Click **[Show the error log]** or **[Show the output log]** to view the corresponding log for that run.

---