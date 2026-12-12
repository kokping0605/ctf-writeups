# Web Investigation

Examine network traffic with Wireshark to investigate web server compromise, identify SQL injection, extract attacker credentials, and detect uploaded malware.

* **Category:** Network Forensic
* **Tactics:** Initial Access, Persistence, Command & Control
* **Tool:** WireShark
* **Lab:** https://cyberdefenders.org/blueteam-ctf-challenges/web-investigation/

---

## Scenario

You are a cybersecurity analyst working in the Security Operations Center (SOC) of BookWorld, an expansive online bookstore renowned for its vast selection of literature. BookWorld prides itself on providing a seamless and secure shopping experience for book enthusiasts around the globe. Recently, you've been tasked with reinforcing the company's cybersecurity posture, monitoring network traffic, and ensuring that the digital environment remains safe from threats.

Late one evening, an automated alert is triggered by an unusual spike in database queries and server resource usage, indicating potential malicious activity. This anomaly raises concerns about the integrity of BookWorld's customer data and internal systems, prompting an immediate and thorough investigation.

As the lead analyst in this case, you are required to analyze the network traffic to uncover the nature of the suspicious activity. Your objectives include identifying the attack vector, assessing the scope of any potential data breach, and determining if the attacker gained further access to BookWorld's internal systems.

---

## Investigation Questions

### 1. By knowing the attacker's IP, we can analyze all logs and actions related to that IP and determine the extent of the attack, the duration of the attack, and the techniques used. Can you provide the attacker's IP?

Currently, we have no information regarding the system IP address and the attacker IP address. To identify our system IP address and attacker IP address, we can do it through observing the statistics in Wireshark. Select `Statistics` and choose `Endpoint`.

![](img/Q1.1.jpg)

From the pop-out window, we can observe that there are 5 endpoints and 2 endpoints with a high volume of network traffic, that are `73.124.122.98` and `111.224.250.131`. Thus, we can focus on investigating these IP addresses to identify the actual attacker's IP.

![](img/Q1.2.jpg)

We can then inspect the network traffic statistics for these two IP addresses through the `Statistics`. Select `Statistics` and choose `Conversation`.

![](img/Q1.3.jpg)

Under the IPv4 panel in the pop-out window, we can observe that there is a high volume of communication between the two identified IP addresses within a short duration. The communication between the two IPs has the highest traffic volume, but with a shortest amount of time, which is suspicious. We can focus on analyzing the protocol for further information.

![](img/Q1.4.jpg)

To continue our investigation on the network protocol, select `Statistics` and choose `Protocol Hierarchy`.

![](img/Q1.5.jpg)

From the pop-out window, it has shown that the majority of the traffic are HTTP traffic. Look into the details, we can see that the total number of HTTP packets is 83.4K, that is near to the number of packets between the conversation of `73.124.122.98` and `111.224.250.131`.

![](img/Q1.6.jpg)

We then inspect the HTTP traffic through the filter. Inspecting the HTTP traffic, we observe that the machine at the IP of `111.224.250.131` with higher-numbered source port sent number of web request to the server at the IP of `73.124.122.98` at port `80`. We can then identify that `111.224.250.131` is the client, while `73.124.122.98` is our web server. Looking to the details of web request at the info, we found multiple web request with suspicious queries from `111.224.250.131` to the web server. The appearance of the keywords, such as `OR`, `AND`, `SELECT` and `UNION` in the web request shows that the web server suffered from the SQL injection attack. Thus, we can confirm that the attacker's IP is `111.224.250.131`.

![](img/Q1.7.jpg)

<details>
<summary><b>Answer</b></summary>

`111.224.250.131`

</details>

---

### 2. If the geographical origin of an IP address is known to be from a region that has no business or expected traffic with our network, this can be an indicator of a targeted attack. Can you determine the origin city of the attacker?

Looking the geographical origin of an IP address can be done by using online tools. One can go to https://whatismyipaddress.com/ip-lookup and enter the attacker's IP. The returned result shows the origin city of the attacker.

