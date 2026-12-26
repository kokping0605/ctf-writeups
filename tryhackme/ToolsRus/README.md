# ToolsRus

Practise using tools such as dirbuster, hydra, nmap, nikto and metasploit

Your challenge is to use the tools listed below to enumerate a server, gathering information along the way that will eventually lead to you taking over the machine.

This room will introduce you to the following tools: 
- Dirbuster
- Hydra
- Nmap
- Nikto
- Metasploit

**Room:** https://tryhackme.com/room/toolsrus

---
## Scenario

From the given IP address `10.48.163.46`, it is an web application.

<div align="center">
  
![](img/1.webapp.jpg)

</div>

### 1. What directory can you find, that begins with a "g"?

To enumerate the directory, we can utilize the `Dirbuster`. In Kali Linux, we launch `Dirbuster`, define the target URL `http://10.48.163.46` and the wordlist of `/usr/share/wordlists/dirbuster/directory-list-1.0.txt`. For the current enumeration, we uncheck the `Be Recursive` options to enhance the scanning speed. We can also adjust the number of threads to enhance the performance. Once the setting is done, we can start the enumeration.

<div align="center">
  
![](img/2.dirbuster_setting.jpg)

</div>

Once the enumeration is done, we only discover one directory that begins with a **"g"**. That is the directory we look for.

<div align="center">
  
![](img/3._enum_result.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`guidelines`

</details>

---

### 2. Whose name can you find from this directory?

To observe the name, we can go to the browser and append the directory after the IP address, `http://10.48.163.46/guidelines/` to explore it. One the page is opened, the name is shown.

<div align="center">
  
![](img/4._name_in_dir.jpg)

</div>

One can also utilize the `curl` command in the terminal to observe the directory
```curl
curl http://10.48.163.46/guidelines/
```

<div align="center">
  
![](img/5._name_in_dir_curl.jpg)

</div>

<details>
<summary><b>Answer</b></summary>

`bob`

</details>

---

### 3. What directory has basic authentication?
