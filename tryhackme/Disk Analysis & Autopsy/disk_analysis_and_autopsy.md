# Disk Analysis & Autopsy

This is a TryHackMe room regarding digital forensics with Autopsy. In the attached VM, there is an Autopsy case file and its corresponding disk image. After loading the `.aut` file, make sure to re-point Autopsy to the disk image file (`C:\Users\Administrator\Desktop\Case Files\HASAN2.E01`).

Ingest Modules were already run for your convenience. Your task is to perform a manual analysis of the artifacts discovered by Autopsy to answer the questions below.

This room should help to reinforce what you learned in the Autopsy room. Have fun investigating!

---

## Walkthrough & Setup

1. Connect to the VM, start **Autopsy** from the desktop, and click **Open Case**.
2. Navigate to the location of the case file (`.aut` extension) and select `Tryhackme.aut`.
3. After the case file loads in Autopsy, click **File** -> **Close Case**, and reopen the case again. This step ensures that Autopsy in the TryHackMe VM fully loads the case file and all its artifacts.

---

## Investigation Questions & Answers

### 1. What is the MD5 hash of the E01 image?
* **Method:** Navigate to **Data Sources** in the left panel and select the disk image (`HASAN2.E01`). In the bottom panel, switch to the **File Metadata** tab to view the hash values for the image (including MD5 and SHA-1).
* **Answer:** `3f08c518adb3b5c1359849657a9b2079`

### 2. What is the computer account name?
* **Method:** Navigate to **Results** -> **Extracted Content** -> **Operating System Information** in the left panel. In the main **Listing** pane, the computer account name is displayed under the `Name` column in the `SYSTEM` row.
* **Answer:** `DESKTOP-0R59DJ3`

### 3. List all the user accounts. (alphabetical order)
* **Method:** Navigate to **Operating System User Account** in the left panel. In the **Listing** pane, all user accounts on the machine are displayed. Click on the `Username` column header to sort the accounts alphabetically (excluding default/system accounts).
* **Answer:** `H454N,joshwa,keshav,sandhya,shreya,sivapriya,srini,suba`

### 4. Who was the last user to log into the computer?
* **Method:** Under the same **Operating System User Account** section, click on the `Date Accessed` column header to sort the entries. Looking at the most recent timestamp in ascending order reveals the last user to log into the system.
* **Answer:** `sivapriya`

### 5. What was the IP address of the computer?
* **Method:** Typically, the registry key `SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces` contains the IP address, though it is empty in this case. Instead, checking **Installed Programs** reveals a networking tool named `Look@LAN 2.50 Build 35`. Navigating to its installation directory at `Program Files (x86)\Look@LAN` under the data source reveals several configuration files. Inspecting the text of `irunin.ini` reveals the `%LANIP%` variable.
* **Answer:** `192.168.130.216`

### 6. What was the MAC address of the computer? (XX-XX-XX-XX-XX-XX)
* **Method:** Within the same `irunin.ini` file from the previous question, the `%LANNIC%` variable displays the MAC address (`0800272cc4b9`). Format it with hyphens as requested.
* **Answer:** `08-00-27-2c-c4-b9`

### 7. What is the name of the network card on this computer?
* **Method:** Network card details are stored in the registry under `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkCards`. To view this in Autopsy, go to **Operating System Information**, select the `SOFTWARE` source file, and switch to the **Application** tab in the bottom panel. Navigate to `Root/Microsoft/Windows NT/CurrentVersion/NetworkCards` and click the subkey folder (`2`) to view the `Description` value.
* **Answer:** `Intel(R) PRO/1000 MT Desktop Adapter`

### 8. A user bookmarked a Google Maps location. What are the coordinates of the location?
* **Method:** Navigate to **Web Bookmarks** in the left panel and locate the Google Maps URL in the **Listing** pane. The coordinates are displayed directly in the bookmark's `Title`.
* **Answer:** `12°52'23.0"N 80°13'25.0"E`

### 9. A user has his full name printed on his desktop wallpaper. What is the user's full name?
* **Method:** Custom user wallpapers are stored in `Users\<USERNAME>\AppData\Roaming\Microsoft\Windows\Themes` (specifically in the `TranscodedWallpaper` file). Checking each user's directory reveals that `joshwa`'s wallpaper contains his full name printed on the image.
* **Answer:** `Anto Joshwa`

### 10. A user had a file on her desktop. It had a flag but she changed the flag using PowerShell. What was the first flag?
* **Method:** Checking each user's Desktop folder (`Users\<USERNAME>\Desktop`) reveals a text file named `shreya.txt` on `shreya`'s desktop containing `flag{I_changed_it}`. Since it was modified via PowerShell, inspect her PowerShell command history located at `Users\shreya\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt`. The history reveals the initial command: `Add-Content .\shreya.txt 'flag{HarleyQuinnForQueen}'`.
* **Answer:** `flag{HarleyQuinnForQueen}`

### 11. The same user found an exploit to escalate privileges on the computer. What was the message to the device owner?
* **Method:** On `shreya`'s desktop (`Users\shreya\Desktop`), there is a PowerShell script named `exploit.ps1`. Viewing the text content of this script reveals the payload message intended for the administrator/device owner.
* **Answer:** `flag{I-hacked-you}`

### 12. 2 hack tools focused on passwords were found in the system. What are the names of these tools? (alphabetical order)
* **Method:** 
  1. Navigate to **Views** -> **File Types** -> **By Extension** -> **Executable** -> `.exe` in the left panel. Reviewing the executables reveals `mimikatz.exe`, a well-known credential dumping tool.
  2. Navigate to **Results** -> **Extracted Content** -> **Run Programs** to check prefetch execution artifacts. Reviewing the list reveals `LAZAGNE.EXE`, an open-source post-exploitation password recovery tool.
* **Answer:** `Lazagne, mimikatz`

### 13. There is a YARA file on the computer. Inspect the file. What is the name of the author?
* **Method:** YARA rule files typically use the `.yar` extension. Perform a **Keyword Search** (top right) for `.yar` using **Exact Match**. The results show a shortcut file `kiwi_passwords.yar.lnk` pointing to `C:\Users\H454N\Desktop\mimikatz_trunk\kiwi_passwords.yar`. Navigating to `Users\H454N\Downloads` reveals the archive `mimikatz_trunk.zip`, which contains `kiwi_passwords.yar`. Inspecting the file metadata header shows the author.
* **Answer:** `Benjamin DELPY (gentilkiwi)`

### 14. One of the users wanted to exploit a domain controller with an MS-NRPC based exploit. What is the filename of the archive that you found? (include the spaces in your answer)
* **Method:** The MS-NRPC vulnerability is commonly known as **Zerologon**. Perform a **Keyword Search** in Autopsy for `Zerologon`. Inspecting the search results and shortcut artifacts reveals the archive downloaded in `sandhya`'s Downloads folder.
* **Answer:** `2.2.0 20200918 Zerologon encrypted.zip`