![](img/Q2.jpg)

<details>
<summary><b>Answer</b></summary>

`Shijiazhuang`

</details>

---

### 3. Identifying the exploited script allows security teams to understand exactly which vulnerability was used in the attack. This knowledge is critical for finding the appropriate patch or workaround to close the security gap and prevent future exploitation. Can you provide the vulnerable PHP script name?

As per previous investigation, we identified the pattern of SQL injection attacks. Looking into the info column, the attack is mainly focusing on the `search.php` script.

![](img/Q3.jpg)

<details>
<summary><b>Answer</b></summary>

`search.php`

</details>

---

### 4. Establishing the timeline of an attack, starting from the initial exploitation attempt, what is the complete request URI of the first SQLi attempt by the attacker?

To identify the attack, we can filter the traffic as follows:

```text
ip.src==111.224.250.131 and ip.dst ==73.124.22.98 and http.request.uri contains "search.php"
```

This filter will filter out the packets with the source IP of `111.224.250.131` and destination IP of `73.124.22.98` with the HTTP URI that contains the vulnerable PHP script of `search.php`. By observing the filtered traffic, we can identify the first SQLi attempt by the attacker.

![](img/Q4.1.jpg)

To observe the actual query, we can decode the encoded query on CyberChef. First, copy the Request URI value on WireShark. Cyberchef is accessible at https://gchq.github.io/CyberChef/. In CyberChef, select URL Decode as the Recipe and input the copied URI. The decoded URI is shown in the Output.

![](img/Q4.2.jpg)

<details>
<summary><b>Answer</b></summary>

`/search.php?search=book and 1=1; -- -`

</details>

---

### 5. Can you provide the complete request URI that was used to read the web server's available databases?

In SQL, the `INFORMATION_SCHEMA` is a virtual database that stored the metadata of the server and databases. The `SCHEMATA` table contains the name of all databases stored in the SQL server. Thus, the attacker might focus on this table to query the information of available databases. To filter the request URI, we can utilize the following filter in WireShark:

```text
http contains "INFORMATION_SCHEMA.SCHEMATA"
```

The returned result shows the request URI by the attacker to retrieve the available databases.

![](img/Q5.1.jpg)

The decoded URI can be obtained with the CyberChef.

![](img/Q5.2.jpg)

The decoded URI is as follows:

```sql
/search.php?search=book' UNION ALL SELECT NULL,CONCAT(0x7178766271,JSON_ARRAYAGG(CONCAT_WS(0x7a76676a636b,schema_name)),0x7176706a71) FROM INFORMATION_SCHEMA.SCHEMATA-- -
```

The above SQLi attack command will aggregate the result query for book with the result returned from `SCHEMATA` table. The collected available databases' name will be concatenated, such that with a start marker of `qxvbq`, databases' name and end with an end marker of `qvpjq`.

<details>
<summary><b>Answer</b></summary>

`/search.php?search=book' UNION ALL SELECT NULL,CONCAT(0x7178766271,JSON_ARRAYAGG(CONCAT_WS(0x7a76676a636b,schema_name)),0x7176706a71) FROM INFORMATION_SCHEMA.SCHEMATA-- -`

</details>

---

### 6. Assessing the impact of the breach and data access is crucial, including the potential harm to the organization's reputation. What's the table name containing the website users data?

First, we can look for the database target by the attacker. To find out all available databases, we can utilize the filtered result from the previous question. We can follow the HTTP stream to obtain the corresponding response from the web server. Right click on the packet, `Follow`, select `HTTP Stream`.

![](img/Q6.1.jpg)

The web server responds with follows: `qxvbq["mysql", "information_schema", "performance_schema", "sys", "bookworld_db"]qvpjq`. We can observe that there are five available database's names be returned. According to our scenario, the database of `"bookworld_db"` might possess the table related to the website users data. Thus, we can look for the web request that contains that database's name.

![](img/Q6.2.jpg)

