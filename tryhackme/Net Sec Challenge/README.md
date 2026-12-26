# Net Sec Challenge

Use this challenge to test your mastery of the skills you have acquired in the Network Security module. All the questions in this challenge can be solved using only `nmap`, `telnet`, and `hydra`.

---

### 1. What is the highest port number that is open and less than 10,000?

To identify the highest open port that is less than 10,000, we can utlize `Nmap` to perform the port scan. `Nmap` scans 1000 top popular port by default. To ensure that ports belows 10,000 to be scanned, we use the `-p` flag to define the port to be scan. The command is as follows:
```nmap
nmap -sT -p1-9999 10.48.191.233
```

The flag of `-p1-9999` tells Nmap to perform the scan on port 1 to port 9999. From the scanning result, we can then identify the highest open port below 10,000.

<div align="center">
  
![](img/01.highport.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`8081`

</details>

---

### 2. There is an open port outside the common 1000 ports; it is above 10,100. What is it?

From the information given, we know that the open port is **above 10,100**. Thus, we can let `Nmap` to perform the scan agaist the ports above 10,100. We can let `Nmap` to scan port 10,101 to port 11,100 by `-p10101-11100`
```nmap
nmap -sT -p10101-11100 10.48.191.233
```

The scanning result reveals the open port.

<div align="center">
  
![](img/02.port10101.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`10121`

</details>

---

### 3. How many TCP ports are open?

To identify the total TCP open ports, we need to perform a **full port scan**. This can be achieve by using the `Nmap` flag of `-p-`. The flag `-T4` tells Nmap to perform an agressive scan to enhance the scanning speed.
```nmap
nmap -sT -p- -T4 10.48.191.233
```

<div align="center">
  
![](img/03.fullport.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`7`

</details>

---

### 4. On port 80, what is the service version value?

To check the service version on port 80, we can do this with `telnet` to perform a `banner grabbing`. We can use `telnet` to connect to port `80`.
```telnet
telnet 10.48.191.233 80
```

From the return result, we can identify the service version value under the `Server` header.

<div align="center">
  
![](img/04.telnet80.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`THM{MySpecialServer007}`

</details>

---

### 5. What is the flag hidden in the SSH server header?

We can perform this using the similar technique as in the previous question. We can use `telnet` to connect to the `SSH` port, that is port `22`.
```telnet
telnet 10.48.191.233 22
```

<div align="center">
  
![](img/05.telnet22.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`THM{946219583339}`

</details>

---

### 6. We have an FTP server listening on a nonstandard port. What is the version of the FTP server?

From the previous scanning result of `Nmap`, we do not observe any `FTP` service. Only port `10121` with a service of `unknown`. Thus, we can perform Nmap scan on port 10121 with `-sV` flag to detect the service version.
```nmap
nmap -sT -sV -p10121 10.48.191.233
```

<div align="center">
  
![](img/06.ftpver.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`vsftpd 3.0.5`

</details>

---

### 7. We learned two usernames using social engineering: eddie and quinn. What is the flag hidden in one of these two account files and accessible via FTP?

To access the FTP, we need the username and the corresponding **password**. Since we already have the username, we can then focus on cracking their password to gain the access. This can be done by using `Hydra`. We can first keep two username in a text file, for instanse `usr.txt`. The command is as follows:
```hydra
hydra -L usr.txt -P /usr/share/wordlists/rockyou.txt -s 10121 ftp://10.48.191.233
```

The `-L` flag tells Hydra the wordlist of users, while `-P` tells the wordlist of passwords. The `rockyou.txt` is a famous password wordlist leaked from a data breach, in which all passwords are stored in plaintext. The `-s` flag defines the target port. Hydra successfully crack the password for the two users.

<div align="center">
  
![](img/07.hydra.jpg)

</div>

With the password, we can then login to the FTP server to get the flag. The FTP connection is perform as follows:
```ftp
ftp -P 10121 10.48.191.233
```

User will be prompted to input the username and the password. In the correct account, we can find the flag. Using the `get` command, we can download the flag to our host machine, and use the `cat` command to observe the flag. 

<div align="center">
  
![](img/08.ftpflag.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`THM{QUINN_IS_BACK007}`

</details>

---

### 8. Browsing to `http://10.48.191.233:8081` displays a small challenge that will give you a flag once you solve it. What is the flag?

Reaching to the `http://10.48.191.233:8081` in browser, it is a Nmap challenge to evade the IDS detection. 
<div align="center">
  
![](img/09.challenge.jpg)

</div>

We can use TCP `Null Scan` with the flag of `-sN`. Since none of the TCP flag is set in the `Null Scan`, this can help to avoid the IDS detection.
```nmap 
nmap -sN 10.48.191.233
```

<div align="center">
  
![](img/10.snscan.jpg)

![](img/11.chagflag.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`THM{NMAP_CHAMPION001}`

</details>
