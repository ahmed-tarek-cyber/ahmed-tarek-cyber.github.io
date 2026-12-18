---
title: "Building a SOC Home Lab: Wazuh SIEM, Sysmon, FIM, Custom Dashboards, Attack Simulation, Logs Investigation and Active Response"
date: 2026-12-18 00:00:00 +0200
categories: [SOC, Home Lab]
tags: [wazuh, siem, sysmon, fim, active-response, mitre-attack, threat-hunting, soc-l1, home-lab]
pin: true
image:
  path: /assets/img/SOC%20Home%20Lab/0.png
  alt: SOC Home Lab cover image
---

In cybersecurity theoretical knowledge alone is never enough especially when preparing for a Security Operations Center (SOC) role. Real-world defense requires hands-on practice using monitoring tools, reading logs, separating real threats from false positives, responding to incidents, and writing incident reports. That is why I built this SOC Home Lab. It gives me a safe isolated environment where I can simulate real attacks, see how they behave, and practice end-to-end threat detection and response on my own.

## 1. Project Objectives

The main goals of this project were to:

- Build a centralized security monitoring setup covering both Windows and Linux endpoints.
- Get deeper visibility beyond basic OS logs using Sysmon and full log archiving.
- Monitor important folders in real time with File Integrity Monitoring (FIM).
- Simulate basic RDP and SSH attacks from a Kali Linux machine and write simple investigation notes for each case.
- Build a custom dashboard to track newly created accounts, account changes, and failed SSH/RDP login attempts.
- Write custom detection rules mapped to MITRE ATT&CK and automate IP blocking using Active Response.

## 2. Project Design & Architecture

To keep the environment isolated while allowing smooth communication between the machines, I set up four virtual machines in VMware Workstation inside a single NAT network. Having both Windows and Linux machines in the project also lets me see how logs look differently across both systems:

![Network Architecture Diagram](/assets/img/SOC%20Home%20Lab/1.png)

- **`Wazuh Server`:** Ubuntu Server running the main SIEM stack.
- **`Windows_Device`:** Windows 11 Pro with RDP enabled, acting as the Windows endpoint.
- **`Ubuntu_Device`:** Ubuntu Server with SSH enabled, acting as the Linux endpoint.
- **`Attacker Machine`:** Kali Linux machine used to launch simulated attacks.

> **Note:** This project does not walk through installing operating systems or configuring virtual machines step by step. I set up each machine from its ISO image so the focus stays on monitoring, log analysis, attack simulation, and response.
{: .prompt-info }

## 3. What is a SIEM?

A SIEM (Security Information and Event Management) system is the main tool a SOC team uses to monitor a network. It collects logs from servers, computers, and security devices into one central place. From there, it helps analysts monitor activity in real time, get alerts on suspicious behavior, investigate incidents, and view everything clearly through dashboards and reports.

## 4. Why Wazuh?

I chose Wazuh for this project because it is a free, open-source SIEM and XDR platform widely used in real SOC environments. it gives me log analysis, File Integrity Monitoring (FIM), custom detection rules, MITRE ATT&CK mapping, and automated Active Response. It also maps alerts to compliance frameworks like PCI-DSS, GDPR, HIPAA, and NIST, and can integrate with tools like VirusTotal and Suricata, or forward data to other SIEM platforms like Splunk and Elastic.

## 5. Wazuh Core Components

Wazuh works through four main parts that pass data from the endpoints to the analyst:

![Wazuh Components Diagram](/assets/img/SOC%20Home%20Lab/2.png)

1. **Wazuh Agent:** Installed on `Windows_Device` and `Ubuntu_Device` to collect logs and file changes, then send them to the server.
2. **Wazuh Server:** Analyzes incoming logs using decoders and detection rules, and triggers alerts when suspicious activity matches a rule.
3. **Wazuh Indexer:** Stores and indexes all alerts and archived logs so they can be searched quickly.
4. **Wazuh Dashboard:** The web interface I use to investigate alerts, search logs, manage rules, and build custom dashboards.

## 6. Installing & Initializing the Wazuh Server

After setting up the virtual machines from their ISO images and connecting them to the isolated NAT network, the first step was setting up the central SIEM server so it could receive and analyze logs from the endpoints.

On `Wazuh_Server` (`192.168.182.130`) I installed the all-in-one Wazuh stack (Server, Indexer, and Dashboard) using Wazuh installation script:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

Once the script finished, created the admin credentials, and opened the web dashboard, the server was ready for the endpoints.

![Screenshot 3](/assets/img/SOC%20Home%20Lab/3.png)

> **Note:** Make sure to save the generated username and password securely, and change the default admin password after your first login. You can also find these credentials, along with your Wazuh API user details, inside `wazuh-install-files/wazuh-passwords.txt`.
{: .prompt-warning }

## 7. Deploying Wazuh Agents

To start collecting logs from the endpoints, I used the **Deploy new agent** page in the Wazuh Dashboard to generate the setup commands for both machines and connect them to `Wazuh_Server` (`192.168.182.130`).

### **Windows 11 (`Windows_Device`):** 

I picked the MSI option, entered the server IP and agent name, ran the generated PowerShell command as Administrator, and started the agent service:

