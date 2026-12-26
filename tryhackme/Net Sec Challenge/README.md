# Net Sec Challenge

Use this challenge to test your mastery of the skills you have acquired in the Network Security module. All the questions in this challenge can be solved using only `nmap`, `telnet`, and `hydra`

### 1. What is the highest port number that is open and less than 10,000?

To identify the highest open port that is less than 10,000, we can utlize `Nmap` to perform the port scan. `Nmap` scans 1000 top popular port by default. To ensure that ports belows 10,000 to be scanned, we use the `-p` flag to define the port to be scan.
