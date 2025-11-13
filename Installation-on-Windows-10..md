## Check you're on Windows 10 17063 or newer.
Before you download anything we suggest checking you have Windows 10 17063 or newer; this is due to a limitation of the script which is documented [here](https://github.com/hemiipatu/MinecraftPortable/issues/2). You can check the build you're on by using _'Windows Key + R'_ and typing: _'msinfo32'_ in the run window.

This will open a new window named _'system information'_. Presented in the right panel under _'item'_ you will find _'version'_ and next to this you will find the build version.

Notes: _The script is confirmed working on Windows 10 (17063) and 11. Support for versions other than these will not be given._

## Create a directory for Minecraft [optional].
Once you've confirmed you're on Windows 10 17063 or newer create a new directory _(folder)_ anywhere you want and open command prompt.

## Navigate to the directory in command prompt.
When ready, navigate to the directory where you want _start_minecraft.bat_ downloaded by using the `cd` command as follows; `cd \path\to\your\directory`

## Download and run _start_minecraft.bat._
Option 1 (cmd): In the same window where you ran the `cd` command enter; `curl https://raw.githubusercontent.com/hemiipatu/MinecraftPortable/master/start_minecraft.bat > start_minecraft.bat`

Option 2 (ps1): In the same windows where you ran the `cd` command enter; `curl https://raw.githubusercontent.com/hemiipatu/MinecraftPortable/master/start_minecraft.ps1 > start_minecraft.ps1`

Depending on the option chosen above you should see _'start_minecraft.bat'_ or _'start_minecraft.ps1'_ in the folder you created. Run the file and the download, installation, and setup of the portable Minecraft environment will begin - once complete. The game will start.