![Deploy new agent page for Windows](/assets/img/SOC%20Home%20Lab/4.png)

### **Ubuntu Linux (`Ubuntu_Device`):** 

I picked the DEB amd64 option, entered the server IP and agent name, ran the generated Bash command, and started the agent service:

![Deploy new agent page for Linux](/assets/img/SOC%20Home%20Lab/5.png)

After running the commands on both machines, I checked the dashboard and confirmed both agents were active and sending logs in real time.

![Screenshot 6](/assets/img/SOC%20Home%20Lab/6.png)

## 8. Enabling Wazuh Archives

By default Wazuh only stores logs that trigger an alert. However attackers often run standard administrative commands (such as `whoami` or `ipconfig`) that do not trigger alerts on their own. **Wazuh Archives** solves this blind spot by saving every raw log forwarded by the endpoints, allowing SOC analysts to perform proactive Threat Hunting and reconstruct the full story of an attack.

### **Implementation:**

On `Wazuh_Server` I opened the terminal, navigated to `/var/ossec/etc`, and opened `ossec.conf` using `nano`:

![Screenshot 7](/assets/img/SOC%20Home%20Lab/7.png)

Scroll down until you reach the "`<ossec_config>`" section, and change these two lines from "no" to "yes".

> **Note:** Anytime you make configuration changes in `ossec.conf`, you must restart the Wazuh manager for the changes to take effect:
{: .prompt-warning }

```bash
sudo systemctl restart wazuh-manager.service
```

Next, I modified the Filebeat configuration to ship archive logs as well. I went to `/etc/filebeat/` on `Wazuh_Server` and opened `filebeat.yml` using `nano`:

![Screenshot 8](/assets/img/SOC%20Home%20Lab/8.png)

Inside `filebeat.yml`, under archives, I changed enabled from false to **true**:

![Screenshot 9](/assets/img/SOC%20Home%20Lab/9.png)

Finally, I restarted the Filebeat service so the new configuration takes effect:

```bash
systemctl restart filebeat.service
```

Next, I created an index pattern named **`wazuh-archives*`** in the Wazuh Dashboard so I can search and view raw archived logs. For the time field, I simply selected **`@timestamp`**.

![Screenshot 10](/assets/img/SOC%20Home%20Lab/10.png)

After saving the index pattern, I opened **Discover** and switched to **`wazuh-archives*`** to verify that raw logs were coming in. Now archives are up and running.

![Screenshot 11](/assets/img/SOC%20Home%20Lab/11.png)

## 9. Deep Endpoint Visibility with Sysmon

Standard operating system logs often miss important details during an investigation, such as full command-line arguments or parent processes. Sysmon acts like a magnifying glass on the system, capturing richer telemetry like detailed process creation, command lines, and network connections.

I installed Sysmon on both endpoints and connected their logs to Wazuh so I could investigate activity across Windows and Linux:

### **Windows 11 (`Windows_Device`):**

First, I downloaded `Sysmon` and `sysmonconfig.xml`, extracted the Sysmon archive, and placed `sysmonconfig.xml` inside the extracted folder.

Then, I opened PowerShell as Administrator inside the folder and ran:

```powershell
.\Sysmon.exe -i .\sysmonconfig.xml
```

![Screenshot 12](/assets/img/SOC%20Home%20Lab/12.png)

This command installs Sysmon and applies `sysmonconfig.xml` so it starts collecting detailed system events right away using that configuration.

Next, I opened Notepad as Administrator and opened `ossec.conf` from `C:\Program Files (x86)\ossec-agent` to forward these event logs to Wazuh.

![Screenshot 13](/assets/img/SOC%20Home%20Lab/13.png)

Under the log analysis section, I added a `<localfile>` block for Sysmon using `eventchannel`:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

> **Note:** To get the exact full name for `<location>`, open **Event Viewer**, go to **Applications and Services Logs > Microsoft > Windows**, scroll down to **Sysmon**, right-click it, and check **Properties**. That full name is what goes inside `<location>`.
{: .prompt-info }

> **Note:** After saving `ossec.conf`, we need to restart the Wazuh agent service so the new log collection configuration takes effect.
{: .prompt-warning }

In **Discover**, I filtered for `agent.name: Windows_Device` and searched for `sysmon` under `wazuh-archives*`. The Sysmon events showed up right away, confirming that everything is working as expected.

![Screenshot 14](/assets/img/SOC%20Home%20Lab/14.png)

### **Ubuntu Linux (`Ubuntu_Device`):** 

To get the same deep visibility on Ubuntu, I followed the official Microsoft `sysmonforlinux` steps to register the repository key and feed, update packages, and install `sysmonforlinux`.

![Screenshot 15](/assets/img/SOC%20Home%20Lab/15.png)

Next, I downloaded the `collect-all.xml` configuration file:

```bash
wget https://raw.githubusercontent.com/microsoft/MSTIC-Sysmon/refs/heads/main/linux/configs/collect-all.xml
```

Then, I installed Sysmon on Ubuntu using `collect-all.xml` so it starts monitoring system events:

```bash
sudo sysmon -i collect-all.xml
```

