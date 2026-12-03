# SOC-Home-Lab

## Overview

This repository showcases the hand-on labs demonstrating network configuration troubleshooting and analysing logs from <a href="https://github.com/wazuh/wazuh">Wazuh</a> dashboard to different endpoints and mapping them to <a href="https://github.com/mitre-attack/attack-website">MITRE Att&ck Framework</a>

## Architecture

Get Virtualbox from <a href="https://www.virtualbox.org/wiki/Downloads">Virtualbox website</a>

<img width="957" height="505" alt="image" src="https://github.com/user-attachments/assets/cc74a42a-b8f8-4be6-9067-baac0fcd713d" />


## Technologies used:

### pfSense:
- For network segmentation, traffic control, logging, and DNS services (isolated encironment)
- Get pfSense from <a href="https://www.pfsense.org/downloads/">pfSense Website</a>

### Kali:
- Attack machine lunching real attacks
- Get Kali from <a href="https://www.kali.org/get-kali/#kali-installer-images">Kali Website</a>

### Windows Server:
- The target machine generating security logs
- Get Windows Server from <a href="https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022">Microsoft Website</a>

### Ubuntu server:
- Running Web Servers, Databases, Docker, Python scripts, and System Automation Scripts
- Running Wazuh SIEM: Collecting and analyzing security data from endpoints, (Windows server agent, etc.). The Wazuh dashboard can be accessed from any network device
- Get Ubuntu from <a href="https://ubuntu.com">Ubuntu Website</a>

### Screenshot of Wazuh running in Ubuntu Server VM and accessed from Kali VM

<img width="957" height="503" alt="image" src="https://github.com/user-attachments/assets/6a1787c2-fa58-468a-bff8-9ae53aabdce2" />

### Deployed Wazuh agent on Windows Server and running

<img width="954" height="512" alt="image" src="https://github.com/user-attachments/assets/fb4e05fa-7f72-4f7f-a5ad-75548059fe1b" />
