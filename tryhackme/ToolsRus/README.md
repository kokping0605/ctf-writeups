# ToolsRus

<div align="center">
  
![](img/00.toolsrus.jpeg)

</div>

Practise using tools such as dirbuster, hydra, nmap, nikto and metasploit

Your challenge is to use the tools listed below to enumerate a server, gathering information along the way that will eventually lead to you taking over the machine.

This room will introduce you to the following tools: 
- Dirbuster
- Hydra
- Nmap
- Nikto
- Metasploit

**Room:** https://tryhackme.com/room/toolsrus

## Scenario

From the given IP address `10.48.163.46`, it is an web application.

<div align="center">
  
![](img/01.webapp.jpg)

</div>

---

### 1. What directory can you find, that begins with a "g"?

To enumerate the directory, we can utilize the `Dirbuster`. In Kali Linux, we launch `Dirbuster`, define the target URL `http://10.48.163.46` and the wordlist of `/usr/share/wordlists/dirbuster/directory-list-1.0.txt`. For the current enumeration, we uncheck the `Be Recursive` options to enhance the scanning speed. We can also adjust the number of threads to enhance the performance. Once the setting is done, we can start the enumeration.

<div align="center">
  
![](img/02.dirbuster_setting.jpg)

</div>

Once the enumeration is done, we only discover one directory that begins with a **"g"**. That is the directory we look for.

<div align="center">
  
![](img/03.enum_result.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`guidelines`

</details>

---

### 2. Whose name can you find from this directory?

To observe the name, we can go to the browser and append the directory after the IP address, `http://10.48.163.46/guidelines/` to explore it. One the page is opened, the name is shown.

<div align="center">
  
![](img/04._name_in_dir.jpg)

</div>

One can also utilize the `curl` command in the terminal to observe the directory
```curl
curl http://10.48.163.46/guidelines/
```

<div align="center">
  
![](img/05._name_in_dir_curl.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`bob`

</details>

---

### 3. What directory has basic authentication?

From the scanning result of `Dirbuster`, we found that there is a directory that begins with **p** return a HTTP code of `401`. Since `HTTP 401` code indicate unsuccessful request due to **lack valid authentication credential**. Thus, that is the target directory.

<div align="center">
  
![](img/06.authentication.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`protected`

</details>

---

### 4. What is bob's password to the protected part of the website?

To discover bob's password to the protected part, we can utilize `Hydra`. Hydra is a tool to crack the login credential. We can utlize the following command to crack bob's password:
```hydra
hydra -l bob -P /usr/share/wordlists/rockyou.txt http-get://10.48.163.46/protected/
```

The `-l` flag define the input usermane, while `-P` is the password wordlist that use to crack the password. The `rockyou.txt` is a famous wordlist comes from a December 2009 data breach at RockYou, an American social-media widget and app company that exposed over 32 million user accounts—with passwords stored in plaintext. With Hydra, we successfully discover bob's password.

<div align="center">
  
![](img/07.hydra.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`bubbles`

</details>

---

### 5. What other port that serves a webs service is open on the machine?

To discover the port, `Nmap` is the tool for port scanning. We can use the following Nmap command to perform the port scan:
```nmap
nmap -sT 10.48.163.46 
```

From the scanning result, it shows that port `1234` and port `8009` are running with other services. 

<div align="center">
  
![](img/08.nmap.jpg)

</div>

We try to look for these service from browser. When we reach to `http://10.48.163.46:1234/`, the interface shows that it is a `Apache Tomcat` page. Thus, we can confirm that this port is running as web service.

<div align="center">
  
![](img/09.port.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`1234`

</details>

---

### 6. What is the name and version of the software running on the port from question 5?

As from the previous question, the version of the software has already shown in the title.

<details>
<summary><b>Answer</b></summary>

`Apache Tomcat/7.0.88`

</details>

---

### 7. Use Nikto with the credentials you have found and scan the /manager/html directory on the port found above. How many docume0

We can scan the `http://10.48.163.46:1234/manager/html` using `Nikto` with the following command:
```nikto
nikto -h http://10.48.163.46:1234/manager/html -id bob:*** 
```

In this command, the flag `-h` stand for our target host, that is the web application we want to scan. `-id` is the flag to define the username and password pair for authentication. Note that `***` in the command shoud be replace with the password found in the previous question. In Nikto, we need to define the method when dealing with `HTTP`. Since we want to access to the directory, we need to use `http-get`. The scanning result is shown as follows

<div align="center">
  
![](img/10.nikto1234.jpg)

</div>

From the scanning result, it does not reveal any useful information related to **docume0**. Thus, we then try to access to the directory `(http://10.48.163.46:1234/manager/html)` directly through the browser.

<div align="center">
  
![](img/11.web1234.jpg)

</div>

<div align="center">
  
![](img/12.webdoc.jpg)

</div>

From the dashboard, we found that there are 5 application with the session of 0.

<details>
<summary><b>Answer</b></summary>

`5`

</details>

---

### 8. What is the server version?

To identify the server version, we can use `Nikto` or `Nmap` to achieve it. The Nikto command is as follows:

```nikto
nikto -h http://10.48.163.46 
```

Following is the output of `Nikto`, reveal with the server version.

<div align="center">
  
![](img/13.serverver.jpg)

</div>

The `Nmap` command to detect the service version is by input the flag of `-sV`:
```nmap
nmap -sT -sV -p22,80,1234,8009 10.48.163.46
```

The scanning output is shown as follows:

<div align="center">
  
![](img/14.nmapver.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`Apache/2.4.18`

</details>

---

### 9. What version of Apache-Coyote is this service using?

The version of Apache-Coyote has been revealed in both `Nikto` scan in **Question 7** and `Nmap` scan in **Questin 8**

<details>
<summary><b>Answer</b></summary>

`1.1`

</details>

---

### 10. Use Metasploit to exploit the service and get a shell on the system. What user did you get a shell as?

First, we start `Metasploit` with the command `msfconsole`:

<div align="center">
  
![](img/15.msfconsole.jpg)

</div>

Then, we can start to search for the exploit related to our target, that is `Tomcat`. We can use the following command to perform the searching:
```metasploit
msf > search type:exploit tomcat
```

The output shows with number of exploits related to Apache Tomcat.

<div align="center">
  
![](img/16.search.jpg)

</div>

From the result, we found that the exploit `11` and `16` can allow the attacker to gain `code execution`. Thus,  we further explore the two exploit. We can select the exploit by the `number` or the `name` ifself. For instance:
```metasploit
msf > use exploit/multi/http/tomcat_mgr_deploy
msf > use 11
```

After selecting the exploit, we can use the `info` command to get the information related to the selected exploit. Figure below shows the info related to two targeted exploit:

<div align="center">
  
![](img/17.exploit1.jpg)

![](img/18.exploit2.jpg)

</div>

After selecting the correct exploit, we can use the `show option` command to see the available option to configure. We can then do the configuration using the `set` command.

<div align="center">
  
![](img/19.msfset.jpg)

</div>

Once the setting is done, we can run the exploit using the `run` command. We can then get a `meterpreter` shell with a correct exploit.

<div align="center">
  
![](img/20.meterpreter.jpg)

</div>

In the `meterpreter` shell, we can run the `getuid` command to get the user that is running as on the host.

<div align="center">
  
![](img/21.user.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`root`

</details>

---

### 11. What flag is found in the root directory?

We can use the `search` command to look for the target file and `cat` command to observe the target file. The figure shows the process of revealing the flag.

<div align="center">
  
![](img/22.flag.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`ff1fc4a81affcc7688cf89ae7dc6e0e1`

</details>