This command installs and starts the Sysmon service with `collect-all.xml` loaded, validating the configuration and linking the `sysmon.service` unit under `systemd`.

> **Note:** All of the Sysmon events are captured under the syslog in `/var/log`.
{: .prompt-info }

To test that everything worked, I ran `uname` on `Ubuntu_Device` and searched for it in **Discover** under `wazuh-archives*`, confirming that Sysmon is active and capturing events on Ubuntu.

![Screenshot 16](/assets/img/SOC%20Home%20Lab/16.png)

## 10. Real-Time File Integrity Monitoring (FIM)

File Integrity Monitoring (FIM) watches files and directories in real time and triggers an alert in the SIEM when a file is added, modified, or deleted, including file hashes and details about who made the change.

To test it, I created, edited, and deleted `test.txt` on both endpoints, then checked the captured events in Wazuh.

### **Windows 11 (`Windows_Device`):** 

First, I opened `ossec.conf` on `Windows_Device` to set up real-time monitoring on folders like `Desktop` and `Downloads`. I added two entries with real-time monitoring enabled.

![Screenshot 17](/assets/img/SOC%20Home%20Lab/17.png)

> **Note:** Remember to restart the Wazuh agent service after saving the file so the changes take effect.
{: .prompt-warning }

![Screenshot 18](/assets/img/SOC%20Home%20Lab/18.png)

Here is Wazuh catching all three actions on the test file.

### **Ubuntu Linux (`Ubuntu_Device`):** 

First, I opened `/var/ossec/etc/ossec.conf` on `Ubuntu_Device` using `nano` and added the real-time monitoring entry.

![Screenshot 19](/assets/img/SOC%20Home%20Lab/19.png)

> **Note:** Remember to restart the Wazuh agent service after saving the file so the changes take effect.
{: .prompt-warning }

![Screenshot 20](/assets/img/SOC%20Home%20Lab/20.png)

Here is Wazuh catching all three actions on the test file.

## 11. Attack Simulation 1: Linux SSH Intrusion

To test our Linux monitoring setup against an intrusion, I simulated a multi-stage attack from **Kali Linux (`192.168.182.128`)** targeting **`Ubuntu_Device` (`192.168.182.132`)** over **SSH**. The goal was to simulate brute-force credential guessing, unauthorized account creation, privilege escalation, and system reconnaissance. then verify how Wazuh and Linux Sysmon capture every step.

### Phase 1: Attack Execution (from Kali Linux)

1. **Failed Logins & Initial Access:** I ran multiple failed SSH login attempts against user ahmed to simulate password guessing, followed by a successful login (`ssh ahmed@192.168.182.132`).

   ![Screenshot 21](/assets/img/SOC%20Home%20Lab/21.png)

2. **Creating a New User and Escalating Privileges:** Once inside the system, I created a new local user named **test1** (`sudo adduser test1`) and added it to the **sudo** group (`sudo usermod -aG sudo test1`) to establish persistence and grant full administrative privileges.

   ![Screenshot 22](/assets/img/SOC%20Home%20Lab/22.png)

3. **Logging in with the New User:** From Kali, I opened a new SSH session using the newly created account (`ssh test1@192.168.182.132`).

   ![Screenshot 23](/assets/img/SOC%20Home%20Lab/23.png)

4. **System Reconnaissance (Discovery):** Inside the test1 session, I ran discovery commands (`whoami`, `getent group sudo`, and `cat /etc/passwd`) to check user privileges and inspect system accounts.

   ![Screenshot 24](/assets/img/SOC%20Home%20Lab/24.png)

5. **Detection & Account Removal (Cleanup):** Switching back to the primary administrator account (ahmed), I checked the sudo group (`getent group sudo`), spotted the unauthorized test1 account, and deleted it (`sudo deluser --remove-home test1`).

   ![Screenshot 25](/assets/img/SOC%20Home%20Lab/25.png)

### Phase 2: Log Investigation in Wazuh

1. **Authentication Alerts (`wazuh-alerts-*`):** Filtering for `Ubuntu_Device` in Wazuh Discover clearly showed the repeated `sshd: authentication failed` events (`Rule ID 5760`) coming from Kali (`192.168.182.128`), followed by the successful SSH login (`Rule ID 5715`).

   ![Screenshot 26](/assets/img/SOC%20Home%20Lab/26.png)

   ![Screenshot 27](/assets/img/SOC%20Home%20Lab/27.png)

2. **New User Creation (`wazuh-alerts-*`):** Wazuh immediately flagged the creation of test1 (`Rule ID 5902`), mapping the activity to MITRE ATT&CK persistence.

   ![Screenshot 28](/assets/img/SOC%20Home%20Lab/28.png)

   ![Screenshot 29](/assets/img/SOC%20Home%20Lab/29.png)

3. **Privilege Escalation (`wazuh-alerts-*`):** Wazuh also flagged the addition of test1 to the sudo group (`Rule ID 5402`), mapping the activity to MITRE ATT&CK privilege escalation.

   ![Screenshot 30](/assets/img/SOC%20Home%20Lab/30.png)

   ![Screenshot 31](/assets/img/SOC%20Home%20Lab/31.png)