We can utilize the following filter to observe the SQLi attack related to that database:

```text
http contains "bookworld_db"
```

This filter will filter out the web request that contains the mentioned database's name. From the results, we can observe some suspicious web requests related to that database. We copy the queries and decode them at CyberChef.

![](img/Q6.3.jpg)

The encoded URI as follows:

```text
/search.php?search=book%27%20UNION%20ALL%20SELECT%20NULL%2CCONCAT%280x7178766271%2CJSON_ARRAYAGG%28CONCAT_WS%280x7a76676a636b%2Cid%2Cpassword%2Cusername%29%29%2C0x7176706a71%29%20FROM%20bookworld_db.%60admin%60--%20-
/search.php?search=book%27%20UNION%20ALL%20SELECT%20NULL%2CCONCAT%280x7178766271%2CJSON_ARRAYAGG%28CONCAT_WS%280x7a76676a636b%2Caddress%2Cemail%2Cfirst_name%2Cid%2Clast_name%2Cphone%29%29%2C0x7176706a71%29%20FROM%20bookworld_db.customers--%20-
/search.php?search=book%27%20UNION%20ALL%20SELECT%20NULL%2CCONCAT%280x7178766271%2CJSON_ARRAYAGG%28CONCAT_WS%280x7a76676a636b%2Cid%2Ctitle%29%29%2C0x7176706a71%29%20FROM%20bookworld_db.books--%20-
```

From the decoded URI, we found the table related to the website users.

![](img/Q6.4.jpg)

<details>
<summary><b>Answer</b></summary>

`customers`

</details>

---

### 7. The website directories hidden from the public could serve as an unauthorized access point or contain sensitive functionalities not intended for public access. Can you provide the name of the directory discovered by the attacker?

To identify the unauthorized access point, we can look for traffic generated from the attacker's IP with the data submitted. Attackers often submit data to web server during the web attack. We can use the following filter to identify the suspicious network packet:

```text
ip.src == 111.224.250.131 and http.request.method == POST
```

From the result, it shows that the attacker is interacted with the `/admin/login.php` page, submit username and password to gain the access. Besides, the Referrer header of `http://bookworldstore.com/admin/login.php` shows that the attacker is intentionally visit to the page. Furthermore, the `PHPSESSID` cookies indicate that the attacker might have gain or hijack a session.

![](img/Q7.jpg)

<details>
<summary><b>Answer</b></summary>

`/admin/`

</details>

---

### 8. Knowing which credentials were used allows us to determine the extent of account compromise. What are the credentials used by the attacker for logging in?

To check for the compromised account, we can focus on analyze the HTTP stream for those POST request on `"/admin/login.php"`. We apply the filter below and then inspect the HTTP stream.

```text
http contains "/admin/login.php" and http.request.method == POST
```

From our inspection, we found that the attacker utilized the username of `admin` with the password of `admin123!` to gain the access and login as administrator. The HTTP status code of `302 Found` confirms that the attacker successfully gain the access and redirect to the admin page of `"/admin/index.php"`.

![](img/Q8.1.jpg)

In the later investigation, it shows that the attacker successfully get to the `/admin/index.php` page, with a cookie, indicating that a new session is established for the authenticated user.

![](img/Q8.2.jpg)

<details>
<summary><b>Answer</b></summary>

`admin:admin123!`

</details>

---

### 9. We need to determine if the attacker gained further access or control of our web server. What's the name of the malicious script uploaded by the attacker?

Since we identified that the attacker has gained the admin access and reached to the admin page, the attacker might upload a malicious script with that access to further control the web server. Hence, we focus on the POST method on the admin page to find out the potential file upload. The filter applied is as follows:

```text
http contains "/admin/index.php" and http.request.method = POST
```

Inspect the HTTP stream of the targeted packet, we successfully found the malicious script uploaded by the attacker to the server.

![](img/Q9.jpg)

<details>
<summary><b>Answer</b></summary>

`NVri2vhp.php`

</details>
