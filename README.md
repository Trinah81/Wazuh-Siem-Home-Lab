# Wazuh SIEM Home Lab Setup & Configuration

I put together this guide while building my personal Wazuh SIEM home lab on Windows 11. My goal was to get hands-on experience deploying a SIEM from scratch, enrolling an endpoint to monitor real security events, and troubleshooting the networking challenges that come with running Wazuh inside WSL.

**[Read the Full Setup Guide (PDF)](./WAZUH%20SIEM%20HOME%20LAB%20SETUP%20AND%20CONFIGURATION.pdf)**

### What's Inside
* **Setting Up WSL & Ubuntu:** Installing Windows Subsystem for Linux and getting Ubuntu running on Windows 11.
* **Installing Wazuh:** Using the all-in-one installation assistant, checking services on port 443, and resetting the default admin password when login failed.
* **Connecting a Windows Endpoint:** Verifying network connectivity on ports 1514 and 1515, then installing and enrolling my Windows 11 laptop as an active agent.
* **Managing User Accounts:** Creating a second internal user account with proper role permissions.
* **Sharing the Dashboard Remotely:** Using a temporary Cloudflare Quick Tunnel (`cloudflared`) to let a colleague log into my local WSL dashboard from their laptop without touching Windows Firewall rules.