4. **Successful SSH Login & Session Tracking (`wazuh-alerts-*`):** Wazuh recorded a successful SSH login and session start for test1 from `192.168.182.128` (`Rule ID 5715`). Tracking the session ID (`sshd-session[2461]`) across the logs shows when the session opened and closed, helping narrow down the exact timeframe and inspect what happened during it.

   ![Screenshot 32](/assets/img/SOC%20Home%20Lab/32.png)

   ![Screenshot 33](/assets/img/SOC%20Home%20Lab/33.png)

5. **Command-Line Hunting via Sysmon (`wazuh-archives-*`):** Because basic commands like `whoami` and `getent` do not trigger standalone alerts, I queried `wazuh-archives-*` and confirmed that **Linux Sysmon** captured the exact reconnaissance commands executed under test1.

   ![Screenshot 34](/assets/img/SOC%20Home%20Lab/34.png)

   ![Screenshot 35](/assets/img/SOC%20Home%20Lab/35.png)

6. **SSH Session Termination (`wazuh-alerts-*`):** Wazuh recorded the session closure for test1 under `sshd-session[2461]` (`Rule ID 5502`), allowing us to pinpoint the session window from opening to closing and review all activity within it.

   ![Screenshot 36](/assets/img/SOC%20Home%20Lab/36.png)

7. **Account Deletion Alert (`wazuh-alerts-*`):** Finally, Wazuh logged the removal of test1 (`Rule ID 5903`) when the administrator cleaned up the unauthorized account.

   ![Screenshot 37](/assets/img/SOC%20Home%20Lab/37.png)

### Phase 3: Report

- **Target Host:** `Ubuntu_Device` (`192.168.182.132` \| Agent ID: `002`)
- **Attacker IP:** `192.168.182.128` (Kali Linux)
- **MITRE ATT&CK Tactics:** Credential Access (`T1110`), Persistence (`T1136`), Privilege Escalation (`T1548` / `T1548.003`), Discovery (`T1087`)
- **Chronological Timeline:**

    1. **Brute Force & Initial Access:** Multiple failed SSH login attempts (`Rule ID 5760`) from `192.168.182.128` targeting ahmed, followed by successful SSH authentication (`Rule ID 5715`) under ahmed.
    2. **Persistence & Escalation:** Creation of unauthorized user test1 (`Rule ID 5902`), followed by privileged `sudo` execution to `root` (`Rule ID 5402`) running `usermod -aG sudo test1` to add test1 to the sudo group, then ending the ahmed session and switching to the new account.
    3. **Session Tracking & Discovery:** Remote SSH login and session start for test1 from `192.168.182.128` (port `59938`, `Rule ID 5715`) under `sshd-session[2461]`. Tracking `sshd-session[2461]` from session open (`23:51:51`) to session close (`23:53:15`, `Rule ID 5502`) isolates the exact window to correlate reconnaissance commands captured via Linux-Sysmon in `wazuh-archives-*`, including `whoami` (observed via process termination, `EventID=5`) and `getent group sudo` (process creation, `EventID=1`, spawned under `/usr/bin/bash`).
    4. **Remediation:** Administrator ahmed audited group membership and removed test1 via `userdel[2632]` (`Rule ID 5903`).

## 12. Attack Simulation 2: Windows RDP Intrusion

To test our Windows monitoring setup against an intrusion, I simulated a multi-stage attack from Kali Linux (`192.168.182.128`) targeting `Windows_Device` (`192.168.182.133`) over RDP. The goal was to simulate brute-force credential guessing, unauthorized account creation, privilege escalation, and system reconnaissance, then verify how Wazuh and Windows Sysmon capture every step.

### Phase 1: Attack Execution (from Kali Linux)

1. **Failed Logins & Initial Access:** Using `xfreerdp3` from Kali (`xfreerdp3 /v:192.168.182.133 /u:ahmed`), I simulated multiple failed RDP password attempts followed by a successful remote desktop login.

   ![Screenshot 38](/assets/img/SOC%20Home%20Lab/38.png)

   ![Screenshot 39](/assets/img/SOC%20Home%20Lab/39.png)

2. **Creating a New User and Escalating Privileges:** Inside the Windows session, I opened Command Prompt, created a new local user named test2 (`net user test2 Pass1234! /add`), and added it to the local Administrators group (`net localgroup administrators test2 /add`) to establish persistence and grant full administrative privileges.

   ![Screenshot 40](/assets/img/SOC%20Home%20Lab/40.png)

   ![Screenshot 41](/assets/img/SOC%20Home%20Lab/41.png)

3. **Logging in with the New User:** From Kali, I opened a new RDP session logging in directly as test2 (`xfreerdp3 /v:192.168.182.133 /u:test2`).

   ![Screenshot 42](/assets/img/SOC%20Home%20Lab/42.png)

4. **System Reconnaissance (Discovery):** Inside the test2 RDP session, I opened Command Prompt and ran discovery commands (`whoami`, `ipconfig`, `net user`, and `net localgroup administrators`) to confirm the current user context, inspect network details, enumerate local accounts, and check privileged group members.

   ![Screenshot 43](/assets/img/SOC%20Home%20Lab/43.png)

   ![Screenshot 44](/assets/img/SOC%20Home%20Lab/44.png)

