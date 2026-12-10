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
From the data source, there is the disk image (`HASAN2.E01`). Click on the image and navigate to the **File Metadata** at the bottom panel. The hash values for the image are provided, including MD5, and SHA-1.

<img width="869" height="435" alt="image" src="https://github.com/user-attachments/assets/0d098cf0-8058-493d-b8dc-f4499bd8d107" />

---

### 2. What is the computer account name?
Navigate to **Operating System Information** at the left panel. In **Listing**, the name of computer account is displayed in the `SYSTEM` row.

<img width="845" height="440" alt="image" src="https://github.com/user-attachments/assets/c157f794-3f6d-4fed-91e3-7345d84fc168" />


---

### 3. List all the user accounts. (alphabetical order)
To list out all user accounts under the system, we first navigate to **Operating System User Account** at the left panel. In **Listing**, all the user accounts in the machine are listed. One can click on the header (`Username`) to sort the user account.

<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/4cd04677-a5b7-4737-9ca1-5d5669fc782c" />

---

### 4. Who was the last user to log into the computer?
To check the last user who log into the computer, we can do under the same section. Under the listing of **Operating System User Account**, click on the `Date Accessed` header to sort the order. With the last row of ascending order, we can find out the last user logged to the computer.

<img width="916" height="227" alt="image" src="https://github.com/user-attachments/assets/7afd3cf9-e086-4ab1-9064-fcc4c62d73c2" />

---

### 5. What was the IP address of the computer?
There are ways to find the IP address of the computer. The registry key of `SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces` may contains the IP address. However, there is no IP address in the registry for this case. Thus, we try to look into other artifacts. Under the **Installed Programs**, we found a suspicious program of `Look@LAN 2.50 Build 35`. Based on its name, it might relate to networking, which probably have the information of IP address.

<img width="880" height="441" alt="image" src="https://github.com/user-attachments/assets/a457b491-8a89-48ee-bb6f-cc0cca56d781" />

Thus, we found the location of the program file. Under the `Program Files (x86)`, there is a program file named `Look@LAN`. Click on the file, there are number of configuration files. We start our investigation to find the information.

<img width="908" height="247" alt="image" src="https://github.com/user-attachments/assets/5a8d0619-6900-44dc-b0b9-b1f8dbb714b5" />

In the file named `irunin.ini`, there is a variable of `LANIP` with the corresponding IP address.

<img width="836" height="543" alt="image" src="https://github.com/user-attachments/assets/e9eb8c03-1c4a-4753-86e8-181c40bc1e3b" />

---

### 6. What was the MAC address of the computer? (XX-XX-XX-XX-XX-XX)
Under the same file as in the previous question, it has revealed the corresponding MAC address. The variable of `LANNIC` is the MAC address of the computer.

<img width="866" height="160" alt="image" src="https://github.com/user-attachments/assets/787b5a05-eac8-488e-a2b1-75c77b76b028" />

---

### 7. What is the name of the network card on this computer?
The information of the network card can be found under the registry key of `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WindowsNT\CurrentVersion\NetworkCards` (based on Google result). To navigate to the registry, we go to **Operating System Information** at the left panel and click on `SOFTWARE` in the **Listing**. Then, select **Application** at the bottom panel and navigate as follows: `Root/Microsoft/WindowNT/NetworkCards`. Click on the folder under the `NetworkCards` and the name of the network interface card are shown.

<img width="845" height="423" alt="image" src="https://github.com/user-attachments/assets/531050b2-881c-4e9d-86ac-f79661966365" />

<img width="839" height="113" alt="image" src="https://github.com/user-attachments/assets/1152c17e-e3ce-48af-a60d-d283599f7852" />

---

### 8. A user bookmarked a Google Maps location. What are the coordinates of the location?
Go to **Web Bookmarks** at the left panel and find the link of Google Maps under **Listing**. The coordinates of the location are shown in the **Title**.

<img width="819" height="409" alt="image" src="https://github.com/user-attachments/assets/b554f542-e669-472b-b92e-ff7e14d0a5b0" />


---

### 9. A user has his full name printed on his desktop wallpaper. What is the user's full name?
The `User/USERNAME/AppData/Roaming/Microsoft/Windows/Themes` folder under each users keep the non-system (user) wallpaper. Navigate to the folder for each user will give us the information. The `Users/joshwa/AppData/Roaming/Microsoft/Windows/Themes` folder consists of a wallpaper with the user's full name.

<img width="811" height="406" alt="image" src="https://github.com/user-attachments/assets/9f6fc65e-39f7-43f7-9e49-51fa7f0d4407" />


---

