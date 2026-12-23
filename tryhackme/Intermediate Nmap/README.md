# Intermediate Nmap

You've learned some great nmap skills! Now can you combine that with other skills with netcat and protocols, to log in to this machine and find the flag? This VM 10.49.187.49 is listening on a high port, and if you connect to it it may give you some information you can use to connect to a lower port commonly used for remote access!

**Room:** https://tryhackme.com/room/intermediatenmap

---

From the information given, we know that the target machine with the IP address of `10.49.187.49` is listening on a high port. By default, Nmap only scans for the top 1000 port. Thus, we need to perform a **full port scan** to identify the **high open port**. This can be achieved with the following command:
```nmap
nmap -sT -p- 10.49.187.49
```
In this command, `-sT` tells the nmap to perform the scan via TCP 3-way handshake to identify the port, while `-p-` flag is to trigger the full port scan. The scanning result is shown in the figure below.

<div align="center">
  
![](img/1.Nmap_scan_result.jpg)

</div>

From the scanning result, it shows that there are two high ports, namely `13080` and `31337`. For `13080`, the scanning result shown that the port is `filtered`, in which the port is blocked. Thus, we can focus on interact with `31337`. To interact with that port, we can use `netcat` to achieve it by the following command:
```netcat
nc 10.49.187.49 31337
```
This command will use `netcat` to connect to the target machine at the port `31337`, since we already know that the machine is listening on a high port. The result is shown as follows:

<div align="center">
  
![](img/2.nc_result.jpg)

</div>

From the result, it shows two lines of text, that seems like set by the user. From the text, we can know that it is a username and password pair of `ubuntu:Dafdas!!/str0ng`. With this information, we can then try to connect to the lower port for remote access, that is `SSH` at port `22`, as per our previous scanning result. We can connect to the target with the command:
```ssh
ssh ubuntu@10.49.187.49
```
By entering the password, we can successfully login to the target system, as shown in the figure below.

<div align="center">
  
![](img/3.ssh_login.jpg)

</div>

After login to the machine, we can then navigate in the directory to find the flag. The figure shows the process of finding the flag.

<div align="center">
  
![](img/4.flag.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`flag{251f309497a18888dde5222761ea88e4}`

</details>