5. **Detection & Account Removal (Cleanup):** Switching back to the primary administrator account (ahmed), I inspected the local Administrators group, spotted the unauthorized test2 account, and deleted it (`net user test2 /delete`).

   ![Screenshot 45](/assets/img/SOC%20Home%20Lab/45.png)

### Phase 2: Log Investigation in Wazuh

1. **Authentication Alerts (`wazuh-alerts-*`):** Filtering for `Windows_Device` (`192.168.182.133`) in Wazuh Discover showed the failed RDP logon attempts (`Event ID 4625`) coming from Kali (`192.168.182.128`) targeting ahmed, followed by the successful RDP logon (`Event ID 4624`).

   ![Screenshot 46](/assets/img/SOC%20Home%20Lab/46.png)

   ![Screenshot 47](/assets/img/SOC%20Home%20Lab/47.png)

   ![Screenshot 48](/assets/img/SOC%20Home%20Lab/48.png)

   ![Screenshot 49](/assets/img/SOC%20Home%20Lab/49.png)

2. **New User Creation (`wazuh-alerts-*`):** Filtering for `Windows_Device` (`192.168.182.133`) and searching for test2 in `wazuh-alerts-*` flagged the creation of the local test2 account (`Event ID 4720` / `Rule ID 60109`, level 8) performed under Subject Ahmed (`Logon ID: 0x23C29`), mapping the activity to MITRE ATT&CK `T1098` (Persistence, Account Manipulation).

   ![Screenshot 50](/assets/img/SOC%20Home%20Lab/50.png)

   ![Screenshot 51](/assets/img/SOC%20Home%20Lab/51.png)

3. **Privilege Escalation (`wazuh-alerts-*`):** Filtering for `Windows_Device` (`192.168.182.133`) and querying `data.win.system.eventID: "4732"` in `wazuh-alerts-*` confirmed a local group membership addition ("A member was added to a security-enabled local group.", `Event ID 4732`) targeting Administrators (`memberSid` ending in `-1002`, corresponding to test2) under Ahmed on Win11, establishing elevated access for the newly created account.

   ![Screenshot 52](/assets/img/SOC%20Home%20Lab/52.png)

   ![Screenshot 53](/assets/img/SOC%20Home%20Lab/53.png)

4. **Successful RDP Login & Session Tracking (`wazuh-alerts-*`):** Filtering for `Windows_Device` (`192.168.182.133`) and searching for test2 in `wazuh-alerts-*` showed a successful logon event ("An account was successfully logged on.") originating from `192.168.182.128` using Negotiate, with `WIN11$` appearing in the visible Subject block and a Logon ID prefix (`0x3E7...`) in the event details. Tracking the Logon ID across related Windows logs helps bound when the test2 session opened and closed to narrow down the exact investigation timeframe.

   ![Screenshot 54](/assets/img/SOC%20Home%20Lab/54.png)

   ![Screenshot 55](/assets/img/SOC%20Home%20Lab/55.png)

5. **Command-Line Hunting via Sysmon (`wazuh-archives-*`):** Because standard discovery commands do not always trigger standalone alerts, querying `wazuh-archives-*` on `Windows_Device` (`192.168.182.133`) confirmed Sysmon process creation (`Event ID 1`) activity under test2, including `whoami` (`C:\Windows\System32\whoami.exe`, `ProcessId: 7108`, `RuleName: technique_id=T1033,technique_name=System Owner/User Discovery`) as well as enumeration of the local Administrators group (`parentCommandLine: net localgroup administrators` via `C:\Windows\System32\net1.exe` at Dec 10, 2026 @ 04:49:24.654) alongside `ipconfig` and `net user`.

   ![Screenshot 56](/assets/img/SOC%20Home%20Lab/56.png)

   ![Screenshot 57](/assets/img/SOC%20Home%20Lab/57.png)

   ![Screenshot 58](/assets/img/SOC%20Home%20Lab/58.png)

   ![Screenshot 59](/assets/img/SOC%20Home%20Lab/59.png)

6. **RDP Session Termination (`wazuh-alerts-*`):** Filtering for `Windows_Device` (`192.168.182.133`) and querying `data.win.system.eventID: "4647"` and test2 in `wazuh-alerts-*` confirmed a user-initiated logoff event ("User initiated logoff:", `Event ID 4647`) for Account Name: test2 (Account Domain: Win11, `Logon ID: 0x6AC11A`), marking the end of that session window so no further user-initiated activity under that logon occurs afterward.

   ![Screenshot 60](/assets/img/SOC%20Home%20Lab/60.png)

   ![Screenshot 61](/assets/img/SOC%20Home%20Lab/61.png)

7. **Account Deletion Alert (`wazuh-alerts-*`):** Filtering for `Windows_Device` (`192.168.182.133`) and searching for test2 in `wazuh-alerts-*` showed a user account deletion event ("A user account was deleted.") on Win11, performed under Subject Ahmed (`Logon ID: 0x23C29`) against Target Account test2.

   ![Screenshot 62](/assets/img/SOC%20Home%20Lab/62.png)

   ![Screenshot 63](/assets/img/SOC%20Home%20Lab/63.png)

