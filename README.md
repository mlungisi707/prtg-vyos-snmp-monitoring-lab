<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:04302b,50:0f7a5c,100:7ac143&height=230&section=header&text=PRTG%20%2B%20VyOS%20SNMP%20Monitoring%20Lab&fontSize=40&fontColor=ffffff&animation=fadeIn&desc=NOC%20monitoring%20%7C%20SNMPv2c%20%7C%20Email%20alerts%20%7C%20Controlled%20failure%20test&descSize=16&descAlignY=72)

![PRTG](https://img.shields.io/badge/PRTG-26.4.126.1836-0f7a5c?style=for-the-badge)
![VyOS](https://img.shields.io/badge/VyOS-2026.12.07--rolling-04302b?style=for-the-badge)
![VMware](https://img.shields.io/badge/VMware%20Workstation-17.6.4-607078?style=for-the-badge)
![SNMP](https://img.shields.io/badge/SNMP-v2c-7ac143?style=for-the-badge)
![SMTP](https://img.shields.io/badge/Alerts-SMTP%20relay-0f7a5c?style=for-the-badge)
![iperf3](https://img.shields.io/badge/iperf3-930%20Mbit%2Fs-04302b?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Complete-7ac143?style=for-the-badge)

**Built by Mlungisi (Soweto) · Network Engineer · Johannesburg, South Africa**

</div>

---

## 00 · Summary

I built a small NOC-style monitoring lab. PRTG Network Monitor runs on my Windows laptop. It watches two VyOS virtual machines (a router called **R1** and a switch-style device called **SW1**) using ping and SNMPv2c.

I then broke a link on purpose and checked that PRTG showed it, sent one **Down** email, and sent one **recovery** email when I fixed it.

| Item | Result |
|---|---|
| Devices monitored | 2 (R1, SW1) |
| Sensors kept per device | 7 |
| Alert path | PRTG → Gmail SMTP relay → inbox |
| Failure test | R1 `eth1` disabled, 1 Down email, 1 recovery email |
| Link speed test | about 930 Mbit/s, 0 retransmits (iperf3) |

> This README lists what I proved and what I could **not** prove. See section 09.

---

## 01 · Network design

![bar](https://img.shields.io/badge/%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83-%E2%80%83-0f7a5c?style=for-the-badge)

There are two links between the VMs.

| Link | Type | R1 | SW1 | Purpose |
|---|---|---|---|---|
| Management | VMware NAT (VMnet8) 192.168.233.0/24, gateway .2 | eth0 192.168.233.11/24 | eth0 192.168.233.12/24 | SSH and SNMP from PRTG |
| Data | VMware LAN Segment `LAN-R1-SW1` | eth1 10.10.10.1/30 | br0 10.10.10.2/30 (eth1 is the only member) | Traffic test and the failure test |

The laptop adapter on VMnet8 is 192.168.233.1. PRTG runs on the laptop and uses the Local Probe.

**Limit:** SW1 has only one bridge member, so this is bridge configuration practice, not multi-port switching.

*Figure 1: VMware NAT DHCP settings for VMnet8.*

![01](images/01-vmware-nat-dhcp-settings.png)

*Figure 2: R1 adapter 2 attached to the LAN Segment.*

![02](images/02-r1-adapter2-lan-segment.png)

*Figure 3: R1 interfaces and config after a reboot (config survives reboot).*

![03](images/03-r1-config-after-reboot.png)

---

## 02 · Data link checks

![bar](https://img.shields.io/badge/%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83-%E2%80%83-0f7a5c?style=for-the-badge)

*Figure 4: SW1 bridge `br0` lists `eth1` as a member.*

![04](images/04-sw1-bridge-data-link.png)

*Figure 5: R1 pings SW1 on the data link, 3 of 3 replies.*

![05](images/05-r1-data-link-ping.png)

---

## 03 · SNMP setup

![bar](https://img.shields.io/badge/%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83-%E2%80%83-0f7a5c?style=for-the-badge)

SNMPv2c is read-only. It is limited to 192.168.233.0/24 and listens only on each device's management address. The secret value is stored in PRTG (group `VyOS-Lab` credentials) and is **not** in this repo. Configs use `<REDACTED>`.

SNMPv3 is the next step. SNMPv2c sends its secret in clear text, so it is fine for a lab but not for production.

*Figure 6: SW1 listening on 192.168.233.12:161.*

![06](images/06-sw1-snmp-listening.png)

*Figure 7: R1 listening on 192.168.233.11:161.*

![07](images/07-r1-snmp-listening.png)

---

## 04 · PRTG design

![bar](https://img.shields.io/badge/%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83-%E2%80%83-0f7a5c?style=for-the-badge)

Group `VyOS-Lab` sits under the Local Probe with devices R1 and SW1. Auto-discovery created 42 sensors on R1. I removed the noisy ones and kept **7 per device**:

| # | Sensor | Why |
|---|---|---|
| 1 | Ping v2 | Is the device reachable? |
| 2 | (002) MGMT-NAT Traffic | Management interface traffic |
| 3 | (003) eth1 Traffic | Data link traffic and link state |
| 4 | SNMP CPU Usage | CPU |
| 5 | SNMP Memory v2 | Memory |
| 6 | SNMP Uptime v2 | Reboot detection |
| 7 | SNMP Linux Load Average | Load |

**Traffic sensor change:** on (002) and (003), on both devices, I changed *Connection Status Handling* from "Ignore all disconnected states (default)" to "Show down status for all disconnected states". Without this change, a disabled interface is not shown as Down. I did not test the default behaviour in the failure test.

*Figure 8: clean baseline tree after pruning (11 Dec).*

![08](images/08-prtg-clean-baseline-tree.png)

*Figure 9: trigger rules saved on group `VyOS-Lab` before the test.*

![09](images/09-prtg-group-trigger-rules.png)

**Triggers**

| Level | Rule |
|---|---|
| Root (default) | Down for 600 s → email |
| Group `VyOS-Lab` | Down for 60 s → email; 300 s → no notification; no longer Down → email. Set to "Only use the notification triggers defined above" |

---

## 05 · Email alerts

![bar](https://img.shields.io/badge/%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83-%E2%80%83-0f7a5c?style=for-the-badge)

PRTG direct delivery failed with "Can not connect to MX servers". Ports 25 and 587 and DNS tested fine from the laptop, so the cause is **unexplained**. I switched to an SMTP relay.

| Setting | Value |
|---|---|
| Server | smtp.gmail.com |
| Port | 587 |
| Auth | Standard, Gmail app password (needs 2-Step Verification) |
| Password | `<REDACTED>` |
| Alert address | throwaway Gmail (blurred) |

The first app password was exposed by mistake. I deleted it and made a new one. I will delete the throwaway app password in Google after the lab.

*Figure 10: before. Direct delivery error.*

![10](images/10-email-mx-error-before.png)

*Figure 11: after. "Status sending Email: OK" at 23:10:01 on 9 Dec.*

![11](images/11-email-relay-ok-after.png)

*Figure 12: the test email arrived in Gmail.*

![12](images/12-gmail-test-email.png)

---

## 06 · Controlled failure test (12 Dec)

![bar](https://img.shields.io/badge/%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83-%E2%80%83-0f7a5c?style=for-the-badge)

**Plan:** disable R1 `eth1`, watch PRTG, restore, watch PRTG again.

| Time | Event |
|---|---|
| 09:02 | R1 `eth1` disabled. R1 (003) eth1 Traffic is red ("interface disconnected"). Both Ping v2 sensors stay green. |
| 09:04 | Down email received |
| about 09:12 | `eth1` restored. R1 pings SW1 3/3 and `eth1` shows u/u |
| 09:13 | Recovery email received |
| 09:19 | Tree all green, traffic values back |

The pings stayed green because the **device** was up. Only the **link** was down. This is why the traffic sensor matters.

*Figure 13: R1 console, disable, commit, save, exit, show interfaces (A/D).*

![13](images/13-r1-eth1-disable-console.png)

*Figure 14: R1 eth1 red, both pings green.*

![14](images/14-prtg-eth1-red-pings-green.png)

*Figure 15: Alarms page. The "Probe Health" 950 % delay is a false alarm caused by my laptop's own load.*

![15](images/15-prtg-alarms-probe-health.png)

*Figure 16: Down email at 09:04.*

![16](images/16-down-email-0904.png)

*Figure 17: `eth1` restored, R1 ping 3/3, interfaces u/u.*

![17](images/17-r1-eth1-restored-ping.png)

*Figure 18: recovery email at 09:13.*

![18](images/18-recovery-email-0913.png)

*Figure 19: all green with traffic at 09:19.*

![19](images/19-prtg-all-green-after-restore.png)

*Figure 20: Gmail search `eth1 after:2026/12/12` returns exactly 2 emails (Down 09:04, Down ended 09:13).*

![20](images/20-gmail-search-two-emails.png)

### Saved config check

I ran `save` while `eth1` was still disabled, by mistake. I then checked the saved config on R1 (12 Dec, 22:13, after the link was restored). The `eth1` lines show the address, description and default offload settings, with no `disable` line.

```text
vyos@R1:~$ show configuration commands | grep eth1
set interfaces ethernet eth1 address '10.10.10.1/30'
set interfaces ethernet eth1 description 'DATA-LINK-TO-SW1'
set interfaces ethernet eth1 offload gro
set interfaces ethernet eth1 offload gso
set interfaces ethernet eth1 offload sg
set interfaces ethernet eth1 offload tso

vyos@R1:~$ grep -A6 "eth1 {" /config/config.boot
    ethernet eth1 {
        address "10.10.10.1/30"
        description "DATA-LINK-TO-SW1"
        offload {
            gro
            gso
            sg
```

The second command prints only 6 lines after the match, so the output stops at `sg`. The first command lists every `eth1` line and has no `disable`. This check was run after the restore, so it shows the saved file as it is now.

---

## 07 · Throughput test

![bar](https://img.shields.io/badge/%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83-%E2%80%83-0f7a5c?style=for-the-badge)

iperf3 server runs on R1, client on SW1, over the data link. Result: about 930 Mbit/s with 0 retransmits. PRTG traffic sensors showed the load.

```bash
# R1
iperf3 -s -D
# SW1
iperf3 -c 10.10.10.1 -t 180
```

*Figure 21: iperf3 client output on SW1.*

![21](images/21-iperf3-client-930mbit.png)

*Figure 22: R1 interfaces up (eth1 u/u) and iperf3 server started with `iperf3 -s -D`.*

![22](images/22-r1-iperf3-server-start.png)

---

## 08 · Troubleshooting matrix

![bar](https://img.shields.io/badge/%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83-%E2%80%83-0f7a5c?style=for-the-badge)

All rows are real problems from this lab.

| Problem | What I saw | Action / result |
|---|---|---|
| Installer blocked | Error 4551, Smart App Control | Turned off App & browser control for the install. **Re-enable after the lab.** |
| Old PRTG data left behind | `C:\ProgramData\Paessler` remained after uninstall | Deleted it, checked "File Not Found" |
| Email will not send | "Can not connect to MX servers" | Used Gmail SMTP relay with an app password. Direct-delivery cause unexplained |
| App password exposed | Password visible in a screenshot | Deleted it in Google, made a new one, never uploaded that screenshot |
| Too many sensors | Auto-discovery made 42 on R1, with false alarms (Swap, Disk Free `/etc/frr/frr.conf`) | Pruned to 7 |
| Link down not shown | Traffic sensor ignores disconnected states by default | Changed to "Show down status for all disconnected states" |
| Wrong SNMP entry | A stray extra SNMP entry created on SW1 by a typo | Found on review, removed, verified |
| Grey SNMP sensors | CPU, Memory v2, Uptime v2 on R1 and SW1 went grey, "No data since 2026/12/11 12:28:51" | **Cause not determined.** Paused them |
| Probe Health false alarm | "950 %" delay on the Alarms page | Caused by the laptop's own load |
| `save` while link disabled | I saved config with `eth1` disabled | Checked saved config: clean, no `disable` line |
| Alert delay | First Down email about 3 min 20 s after the last good reading, not 10 min | Group trigger is 60 s. Exact split of the delay not verified |
| One-sided detection | SW1's own `eth1` sensor stayed green | Known limit, see section 09 |
| VM console sticks | Console hung on a `grep` with a pipe | Use SSH from PowerShell instead |

---

## 09 · Honest limits

![bar](https://img.shields.io/badge/%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83-%E2%80%83-0f7a5c?style=for-the-badge)

- **Trigger suppression is not proven.** The outage lasted only about 10 minutes, so Figure 20 does not show that Root's 600 s trigger was suppressed. What the test shows: the lab group has its own 60 s trigger, set to ignore inherited ones, and the test gave exactly one Down email and one recovery email.
- **Recovery email durations conflict.** The recovery email says "Downtime 8 m 59 s" but also "Last Up 12 m 28 s". I cannot explain this, so I quote **clock times only**.
- **Down email delay.** The first Down email came about 3 min 20 s after the last good reading. My guess is one Warning scan plus the 60 s trigger. I did not verify it.
- **One-sided detection.** SW1's `eth1` sensor stayed green while R1's `eth1` was disabled. My guess is that VMware keeps the other end up. I did not prove this.
- **Grey sensors.** Six SNMP sensors went grey. The cause is not determined. An optional later test is to resume them.
- **SNMPv2c** is clear text. SNMPv3 is the next step.
- **Lab only.** One laptop, VMs, one probe, free tier (100 sensors).

---

## 10 · Repo layout and cleanup

![bar](https://img.shields.io/badge/%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83%E2%80%83-%E2%80%83-0f7a5c?style=for-the-badge)

```text
prtg-vyos-snmp-monitoring-lab/
├── README.md
├── configs/
│   ├── r1-vyos.conf
│   ├── sw1-vyos.conf
│   ├── prtg-settings.md
│   └── test-commands.md
└── images/
    └── 01-... to 22-... .png
```

Secrets policy: no passwords, app passwords, SNMP values, tokens or real alert address in this repo. Screenshots are blurred or cropped where needed.

**Cleanup after the lab**

- Re-enable Smart App Control.
- Stop the iperf3 server on R1 (optional).
- Delete the throwaway app password in Google.

---

<div align="center">

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:04302b,50:0f7a5c,100:7ac143&height=120&section=footer)

</div>
