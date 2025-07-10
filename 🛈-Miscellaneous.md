# How to Use SFTP

SFTP (Secure File Transfer Protocol) is a secure method for transferring files between computers. In this workflow, you will need to use SFTP to transfer files from your local computer to Anvil, or to whichever HPC cluster you are using.

## Steps:

1. Open your command line interface (Terminal, Command Prompt, etc.).
2. Connect to your HPC cluster using SFTP. For example:
   ```
   sftp x-username@anvil.rcac.purdue.edu
   ```
   Replace `x-username` and the address with your actual username and the address of your HPC cluster (the same one you use for SSH).
3. To transfer a file from your local machine to the HPC cluster, use the `put` command:
   ```
   put /local/file/path /remote/file/path
   ```
4. To transfer files from the HPC cluster to your local machine, use the `get` command:
   ```
   get /remote/file/path /local/file/path
   ```
## Tips:
   - `/local/file/path`: The complete (absolute or relative) path to the file on your local machine. You can get this in Windows by right-clicking a file and choosing the option 'Copy as path'
   - `/remote/file/path`: The desired destination path on the HPC cluster. You can use the `pwd` command within the SFTP prompt to display the current directory you're in, on the remote system.

   - Type `help` within the SFTP prompt to see available commands.

# How to Git Clone:
Git clone is when you "clone" or make a copy of some GitHub repository into your local system. It is used so that you can use and modify code without needing permissions for the original repository.

## Steps:
1. Go to the command line window.
2. Go to your in HPC this is reached by doing `ssh x-yourusername@anvil.rcac.purdue.edu.`
3. Change to whichever folder you would like to keep this repository in, by using `cd <some/folder/path>`
4. Type `git clone <githublink>`, where <githublink> is the link you get by going to the GitHub page, clicking the green Code button, then copying the HTTPS link. See below:
<img width="959" alt="image" src="https://github.com/user-attachments/assets/9eb2ccd9-6d7e-4546-87b2-da048a4fdadc" />
5. Done!