### SOC Phase 3: Mini-Incident Report: Windows RDP Intrusion

- **Target Host:** `Windows_Device` (Windows 11 \| `192.168.182.133` \| Agent ID: `001`)
- **Attacker IP:** `192.168.182.128` (Kali Linux)
- **MITRE ATT&CK Tactics:** Credential Access (`T1110`), Persistence (`T1098`  Account Manipulation), Discovery (`T1033`, `T1087`)
- **Chronological Timeline:**

    1. **Brute Force & Initial Access:** Multiple failed RDP logon attempts (`Event ID 4625`) from `192.168.182.128` targeting ahmed on `Windows_Device`, followed by a successful RDP logon (`Event ID 4624`).
    2. **Persistence & Escalation:** Creation of local account test2 (`Event ID 4720` / `Rule ID 60109`, mapped by Wazuh to `T1098` — Account Manipulation under Persistence) under Ahmed (`Logon ID: 0x23C29`), followed by adding the account (`memberSid` ending in `-1002`) to the local Administrators group (`Event ID 4732`, `Dec 10, 2026 @ 04:41:30.138`).
    3. **Session Tracking & Discovery:** Remote logon for test2 from `192.168.182.128` (Negotiate, showing Logon ID prefix `0x3E7...` in the Subject details of the logon capture), ending with a user-initiated logoff (`Event ID 4647`, `Logon ID: 0x6AC11A`). Activity within that session window correlates with Sysmon process creation logs (`Event ID 1`) in `wazuh-archives-*`, including `whoami` (`C:\Windows\System32\whoami.exe`, `ProcessId: 7108`, `T1033`, `Dec 10, 2026 @ 04:47:45.985`) and `net localgroup administrators` (spawned via `C:\Windows\System32\net1.exe`, `Dec 10, 2026 @ 04:49:24.654`), alongside `ipconfig` and `net user`.
    4. **Remediation:** Administrator Ahmed (`Logon ID: 0x23C29`) removed the unauthorized test2 account (`Event ID 4726`  "A user account was deleted.") on `Windows_Device`.

## 13. Building a Custom Dashboard

Checking thousands of raw log lines by hand is slow and makes it easy to miss important events. A Custom Dashboard puts Windows and Linux security events on one screen so a SOC analyst can see account changes and failed logins right away.

To build it, I went to Explore, opened Dashboards, selected Create new dashboard, and built the view across Three steps.

![Screenshot 64](/assets/img/SOC%20Home%20Lab/64.png)

### Step 1: Created Users (Windows and Linux): Metric Panel

This panel shows how many new user accounts were created on each machine.

- Index pattern: `wazuh-alerts-*`
- Query (DQL): `data.win.system.eventID: "4720" OR rule.id: "5902"`
- Bucket: Under Buckets, I added Split group using Terms on `agent.name`. This splits the total cleanly into 1 for `Ubuntu_Device` and 1 for `Windows_Device`.

![Screenshot 65](/assets/img/SOC%20Home%20Lab/65.png)

> **Note (IDs used in this step):**
>
> - `data.win.system.eventID: "4720"`  Windows: a user account was created.
> - `rule.id: "5902"`  Wazuh rule for Linux: new user added to the system.
{: .prompt-info }

### Step 2: Account Management Timeline: Bar Chart Panel

This panel tracks when user accounts were created, given admin access, or deleted across both machines.

- Index pattern: `wazuh-archives-*` (after refreshing the index pattern fields so every event field shows up).
- Query (DQL): `data.win.system.eventID: ("4720" OR "4732" OR "4726") OR rule.id: ("5902" OR "5901" OR "5904" OR "5903")`
- Buckets and Chart Type: I set the X-axis to Date Histogram using timestamp, then added Split series (Terms) on `agent.name` and `rule.description`. I switched the chart type from Line to Bar so short lab events appear as clear bars instead of tiny dots.

![Screenshot 66](/assets/img/SOC%20Home%20Lab/66.png)

![Screenshot 67](/assets/img/SOC%20Home%20Lab/67.png)

![Screenshot 68](/assets/img/SOC%20Home%20Lab/68.png)

> **Note (IDs used in this step):**
>
> - `data.win.system.eventID: "4720"`  Windows: a user account was created.
> - `data.win.system.eventID: "4732"`  Windows: a member was added to a security-enabled local group (such as Administrators).
> - `data.win.system.eventID: "4726"`  Windows: a user account was deleted.
> - `rule.id: "5902"`  Linux: new user added to the system.
> - `rule.id: "5901"`  Linux: new group added to the system.
> - `rule.id: "5904"`  Linux: user added to a group or group membership changed (such as adding test1 to sudo).
> - `rule.id: "5903"`  Linux: user removed from the system.
{: .prompt-info }

### Step 3: Failed SSH and RDP Authentication Attempts: Data Table Panel

This panel lists failed remote login attempts on both Linux (SSH) and Windows (RDP) with key details in one table.

- Index pattern: `wazuh-alerts-*`
- Query (DQL): `rule.groups: "authentication_failed"` to match both SSH and RDP login failures.
- Buckets (Split rows): I started with `agent.name`, `agent.ip`, `data.dstuser`, `timestamp` (Date Histogram), `data.srcip`, and `rule.description`. The table automatically adds Count to show how many attempts match each row.

  ![Screenshot 69](/assets/img/SOC%20Home%20Lab/69.png)