### 10. A user had a file on her desktop. It had a flag but she changed the flag using PowerShell. What was the first flag?
We can check by go through `Users/USERNAME/Desktop` to look for the file for each user. In `shreya`'s desktop, we found a text file `shreya.text`, with a changed flag of `flag{I_changed_it}`.

<img width="824" height="414" alt="image" src="https://github.com/user-attachments/assets/70869673-fec3-4e1c-be67-13c709f7d0b8" />

As from the question, the user changed the flag via PowerShell. In PowerShell, every command run is kept in `ConsoleHost_history.txt`. We can look into that file for the further information. `/Users/USERNAME/AppData/Roaming/Microsoft/Windows/PowerShell/PSReadLine` is the location where the `ConsoleHost_history.txt` located. Inspecting the file, we can see some historical command, where there is an initial content of the file, reveal by the command `Add-Content .\shreya.txt 'flag{HarleyQuinnForQueen}'`.

<img width="758" height="378" alt="image" src="https://github.com/user-attachments/assets/f70238ea-4b63-4fc3-9f94-19439c8c7c90" />


---

### 11. The same user found an exploit to escalate privileges on the computer. What was the message to the device owner?
In `shreya`'s desktop, there is a powershell file named `exploit.ps1` with script to gain administrator privilege as per the comment. The flag is in the script.

<img width="757" height="382" alt="image" src="https://github.com/user-attachments/assets/360040ca-7c73-48a9-b1d1-762923232ffd" />


---

### 12. 2 hack tools focused on passwords were found in the system. What are the names of these tools? (alphabetical order)
Since they are hacking tools on Windows, we first focus on the executable file. Select **File Types**, **By Extension**, `.exe` at the right panel, we can see list of executable files. Looking into the files, we find something interesting. There is an executable named `mimikatz`, that is a password hacking tools focuses on extract plaintext passwords, password hashes, PINs, and Kerberos tickets from Windows memory.

<img width="827" height="412" alt="image" src="https://github.com/user-attachments/assets/46dfa53d-f79c-421f-8a4a-8f9d6ba62358" />


Other than that, we do not observe any other interesting executable file. We can then navigate to the **Run Programs** at the right panel to find the other programs. In the list, we found an suspicious program named `LAZAGNE.EXE`.

<img width="831" height="410" alt="image" src="https://github.com/user-attachments/assets/2937fc02-8212-4366-998b-02e1c7d045c8" />


After do some Google search, we found that it is an open-source password retrieving tool that used during the post-exploitation.

<img width="835" height="175" alt="image" src="https://github.com/user-attachments/assets/d3604990-3dfe-4fc2-92de-54117449188b" />


---

### 13. There is a YARA file on the computer. Inspect the file. What is the name of the author?
YARA file normally ends with the extension of `yar`. Thus, we can utilize the search box in Autopsy to look for the file. Setting the searching word of `yar` with exact match, Autopsy will then return the result related to the searched word.

<img width="821" height="427" alt="image" src="https://github.com/user-attachments/assets/cc6a3074-9272-4db1-aa0c-020a0f014e81" />


From the returned result, we observe that is a file named `kiwi_passwords.yar.lnk`.

<img width="881" height="240" alt="image" src="https://github.com/user-attachments/assets/c4e8dfb3-bb28-40e0-b63b-898164d4f41a" />

Doing a Google search, we can found the author of this YARA rule file, that is available on Github.

<img width="784" height="372" alt="image" src="https://github.com/user-attachments/assets/e055b710-9fda-49ce-b842-8f414a28e277" />

Alternatively, we can also look into the content of the file found. It shows the path of `C:\Users\H454N\Desktop\mimikatz_trunk`. We navigate to the path, but there is not such a file. However, we found the `mimikatz_trunk` zip file in the **Downloads** of the same user. Looking into the zip file, we found the YARA rule files, in which the name of author is written inside the file.

<img width="784" height="154" alt="image" src="https://github.com/user-attachments/assets/d3c2a598-0e15-469f-93b6-de862bbfd1bb" />

<img width="813" height="408" alt="image" src="https://github.com/user-attachments/assets/a6d71430-da14-4951-96aa-5d14593553e2" />

---

### 14. One of the users wanted to exploit a domain controller with an MS-NRPC based exploit. What is the filename of the archive that you found? (include the spaces in your answer)
We first look for the MS-NRPC based exploit on Google and we found that it also has the name of Zerologon. It is an exploit focuses on hacking the domain controller.

<img width="814" height="171" alt="image" src="https://github.com/user-attachments/assets/366dbaca-a996-4ee7-8df1-259415736e06" />

We perform the keyword search of "Zerologon" in Autopsy. From the returned result, we found the corresponding exploit file name.

<img width="975" height="486" alt="image" src="https://github.com/user-attachments/assets/8ac42172-6151-49f8-8575-c4a0f1c926c3" />
