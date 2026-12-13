<div align="center">

![PRTG NOC Monitoring Lab](https://capsule-render.vercel.app/api?type=waving&color=0:04302b,50:0f7a5c,100:7ac143&height=270&section=header&text=PRTG%20NOC%20Monitoring%20Lab&fontSize=54&fontColor=ffffff&fontAlignY=40&desc=VyOS%20%7C%20SNMPv2c%20%7C%20Email%20Alerts%20%7C%20Link-Failure%20Test&descSize=20&descAlignY=62&animation=fadeIn)

![PRTG](https://img.shields.io/badge/PRTG-26.4.126.1836-0f7a5c?style=for-the-badge&labelColor=2b2b2b) ![VMware](https://img.shields.io/badge/VMWARE-WORKSTATION_PRO_17.6.4-607078?style=for-the-badge&logo=vmware&logoColor=white&labelColor=2b2b2b) ![VyOS](https://img.shields.io/badge/VYOS-2026.12.07_ROLLING-04302b?style=for-the-badge&labelColor=2b2b2b) ![SNMP](https://img.shields.io/badge/SNMP-V2C_READ--ONLY-2e7d32?style=for-the-badge&labelColor=2b2b2b)

![Alerts](https://img.shields.io/badge/ALERTS-GMAIL_SMTP_RELAY-c62828?style=for-the-badge&logo=gmail&logoColor=white&labelColor=2b2b2b) ![Test](https://img.shields.io/badge/TEST-LINK_FAILURE_%2B_RECOVERY-e65100?style=for-the-badge&labelColor=2b2b2b) ![iperf3](https://img.shields.io/badge/IPERF3-ABOUT_930_MBIT%2FS-1565c0?style=for-the-badge&labelColor=2b2b2b) ![Evidence](https://img.shields.io/badge/EVIDENCE-SCREENSHOTS_%2B_LOGS_%2B_EMAILS-6a1b9a?style=for-the-badge&labelColor=2b2b2b)

</div>

**A two-VM VyOS lab watched by PRTG, built from nothing and tested with a real link failure.** Each result points to a figure, a config line or an email. What I could not prove is listed openly in sections 08 and 10.

| Devices watched | Sensors kept per device | Emails in the failure test | Data link speed |
|:---:|:---:|:---:|:---:|
| 2 (R1 and SW1) | 7 | 1 Down + 1 recovery | about 930 Mbit/s, 0 retransmits |

<div align="center">

<a href="#sec-01">01 Design</a> · <a href="#sec-02">02 Data link</a> · <a href="#sec-03">03 SNMP</a> · <a href="#sec-04">04 PRTG</a> · <a href="#sec-05">05 Email</a> · <a href="#sec-06">06 Failure test</a> · <a href="#sec-07">07 iperf3</a><br>
<a href="#sec-08">08 Evidence ledger</a> · <a href="#sec-09">09 Troubleshooting</a> · <a href="#sec-10">10 Honest limits</a> · <a href="#sec-11">11 Files</a> · <a href="#sec-12">12 Re-run</a> · <a href="#sec-13">13 Skills</a>

</div>

---

<a id="sec-01"></a>

## 01 · 🧭 Network design

![NETWORK DESIGN](https://img.shields.io/badge/NETWORK_DESIGN-0f7a5c?style=for-the-badge)

Two VyOS virtual machines run on VMware Workstation. **R1** is the router. **SW1** is a switch-style device with a bridge. PRTG runs on the Windows laptop and watches both over a management link.

There are two links. The **management link** is for SSH and SNMP. The **data link** carries test traffic and is the one I break on purpose.

```text
                 PRTG on the Windows laptop (Local Probe)
                 VMnet8 adapter 192.168.233.1
                              |
 =============================+============================== MGMT-NAT
          |                                       |            192.168.233.0/24
          |                                       |            VMware NAT, gateway .2
   eth0 192.168.233.11                     eth0 192.168.233.12
   +--------------+                        +--------------+
   |      R1      |                        |     SW1      |
   |  VyOS router |                        |  VyOS bridge |
   +--------------+                        +--------------+
   eth1 10.10.10.1/30                      br0  10.10.10.2/30
          |                                (member: eth1)
          |                                       |
          +----------- LAN-R1-SW1 ----------------+
                   DATA link (VMware LAN Segment)
```

| Device | Interface / adapter | Address | Gateway | Role |
|---|---|---|---|---|
| Windows laptop | VMnet8 adapter | 192.168.233.1/24 | - | PRTG Local Probe, SSH client |
| R1 | eth0, VMware NAT (VMnet8) | 192.168.233.11/24 | 192.168.233.2 | `MGMT-NAT`: SSH and SNMP |
| R1 | eth1, LAN Segment `LAN-R1-SW1` | 10.10.10.1/30 | - | `DATA-LINK-TO-SW1` |
| SW1 | eth0, VMware NAT (VMnet8) | 192.168.233.12/24 | 192.168.233.2 | `MGMT-NAT`: SSH and SNMP |
| SW1 | br0 (eth1 is the only member) | 10.10.10.2/30 | - | `DATA-BRIDGE-TO-R1` |

Both VMs run VyOS 2026.12.07-0017-rolling, installed to disk (2 GB RAM, 1 vCPU, 20 GB disk, Debian 12.x 64-bit guest type). They are stored in `C:\VMs\VyOS-R1` and `C:\VMs\VyOS-SW1`, not in OneDrive. NAT is a VMware network type, not a VyOS setting.

**Limit:** `br0` has one member, so this is bridge configuration practice, not multi-port switching.

<p align="center">
  <img src="images/01-vmware-nat-dhcp-settings.png" alt="VMware DHCP settings for the NAT network VMnet8">
  <br>
  <em>Figure 01 - VMware DHCP settings for the NAT network (VMnet8), which carries the management subnet 192.168.233.0/24.</em>
</p>

<p align="center">
  <img src="images/02-r1-adapter2-lan-segment.png" alt="R1 network adapter 2 attached to the LAN Segment">
  <br>
  <em>Figure 02 - R1 network adapter 2 is attached to the LAN Segment LAN-R1-SW1. This is the data link.</em>
</p>

<p align="center">
  <img src="images/03-r1-config-after-reboot.png" alt="R1 console after a reboot">
  <br>
  <em>Figure 03 - R1 after a reboot: the saved config is still there.</em>
</p>

---

<a id="sec-02"></a>

## 02 · 🔌 Data link and reachability

![DATA LINK](https://img.shields.io/badge/DATA_LINK_CHECKS-1565c0?style=for-the-badge)

Before adding PRTG, I checked the data link by hand. SW1 shows `eth1` inside `br0`. R1 pings SW1 on 10.10.10.2 and gets 3 of 3 replies.

<p align="center">
  <img src="images/04-sw1-bridge-data-link.png" alt="SW1 show bridge output">
  <br>
  <em>Figure 04 - SW1 side of the data link: <code>show bridge</code> lists eth1 as the member of br0.</em>
</p>

<p align="center">
  <img src="images/05-r1-data-link-ping.png" alt="R1 ping to SW1 on the data link">
  <br>
  <em>Figure 05 - R1 pings SW1 (10.10.10.2): 3 of 3 replies.</em>
</p>

---

<a id="sec-03"></a>

## 03 · 📡 SNMP setup

![SNMP SETUP](https://img.shields.io/badge/SNMP_SETUP-2e7d32?style=for-the-badge)

SNMPv2c is **read-only**. It only accepts requests from the management network and only listens on each device's management address. The secret value is kept in PRTG (group `VyOS-Lab` credentials). It is **not** in this repo. The configs use `<REDACTED>`.

| Setting | R1 | SW1 |
|---|---|---|
| Version and access | SNMPv2c, read-only | SNMPv2c, read-only |
| Allowed network | 192.168.233.0/24 | 192.168.233.0/24 |
| Listen address | 192.168.233.11 | 192.168.233.12 |
| Location text | Lab-Johannesburg | Lab-Johannesburg |

```text
set service snmp community <REDACTED> authorization ro
set service snmp community <REDACTED> network 192.168.233.0/24
set service snmp listen-address 192.168.233.11
set service snmp location Lab-Johannesburg
```

SNMPv2c sends its secret in clear text. That is fine for a closed lab, but not for production. **SNMPv3 is the next step.**

<p align="center">
  <img src="images/06-sw1-snmp-listening.png" alt="SW1 ss output showing SNMP port 161">
  <br>
  <em>Figure 06 - SW1 listens for SNMP on 192.168.233.12:161 (ss output, no secret shown).</em>
</p>

<p align="center">
  <img src="images/07-r1-snmp-listening.png" alt="R1 ss output showing SNMP port 161">
  <br>
  <em>Figure 07 - R1 listens for SNMP on 192.168.233.11:161 (ss output, no secret shown).</em>
</p>

---

<a id="sec-04"></a>

## 04 · 🖥️ PRTG design

![PRTG DESIGN](https://img.shields.io/badge/PRTG_DESIGN-00838f?style=for-the-badge)

PRTG Network Monitor 26.4.126.1836 runs at `http://127.0.0.1` with the Local Probe, on the free tier (100 sensors). Group `VyOS-Lab` sits under the Local Probe and holds the devices R1 and SW1.

Auto-discovery created **42 sensors on R1**, with false alarms (a Swap sensor down and a Disk Free sensor for `/etc/frr/frr.conf`). I pruned them and kept **7 sensors per device**:

| # | Sensor | Why I kept it |
|:---:|---|---|
| 1 | Ping v2 | Is the device reachable on the management link? |
| 2 | (002) MGMT-NAT Traffic | Traffic and link state of eth0 |
| 3 | (003) eth1 Traffic | Traffic and link state of the data link |
| 4 | SNMP CPU Usage | CPU |
| 5 | SNMP Memory v2 | Memory |
| 6 | SNMP Uptime v2 | Reboot detection |
| 7 | SNMP Linux Load Average | Load |

**Traffic sensor change.** On (002) and (003), on both devices, I changed *Connection Status Handling* from "Ignore all disconnected states (default)" to "Show down status for all disconnected states". I did not test the default behaviour.

**State triggers.**

| Level | Rule |
|---|---|
| Root (default) | Down for 600 s, send email |
| Group `VyOS-Lab` | Down for 60 s, send email |
| Group `VyOS-Lab` | Down for 300 s, no notification |
| Group `VyOS-Lab` | No longer Down, send email |

The group is set to "Only use the notification triggers defined above". I saved this on 11 Dec at 16:47, before the failure test.

<p align="center">
  <img src="images/08-prtg-clean-baseline-tree.png" alt="PRTG tree after pruning">
  <br>
  <em>Figure 08 - The PRTG tree after pruning: group VyOS-Lab with devices R1 and SW1 (11 Dec, 11:24).</em>
</p>

<p align="center">
  <img src="images/09-prtg-group-trigger-rules.png" alt="PRTG group state trigger rules">
  <br>
  <em>Figure 09 - State triggers saved on group VyOS-Lab before the test (11 Dec, 16:47).</em>
</p>

---

<a id="sec-05"></a>

## 05 · 📧 Email alerts

![EMAIL ALERTS](https://img.shields.io/badge/EMAIL_ALERTS-e65100?style=for-the-badge)

PRTG direct delivery failed with **"Can not connect to MX servers"**. Ports 25 and 587 and DNS worked from the laptop, so the cause is **not explained**. I switched to an SMTP relay.

| Setting | Value |
|---|---|
| Server | smtp.gmail.com |
| Port | 587 |
| Authentication | Standard, with a Gmail app password (needs 2-Step Verification) |
| App password | `<REDACTED>` |
| Alert address | A throwaway Gmail, blurred in screenshots |

```mermaid
flowchart LR
    DEV["R1 and SW1<br/>Ping + SNMPv2c"] --> PRTG["PRTG Local Probe<br/>7 sensors per device"]
    PRTG --> TRIG{"Group VyOS-Lab<br/>state triggers"}
    TRIG -->|"Down for 60 s"| RELAY["SMTP relay<br/>smtp.gmail.com:587"]
    TRIG -->|"No longer Down"| RELAY
    RELAY --> MAIL["Alert inbox<br/>Down and recovery emails"]
```

The first app password was exposed by mistake. I deleted it and made a new one. The throwaway app password will be deleted in Google after the lab.

<p align="center">
  <img src="images/10-email-mx-error-before.png" alt="PRTG log showing the MX servers error">
  <br>
  <em>Figure 10 - Before: direct delivery fails with "Can not connect to MX servers". Address and DNS server are blurred.</em>
</p>

<p align="center">
  <img src="images/11-email-relay-ok-after.png" alt="PRTG log showing Status sending Email OK">
  <br>
  <em>Figure 11 - After: the relay works and the log says "Status sending Email: OK" at 23:10:01.</em>
</p>

<p align="center">
  <img src="images/12-gmail-test-email.png" alt="Test email received in Gmail">
  <br>
  <em>Figure 12 - The test email arrives in Gmail (address blurred).</em>
</p>

---

<a id="sec-06"></a>

## 06 · 🔥 Controlled failure test

![FAILURE TEST](https://img.shields.io/badge/CONTROLLED_FAILURE_TEST-c62828?style=for-the-badge)

**Question:** if the data link goes down but both devices stay up, will PRTG show it and send an email?

**Test (12 Dec):** disable `eth1` on R1, watch PRTG, restore it, watch PRTG again.

```mermaid
sequenceDiagram
    participant R1 as R1 eth1
    participant P as PRTG
    participant M as Gmail inbox
    R1->>P: eth1 disabled, sensor red (seen at 09:02)
    P->>M: Down email (09:04)
    R1->>P: eth1 restored (about 09:12)
    P->>M: Recovery email (09:13)
```

| Time (12 Dec) | What happened | Figure |
|---|---|---|
| Before 09:02 | R1 `eth1` disabled (exact time not recorded) | 13 |
| 09:02 | R1 (003) eth1 Traffic is red, "interface disconnected". Both Ping v2 sensors are green | 14, 15 |
| 09:04 | Down email received | 16 |
| about 09:12 | `eth1` restored. R1 pings SW1 3 of 3 and `eth1` shows u/u | 17 |
| 09:13 | Recovery email received | 18 |
| 09:19 | All sensors green with traffic values again | 19 |
| Afterwards | Gmail search shows exactly 2 emails | 20 |

**Why the pings stayed green:** the Ping v2 sensors test the management address on `eth0`. They cannot see a fault on `eth1`. The traffic sensor on `eth1` can.

<p align="center">
  <img src="images/13-r1-eth1-disable-console.png" alt="R1 console disabling eth1">
  <br>
  <em>Figure 13 - R1 console: eth1 disabled, committed, saved, then <code>show interfaces</code> shows A/D (admin down).</em>
</p>

<p align="center">
  <img src="images/14-prtg-eth1-red-pings-green.png" alt="PRTG tree with eth1 red and pings green">
  <br>
  <em>Figure 14 - PRTG at 09:02: R1 (003) eth1 Traffic is red, both Ping v2 sensors are green.</em>
</p>

<p align="center">
  <img src="images/15-prtg-alarms-probe-health.png" alt="PRTG alarms page">
  <br>
  <em>Figure 15 - The Alarms page. The Probe Health "950 %" delay is a false alarm from my laptop's own load.</em>
</p>

<p align="center">
  <img src="images/16-down-email-0904.png" alt="Down email received at 09:04">
  <br>
  <em>Figure 16 - The Down email at 09:04 (address blurred).</em>
</p>

<p align="center">
  <img src="images/17-r1-eth1-restored-ping.png" alt="R1 ping and interfaces after restore">
  <br>
  <em>Figure 17 - After the restore: R1 pings 3 of 3 and eth1 shows u/u.</em>
</p>

<p align="center">
  <img src="images/18-recovery-email-0913.png" alt="Recovery email received at 09:13">
  <br>
  <em>Figure 18 - The recovery email at 09:13 (address blurred).</em>
</p>

<p align="center">
  <img src="images/19-prtg-all-green-after-restore.png" alt="PRTG tree all green after restore">
  <br>
  <em>Figure 19 - PRTG at 09:19: all sensors green with traffic values again.</em>
</p>

<p align="center">
  <img src="images/20-gmail-search-two-emails.png" alt="Gmail search showing two emails">
  <br>
  <em>Figure 20 - Gmail search for eth1 on 12 Dec returns exactly 2 emails: Down at 09:04 and Down ended at 09:13.</em>
</p>

### Saved config check

I ran `save` once while `eth1` was still disabled, by mistake. Later I restored the link. The check below was run on R1 on 12 Dec at 22:13, after the restore. It shows that the saved config has **no `disable` line today**. It does not show what the file held between the mistaken save and now.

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

The second command prints only 6 lines after the match, so it stops at `sg`.

---

<a id="sec-07"></a>

## 07 · 🚀 Throughput test

![THROUGHPUT](https://img.shields.io/badge/THROUGHPUT_IPERF3-1565c0?style=for-the-badge)

An iperf3 server runs on R1 and the client runs on SW1, over the data link. The result was about **930 Mbit/s with 0 retransmits** in a 180 s run. Both VMs share one laptop, so this measures the virtual link, not real hardware.

```bash
# R1
iperf3 -s -D

# SW1
iperf3 -c 10.10.10.1 -t 180
```

<p align="center">
  <img src="images/21-iperf3-client-930mbit.png" alt="iperf3 client output on SW1">
  <br>
  <em>Figure 21 - iperf3 client on SW1 sending to R1 (10.10.10.1) for 180 s.</em>
</p>

<p align="center">
  <img src="images/22-r1-iperf3-server-start.png" alt="R1 interfaces and iperf3 server start">
  <br>
  <em>Figure 22 - R1 interfaces (eth1 u/u) and the iperf3 server started with <code>iperf3 -s -D</code>.</em>
</p>

---

<a id="sec-08"></a>

## 08 · 🧾 Evidence ledger

![EVIDENCE LEDGER](https://img.shields.io/badge/EVIDENCE_LEDGER-6a1b9a?style=for-the-badge)

One line per claim: what shows it, and how far it goes.

| Claim | Evidence | Status |
|---|---|---|
| R1 keeps its config after a reboot | Figure 03 (SW1 evidence kept locally) | ✅ Shown for R1 |
| The data link works | Figures 04, 05 | ✅ Shown |
| SNMP listens on the management addresses | Figures 06, 07 | ✅ Shown |
| PRTG reads SNMP end to end | Figure 19 (traffic values) | ✅ Shown |
| Email works through the Gmail relay | Figures 11, 12 | ✅ Shown |
| Direct email delivery failed | Figure 10 | ✅ Shown, cause unexplained |
| A link failure turns the traffic sensor red while pings stay green | Figure 14 | ✅ Shown |
| One Down email and one recovery email | Figures 16, 18, 20 | ✅ Shown |
| The group trigger (60 s) is configured | Figure 09 | 🟡 Setting shown, exact timing not verified |
| Root's 600 s trigger was suppressed | None. The outage was only about 10 minutes | ❌ Not shown |
| SW1 also sees the break | SW1's eth1 sensor stayed green (Figure 14) | ❌ Not shown |
| The saved config has no `disable` line | Config check in section 06 | ✅ Shown for R1 today |
| iperf3 about 930 Mbit/s, 0 retransmits | Figure 21 | ✅ Shown |
| Six SNMP sensors went grey | Cause not determined | ❌ Not explained |

---

<a id="sec-09"></a>

## 09 · 🛠️ Troubleshooting from symptoms

![TROUBLESHOOTING](https://img.shields.io/badge/TROUBLESHOOTING-455a64?style=for-the-badge)

Every row is a real problem from this lab.

| Symptom | Cause | Fix or outcome |
|---|---|---|
| PRTG installer will not run, error 4551 | Smart App Control blocked it | Turned off App & browser control for the install. **Re-enable it after the lab** |
| Old PRTG data after an uninstall | `C:\ProgramData\Paessler` was left behind | Deleted it and checked "File Not Found" |
| Email fails: "Can not connect to MX servers" | Not determined (ports 25 and 587 and DNS worked) | Used the Gmail SMTP relay on 587 with an app password (needs 2-Step Verification) |
| An app password was exposed | A screenshot showed it | Deleted it in Google, made a new one, never uploaded that screenshot |
| 42 sensors on R1, with false alarms (Swap, Disk Free `/etc/frr/frr.conf`) | Auto-discovery added everything | Pruned to 7 sensors per device |
| A disabled interface might not show as Down | Traffic sensors ignore disconnected states by default | Changed to "Show down status for all disconnected states". Default not tested |
| A stray extra SNMP entry on SW1 | A typo | Found on review, removed, verified |
| Six SNMP sensors grey: "No data since 2026/12/11 12:28:51" | Not determined | Paused them. Optional later test: resume them |
| Probe Health shows a "950 %" delay | The laptop's own load | Captioned in Figure 15 |
| `save` run while `eth1` was disabled | My mistake | Checked the saved config, no `disable` line today |
| Down email came about 3 min 20 s after the last good reading, not 10 min | Group trigger is 60 s. My guess: one Warning scan plus the trigger (not verified) | Quote clock times only |
| SW1's own `eth1` sensor stayed green | My guess: VMware keeps the other end up (not proven) | Treated as a limit: detection is one-sided |
| VM console sticks on a `grep` with a pipe | Console behaviour | Use SSH from Windows PowerShell instead |

---

<a id="sec-10"></a>

## 10 · ⚠️ Honest limits

![HONEST LIMITS](https://img.shields.io/badge/HONEST_LIMITS-e65100?style=for-the-badge)

What this lab does **not** show.

| Limit | What I can say |
|---|---|
| Root trigger suppression | Figure 20 does not prove Root's 600 s trigger was suppressed. The outage was only about 10 minutes. I can say: the lab group has its own 60 s trigger, set to ignore inherited ones, and the test gave exactly one Down email and one recovery email |
| Recovery email durations | The recovery email says "Downtime 8 m 59 s" and "Last Up 12 m 28 s". They conflict and I cannot explain it. I quote **clock times only** |
| Down email delay | About 3 min 20 s after the last good reading. The reason is a guess |
| One-sided detection | SW1's own `eth1` sensor stayed green. The reason is a guess |
| Grey sensors | Cause not determined. Paused, not fixed |
| Direct email delivery | Cause not explained. The relay is a workaround |
| Default traffic sensor behaviour | Not tested. I only tested the changed setting |
| SNMPv2c | Clear text. SNMPv3 is the next step |
| Single bridge member | Bridge config practice, not multi-port switching |
| Scale | One laptop, two VMs, one probe, free tier |

---

<a id="sec-11"></a>

## 11 · 📁 Config files

![CONFIG FILES](https://img.shields.io/badge/CONFIG_FILES-455a64?style=for-the-badge)

```text
prtg-vyos-snmp-monitoring-lab/
├── README.md
├── configs/
│   ├── r1-vyos.conf
│   ├── sw1-vyos.conf
│   ├── prtg-settings.md
│   └── test-commands.md
└── images/
    ├── 01-vmware-nat-dhcp-settings.png
    ├── 02-r1-adapter2-lan-segment.png
    ├── 03-r1-config-after-reboot.png
    ├── 04-sw1-bridge-data-link.png
    ├── 05-r1-data-link-ping.png
    ├── 06-sw1-snmp-listening.png
    ├── 07-r1-snmp-listening.png
    ├── 08-prtg-clean-baseline-tree.png
    ├── 09-prtg-group-trigger-rules.png
    ├── 10-email-mx-error-before.png
    ├── 11-email-relay-ok-after.png
    ├── 12-gmail-test-email.png
    ├── 13-r1-eth1-disable-console.png
    ├── 14-prtg-eth1-red-pings-green.png
    ├── 15-prtg-alarms-probe-health.png
    ├── 16-down-email-0904.png
    ├── 17-r1-eth1-restored-ping.png
    ├── 18-recovery-email-0913.png
    ├── 19-prtg-all-green-after-restore.png
    ├── 20-gmail-search-two-emails.png
    ├── 21-iperf3-client-930mbit.png
    └── 22-r1-iperf3-server-start.png
```

`r1-vyos.conf` and `sw1-vyos.conf` hold only the commands this lab used. [`prtg-settings.md`](configs/prtg-settings.md) lists the PRTG settings and [`test-commands.md`](configs/test-commands.md) lists the test commands. No password, app password, SNMP value or token is stored in this repo. Secrets are shown as `<REDACTED>`, and screenshots with addresses are blurred or cropped.

**Cleanup after the lab:** re-enable Smart App Control, stop the iperf3 server on R1 (optional), and delete the throwaway app password in Google.

---

<a id="sec-12"></a>

## 12 · 🧪 Re-run the tests

![RE-RUN](https://img.shields.io/badge/RE--RUN_THE_TESTS-1565c0?style=for-the-badge)

Use SSH from Windows PowerShell. It is more reliable than the VM console for commands with a pipe.

**1. Log in to R1** (Windows PowerShell):

```powershell
ssh vyos@192.168.233.11
```

**2. Data link** (R1 operational mode, then SW1 the same way on 192.168.233.12):

```text
ping 10.10.10.2 count 3
show bridge
```

**3. SNMP listening** (on each VM):

```bash
ss -lun | grep 161
```

**4. Failure test** (R1 configure mode). Run `save` only after the restore:

```text
configure
set interfaces ethernet eth1 disable
commit
exit
show interfaces
```

Then watch PRTG, then restore:

```text
configure
delete interfaces ethernet eth1 disable
commit
save
exit
show interfaces
```

**5. Throughput** (R1, then SW1):

```bash
iperf3 -s -D
iperf3 -c 10.10.10.1 -t 180
```

**6. Check the result:** the PRTG tree goes red then green, and Gmail shows the Down and recovery emails.

---

<a id="sec-13"></a>

## 13 · 🎓 Skills shown

![SKILLS SHOWN](https://img.shields.io/badge/SKILLS_SHOWN-2e7d32?style=for-the-badge)

| Skill | Where it shows |
|---|---|
| Management and data link design, addressing | Sections 01 and 02 |
| SNMPv2c setup and access restriction | Section 03 |
| PRTG sensor design and pruning noisy auto-discovery | Section 04 |
| Alert design: triggers and an SMTP relay | Sections 04 and 05 |
| Controlled failure testing with before, during and after evidence | Section 06 |
| Throughput testing with iperf3 | Section 07 |
| Reporting results honestly | Sections 08 and 10 |
| Troubleshooting from symptoms | Section 09 |
| Keeping secrets out of a repo | Sections 03, 05 and 11 |

---

<div align="center">

![Built and tested by Mlungisi](https://capsule-render.vercel.app/api?type=waving&color=0:04302b,50:0f7a5c,100:7ac143&height=230&section=footer&text=Built%20and%20tested%20by%20Mlungisi&fontSize=36&fontColor=ffffff&fontAlignY=62&desc=Network%20Engineer%20%7C%20Johannesburg%2C%20South%20Africa%20%7C%20PRTG%20%2B%20VyOS%20SNMP%20Monitoring%20Lab&descSize=15&descAlignY=80)

[github.com/mlungisi707](https://github.com/mlungisi707)

</div>