### Fixing Missing Values with Scripted Fields

If you looked closely at the first version of the table, Windows rows showed Missing for the target username and attacker IP. That happens because each operating system saves those values under different field names:

- Linux logs save them in `data.srcip` and `data.dstuser`.
- Windows logs save them in `data.win.eventdata.ipAddress` and `data.win.eventdata.targetUserName`.

Instead of adding extra columns or typing default text (missing), I created two Scripted Fields under Dashboards Management, Index patterns, `wazuh-alerts-*`, and Scripted fields so each row pulls its real value from whichever OS created the log:

![Screenshot 70](/assets/img/SOC%20Home%20Lab/70.png)

1. `Unified_Source_IP` (string):

   ```java
   if (doc.containsKey('data.srcip') && doc['data.srcip'].size() > 0) {
     return doc['data.srcip'].value;
   }
   if (doc.containsKey('data.win.eventdata.ipAddress') && doc['data.win.eventdata.ipAddress'].size() > 0) {
     return doc['data.win.eventdata.ipAddress'].value;
   }
   return 'Local / Internal';
   ```

   ![Screenshot 71](/assets/img/SOC%20Home%20Lab/71.png)

2. `Unified_Target_User` (string):

   ```java
   if (doc.containsKey('data.dstuser') && doc['data.dstuser'].size() > 0) {
     return doc['data.dstuser'].value;
   }
   if (doc.containsKey('data.win.eventdata.targetUserName') && doc['data.win.eventdata.targetUserName'].size() > 0) {
     return doc['data.win.eventdata.targetUserName'].value;
   }
   return 'System';
   ```

   ![Screenshot 72](/assets/img/SOC%20Home%20Lab/72.png)

After replacing `data.dstuser` and `data.srcip` in the table buckets with `Unified_Target_User` and `Unified_Source_IP` (giving the final column order: `agent.name`, `agent.ip`, `Unified_Target_User`, `timestamp`, `Unified_Source_IP`, `rule.description`, and Count), real values such as ahmed and `192.168.182.128` appeared cleanly across both Windows and Linux rows, while local system checks without a remote IP fell back to System and Local / Internal.

![Screenshot 73](/assets/img/SOC%20Home%20Lab/73.png)

Here is the completed custom dashboard:

![Screenshot 74](/assets/img/SOC%20Home%20Lab/74.png)

Using this dashboard alongside raw log investigation and incident timelines lets an analyst spot suspicious spikes quickly, then go to the underlying Windows Security, Sysmon, and Linux logs to confirm exact context before taking action.

## 14. Custom Detection Rules and Automated Active Response

Detecting an attack is only half the job; a SOC also needs a fast way to stop repeated attempts without waiting for manual intervention. Custom detection rules let you define the exact failure count and time window that trigger an alert, while active response automatically enables a built-in block command on the target endpoint as soon as the rule fires.

### Step 1: Adding Custom Rules in local_rules.xml

On `Wazuh_Server`, I added two custom rules to `/var/ossec/etc/rules/local_rules.xml` mapped to MITRE ATT&CK `T1110` (Brute Force). Both rules trigger at level 10 when three failed login attempts occur within 120 seconds from the same source:

![Screenshot 75](/assets/img/SOC%20Home%20Lab/75.png)

![Screenshot 76](/assets/img/SOC%20Home%20Lab/76.png)


> **Note (IDs used in this step):**
>
> - `rule.id: "5760"`  Built-in Wazuh rule for a failed Linux sshd login attempt.
> - `rule.id: "100101"`  Custom rule triggered after three failed SSH logins from the same source IP within 120 seconds.
> - `rule.id: "60122"`  Built-in Wazuh rule for a failed Windows logon attempt.
> - `rule.id: "100102"`  Custom rule triggered after three failed Windows RDP logins sharing the same `win.eventdata.ipAddress` value within 120 seconds.
> - `T1110`  MITRE ATT&CK technique for Brute Force.
{: .prompt-info }

### Step 2: Enabling Active Response in ossec.conf

Next, I opened `/var/ossec/etc/ossec.conf` on `Wazuh_Server` and added two active response blocks under the active response section. Setting `location` to `local` means the Wazuh server sends the alert trigger, and the Wazuh agent installed on the targeted endpoint executes the block command locally on that machine rather than blocking traffic on the server itself. Setting `timeout` to `180` removes the block automatically after three minutes (180 seconds):

![Screenshot 77](/assets/img/SOC%20Home%20Lab/77.png)

```xml
  <active-response>
    <disabled>no</disabled>
    <command>firewall-drop</command>
    <location>local</location>
    <rules_id>100101</rules_id>
    <timeout>180</timeout>
  </active-response>

  <active-response>
    <disabled>no</disabled>
    <command>win_route-null</command>
    <location>local</location>
    <rules_id>100102</rules_id>
    <timeout>180</timeout>
  </active-response>
```

