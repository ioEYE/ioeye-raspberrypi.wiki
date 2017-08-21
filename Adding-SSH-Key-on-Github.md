1. Create an account on https://github.com/ (if not already).    

2. If on windows, install git-for-windows, as per the instructions listed [here](https://github.com/ioEYE/ioeye-maestro-e220/wiki/Installing-Git-For-Windows-on-Windows).    

3. Fire a terminal-window on linux/windows machine, and enter the following command

   **ssh-keygen -t rsa**

   Keep pressing enter, **without typing anything else**

4. Open another terminal-window on linux/windows machine, and open the following file 

   **.ssh/id_rsa.pub** (linux)      
   **.ssh\id_rsa.pub** (windows)

5. Copy the entire content.

6. Login into your github-account, and go to **Settings** => **SSH and GPG keys** => **New SSH Key**, and add the copied content (of step 5.) there.
