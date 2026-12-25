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

From the given IP address, it is an web application.

### 1. What directory can you find, that begins with a "g"?

To enumerate the directory, we can utilize the `Dirbuster`. In Kali Linux, we launch `Dirbuster`, define the target URL `http://` and the wordlist of 
