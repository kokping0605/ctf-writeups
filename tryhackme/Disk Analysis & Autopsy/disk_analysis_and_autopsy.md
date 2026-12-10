# Disk Analysis & Autopsy
This is a TryHackMe room regarding digital forensic with Autopsy. In the attached VM, there is an Autopsy case file and its corresponding disk image. After loading the .aut file, make sure to re-point Autopsy to the disk image file.
<img width="645" height="225" alt="image" src="https://github.com/user-attachments/assets/e86e449b-5fe9-4f4b-a335-eba0af0f2425" />

Ingest Modules were already ran for your convenience.

Your task is to perform a manual analysis of the artifacts discovered by Autopsy to answer the questions below.

This room should help to reinforce what you learned in the Autopsy room. Have fun investigating!


**Walkthrough**

Connect to VM, start Autopsy from the desktop and click Open Case.
<img width="858" height="434" alt="image" src="https://github.com/user-attachments/assets/cd582f02-f255-42a7-95f0-a9cf6cc30eb2" />

Navigate to the location of the case file. The case file is with the extension of .aut. Open the selected case file (Tryhackme.aut). After the case file is loaded to Autopsy, click file, select **close case**, and **reopen the case** again. This step is to ensure that the Autopsy in TryHackMe VM can fully loaded the case file.

<img width="688" height="508" alt="image" src="https://github.com/user-attachments/assets/b0fecd4e-aff8-4edb-96b6-5b06d64e5a87" />

<img width="919" height="517" alt="image" src="https://github.com/user-attachments/assets/7c7ac2b7-7cca-430e-976b-326bf82c0945" />


1. What is the MD5 hash of the E01 image?
From the data source, there is the disk image (HASAN2.E01). Click on the image and navigate to the File Metadata at the bottom panel. The hash values for the image are provided, including MD5, and SHA-1.
<img width="869" height="435" alt="image" src="https://github.com/user-attachments/assets/e96f8178-fa60-4150-8518-ffa2aa5aa95f" />
