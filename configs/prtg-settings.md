# PRTG settings used in this lab

PRTG Network Monitor 26.4.126.1836, http://127.0.0.1, Local Probe, free tier (100 sensors).

## Structure

Local Probe
- Group: VyOS-Lab (credentials stored here, values not in this repo)
  - Device: R1 (192.168.233.11)
  - Device: SW1 (192.168.233.12)

## Sensors kept per device (7)

1. Ping v2
2. (002) MGMT-NAT Traffic
3. (003) eth1 Traffic
4. SNMP CPU Usage
5. SNMP Memory v2
6. SNMP Uptime v2
7. SNMP Linux Load Average

## Traffic sensor change (002 and 003, both devices)

Connection Status Handling:
- default: Ignore all disconnected states
- used: Show down status for all disconnected states

## State triggers

| Level | Rule |
|---|---|
| Root (default) | Down for 600 s, send email |
| Group VyOS-Lab | Down for 60 s, send email |
| Group VyOS-Lab | Down for 300 s, no notification |
| Group VyOS-Lab | No longer Down, send email |

Group VyOS-Lab is set to "Only use the notification triggers defined above".

## Email (SMTP relay)

| Setting | Value |
|---|---|
| Server | smtp.gmail.com |
| Port | 587 |
| Authentication | Standard |
| User | <REDACTED> |
| Password (Gmail app password) | <REDACTED> |
| Alert address | <REDACTED> |

Gmail app passwords need 2-Step Verification on the Google account.
