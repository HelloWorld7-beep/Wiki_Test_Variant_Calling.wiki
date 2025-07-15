
# List of possible errors:

## [2] Variable Configuration Menu:
* This value is invalid. Please exit this page, come back and enter a correct value.
   * This means that your input into the value for the variable is not possible. For instance, in the case of numerical variables please enter only numbers without spaces, letters, or other symbols. Also, in general symbols such as !@#$%... or spaces are not allows, only letters, numbers, dashes, periods, and underscores.
## [4] Run Batch Jobs:
* ERROR: 'sbatch' command not found
   * Means that you need to ensure Slurm is installed and in your PATH.
* ERROR: sbatch: error: Batch job submission failed: Invalid account or account/partition combination specified
   * This means that the allocation ID is not correct. Go back to the **[1] Main Menu** page, click the **[Modify Script Variables]** button, select **[General]** then EITHER put in your "**anvil_username**" (ex. x-username) OR if you know your own allocation ID, put it into "**my_ID**".

## [5] Viewing & Cancelling Running Jobs:
* Update button not working
   * If you click the Update button and nothing happens on screen, this most likely means nothing has changed in terms of the jobs runs. For instance, nothing changes if all the jobs are currently pending. Meanwhile, if the jobs are actually running, the time column will change when you press the update button.