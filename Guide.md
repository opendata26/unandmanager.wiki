## Only for 32gb wiiu's (8gb support next week)
### linux
First download and extract [this](https://github.com/opendata26/Nand-Manager/releases).
Secondly run sudo lsblk in the terminal and put your sdcard in then run sudo lsblk again and note down the the new entry (like sdb).
Now CD into the directory containing nand_manager and run sudo ./nand_manager /dev/<\the entry you noted down earlier/> /dev/<\the entry you noted down earlier/> .
A window will appear, select the directory that you want to save the backup to by clicking the button that has the text "(none)".
Now click read, the progress text in the middle will display a counter of the current progress and will reset once it's done.
Now you can exit the programme if you ever want to restore your backup do exactly the same but select the folder you have your backup in and click write (this can take up to 3 hours).

### macOS
First download and extract [this](https://github.com/opendata26/Nand-Manager/releases).
Secondly run sudo diskutil list in the terminal and put your sdcard in then run sudo diskutil list again and note down the the new entry (like disk1).
Now CD into the directory containing nand_manager and run sudo ./nand_manager /dev/<\the entry you noted down earlier/> /dev/<\the entry you noted down earlier/> .
A window will appear, select the directory that you want to save the backup to by clicking the button that has the text "(none)".
Now click read, the progress text in the middle will display a counter of the current progress and will reset once it's done.
Now you can exit the programme if you ever want to restore your backup do exactly the same but select the folder you have your backup in and click write (this can take up to 3 hours).