# Network Security Essentials

Room: [Network Security Essentials](https://tryhackme.com/room/networksecurityessentials)

Prerequisites:
1. [Network Fundamentals](https://tryhackme.com/module/network-fundamentals)
2. [Introduction to SIEM](https://tryhackme.com/room/introtosiem)
3. [Intro to Log Analysis](https://tryhackme.com/room/introtologanalysis)

<img width="948" height="215" alt="image" src="https://github.com/user-attachments/assets/d5393f86-65ef-416d-9ec1-11f98b102c7b" />

## Introduction

The networks are the backbone of every modern organization.  Servers, workstations, applications, and security devices don’t exist in isolation; they are interconnected, forming a single ecosystem. The network perimeter is where this internal ecosystem is segregated from the external Internet, and it is often the first target for attackers.

## A Network - Overview

### Network Components - Building Blocks of a Network

A computer network is not just a random collection of devices; it is an organized structure where network assets connect to enable communication, resource sharing, and connectivity with each other and the world.

---

### Small Enterprise Network

From a security perspective, knowing what these devices do and why they’re important helps quickly identify suspicious activity. Let's take an example of a small enterprise network, and understand its key components, usage, and their importance from a security perspective:

**User Workstations (Endpoints)**

Employees do their daily work at workstations (PCs, laptops). However, they are also the most common entry point for attackers, often via phishing emails or malicious downloads. 

Example: A phishing email drops malware on a finance user’s PC.

Why it matters: Endpoints are often less monitored, but a compromise here can give attackers a foothold to move laterally.

**Importance**: Endpoint logs can reveal malicious processes, but network logs may first show C2 (Command & Control) connections.

**File & Database Servers**

These servers store the business's most important asset, its data. File servers provide centralized access to shared documents, while database servers manage structured data like customer records, HR information, or financial data.

**Importance**: Attackers usually target these servers because compromising them means access to valuable or sensitive data. Ransomware operators, in particular, target file servers to maximize their impact. Data exfiltration campaigns often involve stealthily moving data from these servers out of the network.

Data exfiltration is the deliberate, unauthorized transfer or theft of data from a device, network, or cloud environment to an external or unauthorized location.

**Application Servers (Web, Email, VPN, etc.)**

These servers provide services that employees and customers rely on daily.
- Web Servers: Host company websites and web applications.
- Email Servers: Handle corporate communications.
- VPN Gateways: Allow secure remote access to internal resources.

**Importance**: Because they are externally facing, application servers are high-value targets. Attackers scan them constantly for software vulnerabilities or weak configurations. Exploiting one often provides a foothold into the internal network.

From a security perspective, we need to monitor application logs, firewall alerts, and IDS signatures to identify:
- Exploit attempts (e.g., SQL injection on a web app).
- Brute-force login attempts on email or VPN services.
- Suspicious external IPs interacting with sensitive applications.

**Active Directory (AD) / Authentication Servers**

Active Directory is the identity backbone of most enterprise networks. It manages users, groups, computers, and their access rights. Employees use their AD credentials to log into their computers, access email, file servers, and internal applications.

**Importance**
- AD is the main component that controls all user accounts and systems within the network.
- Attackers commonly target AD for privilege escalation, persistence, and lateral movement.
- A single compromised domain admin account can bring down the entire enterprise.

From a security perspective, we need to monitor authentication logs for suspicious behavior such as:
- Multiple failed login attempts (password spraying).
- Unusual logins from external IPs or at odd hours.
- Accounts accessing systems they normally shouldn’t.

**Routers & Switches (Network Infrastructure)**

Routers connect different networks, most importantly linking the enterprise LAN to the Internet. Switches connect devices within the same network, ensuring employees’ PCs, printers, and servers communicate seamlessly. These devices are the circulatory system of the enterprise.

**Importance**: While routers and switches are not directly exposed in most enterprise setups, if compromised, they provide attackers with the ability to:
- Intercept and manipulate traffic (Man-in-the-Middle attacks).
- Create backdoors by rerouting traffic.
- Open hidden channels to the Internet.

**Firewalls / Perimeter Devices**

A firewall is the primary security gateway that controls traffic between the trusted internal network and the untrusted Internet. It inspects incoming and outgoing packets and decides whether to allow or block them based on defined security rules. Modern firewalls also perform deep inspection of applications, intrusion prevention, and even malware detection.

**Importance**:
- Protects the enterprise from direct exposure to the Internet.
- Prevents unauthorized access to internal services (e.g., database or RDP).
- Logs every connection attempt, successful or blocked. These logs are often the earliest indicators of attacks such as port scans, brute-force attempts, or exploitation attempts.

## Network Visibility

Network visibility is essential in cyber security. It's the ability to monitor and understand what's happening across your network. It's a core principle for security analysts: you can't defend what you can't see. Effective visibility enables threat detection, incident investigation, and a strong security posture.

The network visibility comes from two primary sources of logs. You must understand the difference between them to piece together an attack timeline effectively.

To achieve this, we mostly rely on the logs, which are the records of events that occur within the network and on individual devices. Let's break down the two main categories of log sources.

---

### Host-Centric Logs

Host-centric logs are generated by individual devices (hosts) on the network, such as servers, workstations, and laptops. These logs give us a detailed, ground-level view of what's happening on a specific machine. They are essential for understanding the direct impact of an attack on a system.

**Key Host-Centric Log Sources**

- **Operating System Logs**: Windows Event Logs, Linux syslog, macOS logs. These record events like user logons, process creation, service startups, and failed login attempts.
- **Application Logs**: Logs from software running on the host, such as web servers (Apache, Nginx), databases (MySQL, MSSQL), and other applications.
- **Security Tool Logs**: Logs from antivirus software, Endpoint Detection and Response (EDR) agents, and host-based intrusion detection systems (HIDS).

---

### Network-Centric Logs

While host logs tell us what's happening on a device, network-centric logs tell us what's happening between devices. These are generated by network appliances that sit on the network and monitor the traffic flowing through them.
- **What they show**: Source and destination IPs, ports, protocols, and the action taken (e.g, allowed or blocked).
- **Why they are important**: They give you the crucial "when," "where," and "how." They can reveal an attacker's initial reconnaissance attempts, lateral movement between systems, or attempts to exfiltrate data.

To get a complete picture, you need to correlate both. Think of it this way: Host-centric logs tell you what happened inside a room, while network-centric logs tell you who entered and left the building.

**Key Network-Centric Log Sources**
- **Firewalls**: The firewall logs provide a record of every connection allowed or denied based on pre-defined security rules. Firewall logs are the first place to look for unauthorized connection attempts from the internet.
- **Intrusion Detection/Prevention Systems (IDS/IPS)**: They monitor network traffic for patterns that match known malicious attacks (signatures) or for unusual behavior (anomalies). Their logs are critical for detecting active attacks in real time.
- **Routers and Switches**: While not logging in the traditional sense, devices like routers can generate flow data. This data summarizes traffic conversations, telling who talked to whom, for how long, and how much data was sent. It’s excellent for getting a high-level overview of network activity.
- **Web Proxies**: These logs are a goldmine for organizations that route their web traffic through proxies. They record every website user's visit, providing visibility into web-based threats, policy violations, or data exfiltration attempts.
- **VPN**: These devices manage remote access for employees. Their logs track who is connecting to the corporate network, from where, and at what time, which is essential for monitoring the security of remote connections.

A web proxy is an intermediary server that sits between a user's device or browser and the websites they visit. Instead of connecting directly to a website, your request goes to the proxy first, which forwards it under its own IP address and sends the response back to you.

Effective security monitoring relies on examining both host and network logs. This combined approach empowers analysts to assemble a thorough and accurate timeline of any security incident.

## Network Perimeter

The network perimeter is the boundary that separates an organization's internal network (trusted zone, like employees, servers, business applications) from the external Internet (untrusted zone). It’s the point where data enters or leaves the network. All traffic coming from the Internet must pass through this point to enter your network, and all internal traffic must pass through it to exit the Internet. The network perimeter is your first and most critical line of defense.
- The internal network is where business-critical systems live.
- The external Internet is full of potential threats.
- The perimeter is the controlled entry point through which all traffic passes.

---

### The Perimeter

The perimeter is defined by hardware devices at the edge of the network. However, it also includes virtual gateways, cloud connections, and remote access points in modern environments.

Common components of a network perimeter include:
- Firewalls: Gatekeepers that filter traffic between internal and external networks.
- Routers/Gateways: Devices that route traffic and enforce access rules.
- Demilitarized Zone (DMZ): A buffer network segment where public-facing servers (web, mail, VPN) are placed.
- Remote Access Gateways / VPNs: Secure entry points for employees working outside the office.

A DMZ is a security zone that protects an organization's private network by keeping public-facing servers separate from it.

---

### Importance of Network Perimeter

The network perimeter acts as a gatekeeper, controlling what goes in and out of the network. It is not a single device but rather a collection of security controls and network components working together to protect internal assets from external threats. These components serve distinct roles in managing, filtering, and securing data flow between internal and external networks.

Attackers always start probing from the outside. The perimeter is usually the first line of defense and often the first place SOC analysts will see signs of malicious activity.

If the perimeter is weak or misconfigured, attackers can:
- Exploit exposed services (e.g., RDP, MySQL, SMB) to gain access.
- Perform scanning and reconnaissance to map the network.
- Launch brute-force attacks against login services.
- Use data exfiltration channels to send stolen data out.

Data exfiltration channels are the different methods or ways an attacker uses to steal data from a computer or network and send it outside the organization.

---

### Network Perimeter in a Small Enterprise

Imagine a small business network
- A firewall sits between the Internet and the internal LAN.
- A web server is placed in a DMZ so customers can access the website.
- Internal servers (AD, file, and database) live behind the firewall and are accessible only to employees.
- Employees outside the office connect through a VPN gateway.

This setup ensures that only controlled traffic reaches the internal network, while public services remain isolated in a safer zone (DMZ).

Commonly includes:
- Routers: Direct network traffic.
- Firewalls: Inspect and filter traffic.
- DMZ (Demilitarized Zone): Hosts public-facing services.
- VPN Gateways: Secure remote access.

---

### Role of a Security Analyst

As a security analyst, monitoring the perimeter means:
- Reviewing firewall logs for blocked/allowed connections.
- Identifying scanning attempts or brute-force login attempts.
- Flagging unusual outbound traffic that may indicate malware beaconing or exfiltration.
- Understanding what should (and should not) be exposed at the perimeter.

Outbound traffic is the data or information that travels from your computer or network to another network, such as the internet.

Malware beaconing is when malware secretly sends regular signals or messages from an infected computer to an attacker's server to check for instructions or report that the infected device is still active.

## Network Perimeters: Monitoring and Protecting 

In the previous task, we discussed the network perimeter, its importance, and how it functions as the boundary between trusted internal systems and the external Internet. Attackers constantly probe this boundary, looking for weak spots. 

Let's explore various scenarios and how to monitor different network perimeters to identify threats and protect against them.

---

### Monitoring the perimeter 

Monitoring the perimeter means using firewalls, intrusion detection/prevention systems (IDS/IPS), and access control to examine and limit exposure and enforce security rules. This  allows the security analysts to:
- Spot early-stage attacks like port scans or brute-force attempts.
- Detect misconfigurations that leave sensitive services exposed.
- Identify outbound traffic anomalies that may indicate malware or data exfiltration.

Outbound traffic is data leaving a device, server, or network toward an external destination (like a public IP address, API, or user).

On the lab machine, open Desktop → Perimeter_logs → task6 to find the logs used below.

<img width="786" height="336" alt="image" src="https://github.com/user-attachments/assets/5251f667-3f71-4dda-bfcb-b2c98f62c6ea" />

---

### Monitoring the Perimeter in Action

#### Scenario 1: Probing for Ports (Port Scanning)

An attacker is testing your network to see which ports are open or closed, while the firewall is doing its job and blocking them.

**Firewall Logs**

<img width="647" height="392" alt="image" src="https://github.com/user-attachments/assets/f76f6e30-fbef-4a97-a79b-9efbbf5fe3bb" />

**Log Breakdown**
- The same external IP (`203.0.113.10`) is trying to connect to multiple ports on the same internal machine quickly.
- Analyst's Verdict: This is a classic port scan. The attacker is looking for an open service to target.

#### Scenario 2: Attacking the Web Server (SQL Injection)

The company website is being attacked. An intrusion detection system (IDS) provides more details than a firewall, identifying the type of attack.

**WAF (Web Application Firewall) Logs**

<img width="780" height="389" alt="image" src="https://github.com/user-attachments/assets/7c2c46a6-ac0a-4fe0-aee0-92379b54b5ac" />

**Log Breakdown**
- This log shows a mix of `ALLOW` and `BLOCK` actions. Filter for `action=BLOCK` to review requests the WAF blocked. Check the triggering rule and surrounding logs to see whether the request was malicious.
- The `attack_type="SQL Injection"` alert shows the attacker trying to dump database information.
- The `attack_type="XSS"` alert is an attempt to inject malicious scripts.
- The `attack_type="Directory Traversal"` alert shows an attempt to read sensitive server files.
- Analyst's Verdict: The WAF successfully identifies and blocks multiple web attack types from suspicious IP. This is a high-confidence alert that an attacker is actively targeting the website.

##### Scenario 3: Guessing the Password (VPN Brute-Force)

An attacker is trying to guess a user's password to gain remote access to the network. This creates a lot of noise in the authentication logs.

**VPN Gateway Log**

<img width="734" height="389" alt="image" src="https://github.com/user-attachments/assets/474a4584-af9d-4830-aa18-2ce6e0f898fa" />

**Log Breakdown**
- The log is flooded with `FAILED_AUTH` and `SUCCESS_AUTH` events.
- A few successful logins from various IPs are normal.
- The problem is the massive volume of failures.
- To find the attack, an analyst would filter or group the logs by source IP.
- Doing so would immediately reveal that a suspicious user is responsible for hundreds of failed login attempts in a very short period.
- Analyst's Verdict: One source generated repeated failed VPN sign-ins across several usernames, which is consistent with a password-guessing attempt. Check the account, source and surrounding activity before treating successful sign-ins as routine or related to the attempt.

#### Key Takeaways
- An analyst's job is to separate normal traffic from suspicious activity.
- Look for suspicious patterns.
- Repeated activity from one source across many destinations can indicate scanning. Compare the pattern with expected monitoring or administration.
- Repeated failed sign-ins from one source to one service can indicate password guessing. Check the authentication results and the accounts targeted.
- Regular intervals can indicate automated activity, including malware beaconing. Check the destination and endpoint activity against normal scheduled traffic.
- Context is key. An IDS alert telling you why something was flagged is more valuable than a simple firewall block.
- Monitoring the network perimeter is the first step in detecting attacks.

---

### Answer the questions below

1. Examine the firewall logs. Which IP address is performing the port scan?

```
203.0.113.10
```

<img width="522" height="107" alt="image" src="https://github.com/user-attachments/assets/b77994ab-73ca-4ccd-a411-329c1dffe019" />


2. In the WAF Logs, which single source IP is responsible for all the blocked web attacks?

```
198.51.100.12
```

<img width="748" height="92" alt="image" src="https://github.com/user-attachments/assets/ea476d8c-84b0-4586-ac6f-07d5e24fa8bf" />

3. In the VPN logs, how many brute-force attempts failed?

```
90
```

You can use the `grep` command to count the `FAILED_AUTH` logs: `grep -ic "FAILED" vpn_logs.txt`

<img width="607" height="293" alt="image" src="https://github.com/user-attachments/assets/b8f7b9c8-23a2-478d-a24b-68d3747a2455" />

4. Which suspicious IP address was found attempting the brute-force attack against the VPN gateway?

```
45.137.22.13
```

<img width="735" height="160" alt="image" src="https://github.com/user-attachments/assets/b3cde77c-fbf5-4918-bd7c-654ea1b9c421" />

## Perimeter Logs: Investigating the Breach

### Incident Scenario

Initech Corp, a mid-sized financial services company, has recently deployed a new firewall and intrusion detection system (IDS) to monitor its network perimeter. Over the past month, security analysts have noticed abnormal traffic patterns, but the SOC team has been overwhelmed and missed deeper analysis.

As a new security analyst, you have been tasked with reviewing one month of perimeter logs to determine what techniques the adversary used, and whether they succeeded in breaching the perimeter.

You have been given three sets of logs from the time of the incident. The logs can be found in the `Perimeter_logs/challenge` directory on the Desktop.
- Firewall Logs: `firewall.log`
- IDS Alerts: `ids_alerts.log`
- VPN Logs: `vpn_auth.log`

<img width="760" height="334" alt="image" src="https://github.com/user-attachments/assets/16925666-c463-4cdf-9bd9-c7bab2e33097" />

**Network Assets**

The Network of Initech Corp contains the following assets. We can use that as a reference.

| **IP**       | **Hostname**      | **Role**                        | **OS**           | **Team**   | **Criticality** |
|--------------|-------------------|---------------------------------|------------------|------------|-----------------|
| 10.0.0.20    | FINANCE-SRV1      | File/Finance Server (SMB)       | Windows Server   | Finance IT | High            |
| 10.0.0.50    | VPN-GW            | VPN Gateway                     | Linux            | NetOps     | Critical        |
| 10.0.0.51    | APP-WEB-01        | Internal Web/App                | Linux            | Apps Team  | High            |
| 10.0.0.60    | WORKSTATION-60    | Employee Workstation            | Windows 10       | Sales      | Medium          |
| 10.8.0.23    | VPN-CLIENT-ATTK   | VPN Assigned Client (Ephemeral) | N/A              | N/A        | Critical        |
| 10.0.1.10    | DMZ-WEB           | DMZ Web Server                  | Linux            | NetOps     | Medium          |

---

### Investigating the Logs

There are two ways to investigate the logs: manually using command-line tools or using Splunk. Instructions on how to access the Splunk instance are mentioned at the end.

#### Method 1: Manual Log Analysis

Commandline: `head firewall.log`

<img width="541" height="231" alt="image" src="https://github.com/user-attachments/assets/1f480a48-e634-44e7-b995-fd5d2fd421cd" />

Commandline: `head ids_alerts.log`

<img width="954" height="387" alt="image" src="https://github.com/user-attachments/assets/07bfce7a-0be6-4529-90df-c68e71b4a8c3" />

Commandline: `head vpn_auth.log`

<img width="577" height="193" alt="image" src="https://github.com/user-attachments/assets/f091fef9-5019-424f-9e9a-ff4996cc76df" />

**Reconnaissance attempt**

Let's begin our analysis by analyzing the blocked requests in the firewall logs, as shown below:

Commandline: `cat firewall.log | grep "BLOCK" | head`

<img width="701" height="200" alt="image" src="https://github.com/user-attachments/assets/fafbfdaa-046b-41f7-8a19-eca7e55736b7" />

Examining the blocked requests indicates that an external IP has been found probing against internal IPs using various ports (22,23,21,445,3389).

Let's group the blocked requests by source IP, then sort the counts from highest to lowest.

Commandline: `cat firewall.log | grep "BLOCK" | cut -d' ' -f5 | cut -d: -f1 | sort | uniq -c | sort -nr`

<img width="957" height="101" alt="image" src="https://github.com/user-attachments/assets/dfee3cbe-98fe-4778-8b9f-9fae847d7a1b" />

We have identified a suspicious IP, which we can use to pivot, examine other log files, and understand the correlation.

Let's use the following query to find if our firewall has allowed any requests to the suspicious IP, as shown below:

Commandline: `cat firewall.log | grep "203.0.113.45" | grep "ALLOW"`

<img width="803" height="323" alt="image" src="https://github.com/user-attachments/assets/a2139fef-fadb-4c54-a7ad-3f0304e5b1d7" />

There is for IP Address `203.0.113.10` too.

<img width="821" height="334" alt="image" src="https://github.com/user-attachments/assets/f104903e-e6ff-4a1b-ac20-03e1952627d0" />

It seems that the attacker was able to gain access to the internal network through exploitation. Let's examine the VPN logs and see if we can find further footprints of the attack.

**VPN Brute-force / Credential Access**

In the VPN Logs, let's first examine the number of failed attempts, using the following command, as shown below:

Commandline: `cat vpn_auth.log | grep FAIL | cut -d' ' -f3 | sort -nr | uniq -c`

<img width="906" height="107" alt="image" src="https://github.com/user-attachments/assets/079b029f-3476-4c69-98e6-44489cc32cd4" />

We can clearly see that the suspicious IP `203.0.113.45` is the main suspect and has multiple failed VPN login attempts.

Let's now use the following command to narrow down on the suspicious IP, as shown below:

Commandline: `cat vpn_auth.log | grep "203.0.113.45"`

<img width="698" height="336" alt="image" src="https://github.com/user-attachments/assets/d704358b-b6c4-47bc-8510-231e245e4cce" />

<img width="579" height="292" alt="image" src="https://github.com/user-attachments/assets/5f74d8e3-55e8-4dbf-b9a1-9f6f79b7305f" />

Above result shows, that, the multiple login attempt was made against a certain user svc_REDACTED, followed by a success login, resulting in the attacker being assigned a local IP address.

We will pick the first assigned IP `10.8.0.193` and extend our analysis to look for traces in the log files.

**Lateral Movement**

By now, it is confirmed that, that attacker has successfully gained the initial access and got hold on to an internal IP address. 

Let's filter through the firewall logs and see if we can find the footprints of any lateral movement from the compromised host IP `10.8.0.193`.

Commandline: `cat firewall.log | grep "10.8.0.193" | grep "ALLOW" | head`

I tried the first two IPs `10.8.0.193` and `10.8.0.104` got no output meaning that these IPs are not used in the lateral movement.

The valid IP is `10.8.0.23` after multiple Failed attempts

Commandline: `cat firewall.log | grep "10.8.0.23" | grep "ALLOW" | head`

<img width="854" height="236" alt="image" src="https://github.com/user-attachments/assets/dcc3169b-0859-4a47-ba31-38245db5070a" />

It is observed that, the compromised IP is probing internal machines `10.0.0.20`, `10.0.0.51`, `10.0.0.60` on various ports on three main ports SMB/RDP/SSH (445/3389/22). 

Let's now pivot to `ids_alerts` logs, and filter through the compromised IP and see if we can find any intrusion rules triggered, as shown below:

Commandline: `cat ids_alerts.log | grep "10.8.0.23" | head`

<img width="950" height="304" alt="image" src="https://github.com/user-attachments/assets/a7b9eae9-b0b7-4e6f-9fa3-c674b00bae01" />

It seems, the compromised host is trying to exploit various vulnerabilities against the services mentioned above on those hosts.

One of the IDS alerts indicates SMB exploit named "MS-SMB Lateral Movement", which look interesting.

Let's narrow down our search by using the following search query:

Commandline: `cat ids_alerts.log | grep -n "10.8.0.23" | grep 'SMB' | cut -d' ' -f6,7,8,9,10,19,21 | head`

<img width="959" height="214" alt="image" src="https://github.com/user-attachments/assets/fcfe13c3-bda4-4cfa-9122-d9a9903e3246" />

The IDS alerts flag possible SMB lateral movement. Check the destination host logs like for IP `10.0.0.51` for a matching successful logon before drawing a conclusion.

**C2 Beaconing**

Next, look for signs of command-and-control activity. If we look at the IDS alerts, we can find a specific alert related to C2 Beaconing, indicating possible C2 communication. Let's use the following search query to see the results:

Commandline: `cat ids_alerts.log | grep C2 | head`

<img width="959" height="302" alt="image" src="https://github.com/user-attachments/assets/9733a50b-a6e3-4242-9280-261a82976d2c" />

It clearly confims our suspicion against one of the internal compromised host.

Let's slice and dice through the results, to filter against the compromised IP `10.0.0.60` responsible for C2 beaconing, as shown below:

It means we are checking which IP is compromised which is connected to the C2 channel so the attacker can get information from the compromised Internal IP, so this IP will send information to the attacker IP

Commandline: `cat ids_alerts.log | grep -n "10.0.0.60" | cut -d' ' -f6,7,8,9,10,19,22,23 | head -n 15`

<img width="956" height="287" alt="image" src="https://github.com/user-attachments/assets/2dce9fdf-7ef8-4e14-88b0-d6e7ab0d8e7b" />

The alerts show more activity involving this host. The sample below counts adjacent runs of identical records, so the same alert can appear on several rows. For one total per identical alert line, insert sort before `uniq -c`.

Commandline: `cat ids_alerts.log | grep -n "10.0.0.60" | cut -d' ' -f6,7,8,9,10,19,22,23 | uniq -c | sort -nr | head`

<img width="956" height="216" alt="image" src="https://github.com/user-attachments/assets/e7ab67f7-55f2-460e-aeb2-b19232c7cc85" />

The logs show beaconing consistent with command and control from the identified internal host to the external address. Check for the same pattern on other hosts like `10.0.0.20` and others before drawing conclusions about the wider network.

Commandline: `cat ids_alerts.log | grep -n "10.0.0.20" | cut -d' ' -f6,7,8,9,10,19,22,23 | uniq -c | sort -nr | head`

<img width="957" height="219" alt="image" src="https://github.com/user-attachments/assets/5462d82e-7c2d-4c0b-b23a-c31ee2b10f4a" />

**Data Exfiltration Attempt**

Now that, we have identified the C2 communication and examined other alerts as well against suspicious Is, let's now investigate, if there are any indicators of data being exfiltrated out of our network. 

We will apply filter on the compromised hosts such as `10.0.0.60`, and examine the traffic originating from those to an external destination IP, as shown below:

Commandline: `cat firewall.log | grep "10.0.0.60" | cut -d' ' -f5,6,7  | uniq | sort`

<img width="931" height="322" alt="image" src="https://github.com/user-attachments/assets/b2b25fd4-7916-462e-99a4-4670cae45674" />

The output clearly shows, the compromised host REDACTED is sending extensive amound of traffic on external IP address. 

We can also filter on IDS logs, to see the alerts being triggered on these activities from the internal IP.

<img width="959" height="184" alt="image" src="https://github.com/user-attachments/assets/925358d5-8b19-494f-a986-46fe39ec0cb6" />

We have found evidence of data exfiltration attempts. If we dig deep into the ids alerts and pivot correlate the alerts through other log files, we can find more suspicious activities as well.

#### Method 2: Analyzing Logs via Splunk

As a SOC Analyst, analyzing logs manually can become a tedious task if the log files are large. Therefore, a Splunk instance is also provided in the VM if you decide to use it for log Analysis. 

To proceed, open the link `localhost:8000` in the browser, click on the `Search & Reporting` tab on the left bar, and start analyzing the logs. Logs are pre-ingested into the `index="network_logs"`, as shown below:

<img width="959" height="412" alt="image" src="https://github.com/user-attachments/assets/6bbc6f26-244b-40bd-aa89-8d81860ebfb1" />

<img width="959" height="368" alt="image" src="https://github.com/user-attachments/assets/12b84655-9365-4065-9999-831c608a73fd" />

---

### Answer the questions below

1. Examine the firewall logs. What external IP performed the most reconnaissance?

```
203.0.113.45
```

Command: `cat firewall.log | grep "BLOCK" | cut -d' ' -f5 | cut -d: -f1 | sort | uniq -c | sort -nr`

<img width="956" height="107" alt="image" src="https://github.com/user-attachments/assets/b15502c7-b31d-4ae2-ac98-5d795522b08e" />

2. In the firewall log, Which internal host was targeted by scans?

```
10.0.0.20
```

Command: `cat firewall.log | grep "BLOCK" | cut -d' ' -f7 | cut -d: -f1 | sort | uniq -c | sort -nr`

<img width="957" height="119" alt="image" src="https://github.com/user-attachments/assets/10556b25-95ac-4aba-98c6-0331ae6d1d46" />

3. Which username was targeted in VPN logs?

```
svc_backup
```

Command: `cat vpn_auth.log`

You can see multiple failed attempts

<img width="703" height="209" alt="image" src="https://github.com/user-attachments/assets/97b7fe3c-552f-4bee-a7ac-3efea1ca1366" />

4. What internal IP was assigned after successful VPN login?

```
10.8.0.23
```

You can see in the same output that later it was assigned an internal IP

<img width="637" height="223" alt="image" src="https://github.com/user-attachments/assets/b384b292-cd38-4532-a6a8-ac19f9cb58ef" />

5. Which port was used for lateral SMB attempts?

```
445
```

Command: `cat ids_alerts.log | grep "SMB"`

<img width="959" height="185" alt="image" src="https://github.com/user-attachments/assets/ed6c9707-6602-467f-a139-c7b97a15ee66" />

6. In the IDS logs, which host beaconed to the C2?

```
10.0.0.60
```

Command: `cat ids_alerts.log | grep C2`

<img width="953" height="193" alt="image" src="https://github.com/user-attachments/assets/c336fada-d54d-4252-98f3-1a758eede056" />

7. During the investigation, which IP was observed to be associated with C2?

```
198.51.100.77
```

In the same output as above.

<img width="959" height="152" alt="image" src="https://github.com/user-attachments/assets/a3ff6aff-5e27-4067-b3c3-3cf68a129da6" />

8. Which host showed the exfiltration attempts?

```
10.0.0.51
```

Command: `cat ids_alerts.log | grep "Exfiltration"`

<img width="959" height="184" alt="image" src="https://github.com/user-attachments/assets/044e8c5d-0001-4cdb-966a-1f2a3cbe0b7a" />




