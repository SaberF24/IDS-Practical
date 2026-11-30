# VM Network Security Lab: Intrusion Detection with Snort

## Project Overview
This project demonstrates the setup of a virtualized lab environment to simulate, detect, and analyse network attacks. I configured an Ubuntu Virtual Machine to act as both the attacker and defender, utilizing **Snort** (an open-source Intrusion Detection System) to monitor traffic and trigger alerts based on custom-defined rules. 

For a full breakdown of the setup, methodology, and screenshots, please view the **[Full Practical Report](./Project_Report.pdf)**.

## Tech Stack & Tools
*   **Virtualization:** Oracle VirtualBox
*   **Operating System:** Ubuntu Linux
*   **Security Tool:** Snort IDS (v2.9.20)
*   **Protocols Analyzed:** TCP, FTP, HTTP

## Custom Snort Rules Developed
I authored three specific rules in the `local.rules` file to detect common network attacks:

1.  **FTP Brute Force Detection:** Monitors FTP traffic (port 21) for 3 or more `USER` commands within 30 seconds from the same source IP, indicating an automated credential stuffing attack.
2.  **Nmap TCP SYN Scan Detection:** Monitors for rapid TCP SYN packets (flags:S) targeting multiple ports within a short timeframe, indicative of port scanning.
3.  **SQL Injection Attempt Detection:** Inspects HTTP traffic (port 80) for consecutive `union` and `select` keywords, a common pattern for UNION-based SQL injection attacks.

## How to Replicate This Lab

### Prerequisites
*   Oracle VirtualBox installed on your host machine.
*   An Ubuntu ISO (Desktop or Server).

### Step 1: VM Setup
1. Create a new VM in VirtualBox and install Ubuntu.
2. Configure the network adapter to use a NAT or Bridged Adapter so it has an IPv4 address.
3. Check your IP address using: `ip a`

### Step 2: Install Snort
Update your package list and install Snort:
```bash
sudo apt update
sudo apt install snort -y
```
(During installation, you will be prompted to enter your network subnet. You can usually accept the default or enter your specific subnet, e.g., 10.0.2.0/24)

### Step 3: Apply Custom Rules
1. Clone this directory or download the local.rules file.
2. Move the file to the Snort rules directory
```bash
sudo cp local.rules /etc/snort/rules/local.rules
```
3. Ensure that snort.conf is configured to include the local.rules file. (Ensure the line "include $RULE_PATH/local.rules" remains uncommented).

### Step 4: Run Snort in IDS Mode
To start snort and view alerts in console, run:
```bash
sudo snort -A console -q -c /etc/snort/snort.conf -i <your-interface-name>
```
(Be sure to include your actual network interface, e.g. enp0s3 or eth0)

### Step 5: Simulate Attacks
Open a new terminal window to act as the "attacker" and run the following commands to trigger the alerts:
- Trigger Nmap Scan Rule: nmap -sS 127.0.0.1
- Trigger FTP Brute Force Rule: (Requires an FTP server running) ftp 127.0.0.1 and enter fake credentials rapidly 3 times.
- Trigger SQL Injection Rule: curl "http://127.0.0.1/?id=1" UNION SELECT username, password FROM users--"