After saving both files, I validated the configuration and restarted the Wazuh manager so the new rules and response actions took effect:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t && sudo systemctl restart wazuh-manager
```

### Step 3: Testing Automated Blocking on Ubuntu SSH

1. **Triggering failed SSH logins:** From Kali Linux (`192.168.182.128`), I ran repeated failed SSH login attempts against ahmed on `Ubuntu_Device` (`192.168.182.132`), hitting Permission denied before the connection stalled.

   ![Screenshot 78](/assets/img/SOC%20Home%20Lab/78.png)

2. **Detection timeline and local containment:** Filtering `wazuh-alerts-*` for `Ubuntu_Device` captures the full sequence in chronological order: initial SSH/PAM authentication failures (03:20:46 to 03:21:00), custom rule `100101` firing once the threshold was met (Multiple SSH login failures observed from the same source IP at 03:21:00.525), and `firewall-drop` executing locally via the agent (Host Blocked by firewall-drop Active Response at 03:21:02.484).

   ![Screenshot 79](/assets/img/SOC%20Home%20Lab/79.png)

> **Note (Active Response IDs):**
>
> - `rule.id: "651"`  Built-in Wazuh alert logged when active response blocks a host (`Host Blocked by firewall-drop Active Response`).
> - `rule.id: "652"`  Built-in Wazuh alert logged when the block is lifted after the timeout expires.
{: .prompt-info }

## 15. What I Learned

Building this SOC lab gave me practical, hands-on experience across the entire security monitoring and incident response lifecycle:

- **Architecting a Multi-Platform SOC Environment:** I learned how to design an isolated virtual network, manage system resources across multiple VMs, and deploy and maintain Wazuh agents across both Windows and Linux.
- **Achieving Deep Visibility Beyond Basic Logs:** I saw how combining Sysmon with Wazuh archives reduces blind spots, letting me trace command-line activity even when attackers rely on built-in OS tools that do not trigger default alerts.
- **Thinking Like Both Attacker and Defender:** Simulating full intrusion lifecycles (brute force, persistence, privilege escalation, discovery, and cleanup) taught me how to correlate separate log entries into a clear, step-by-step incident timeline mapped to MITRE ATT&CK.
- **Custom Dashboards & Log Normalization:** Building a custom dashboard made log review easier so key events are less likely to be missed across Windows and Linux, while handling multi-OS log differences highlighted the value of normalizing fields across sources.
- **Automating Incident Containment:** I learned how to write custom XML detection rules and enable built-in active response actions to contain repeated attempts instead of waiting for manual intervention.

## 16. Tools & Technologies Used

- **Virtualization:** VMware Workstation Pro
- **Operating Systems:** Ubuntu Server, Windows 11 Pro, Kali Linux
- **SIEM & XDR:** Wazuh (Server, Indexer, Dashboard, Agents, Filebeat, Archives, FIM, Active Response)
- **Endpoint Telemetry:** Microsoft Sysmon, Sysmon for Linux, Security Event Logs
- **Search & Visualization:** OpenSearch Dashboards, DQL, Scripted Fields
- **Frameworks:** MITRE ATT&CK
- **Attack, Admin & Config Tools:** xfreerdp3, OpenSSH (ssh / sshd), iptables, PowerShell, Command Prompt (net, net1.exe, whoami, ipconfig), Linux CLI (adduser, usermod, userdel, getent, sudo, systemctl).

## 17. Future Expansion

Finishing this write-up does not mean the lab is done. A SOC home lab is an ongoing project that evolves as new detections, telemetry sources, and response workflows are added. To push this setup closer to an enterprise-grade SOC architecture, planned additions include:

- **Threat Intelligence Integration:** Connecting the VirusTotal API with Wazuh active response to check file hashes automatically and trigger follow-up containment actions on known malicious indicators.
- **Network Intrusion Detection (NIDS):** Deploying Suricata on Linux and forwarding its alerts into Wazuh to spot port scans, web attack attempts, and unusual network traffic.
- **SOAR & Case Management:** Integrating TheHive and Cortex to open investigation cases automatically from high-severity Wazuh alerts and enrich observables.
- **Active Directory & Identity Telemetry:** Introducing a domain controller and centralized authentication logs so investigations cover Kerberos activity, privilege changes, and lateral movement.
- **Firewall & Edge Telemetry:** Introducing a firewall and forwarding its logs to Wazuh to correlate blocked connections, NAT translations, and perimeter drops with host activity.
- **DNS & Network Visibility:** Collecting DNS query logs to spot suspicious domains, newly registered hosts, and unusual outbound lookups alongside endpoint alerts.

![Screenshot 80](/assets/img/SOC%20Home%20Lab/80.png)

## 18. Conclusion

Building this SOC Home Lab from scratch provided practical, hands-on experience across core security operations workflows from deploying agents and collecting endpoint telemetry to simulating multi-platform attacks, investigating incidents, building custom dashboards, and automating containment. Combining Wazuh SIEM, Sysmon, FIM, and Active Response establishes a strong defensive baseline that supports Tier 1 SOC workflows from initial triage and severity assessment to deeper investigation, containment, or escalation.

I'm so excited to keep building on this setup, tackle the expansion plans above one by one, and document each phase so stay tuned for the upcoming write-ups.
