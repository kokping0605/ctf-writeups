# Intermediate Nmap

You've learned some great nmap skills! Now can you combine that with other skills with netcat and protocols, to log in to this machine and find the flag? This VM 10.49.187.49 is listening on a high port, and if you connect to it it may give you some information you can use to connect to a lower port commonly used for remote access!

**Room:** https://tryhackme.com/room/intermediatenmap

---

From the information given, we know that the target machine with the IP address of `10.49.187.49` is listening on a high port. By default, Nmap only scans for the top 1000 port. Thus, we need to perform a **full port scan** to identify the **high open port**. This can be achieved with the following command:
```nmap
nmap -sT -p- 10.49.187.49
```

```
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-21 22:47 +0800
Nmap scan report for 10.49.187.49
Host is up (0.076s latency).
Not shown: 65531 closed tcp ports (conn-refused)
PORT      STATE    SERVICE
22/tcp    open     ssh
2222/tcp  open     EtherNetIP-1
13080/tcp filtered unknown
31337/tcp open     Elite

Nmap done: 1 IP address (1 host up) scanned in 516.25 seconds
```
From the scanning result, it shows that there are two high ports, namely `13080` and `31337`. For `13080`, the scanning result shown that the port is `filtered`, in which the port is blocked. Thus, we can focus on interact with `31337`. To interact with that port, we can use `netcat` to achieve it by the following command:
```netcat
nc 10.49.187.49 31337
```
