# Test commands used in this lab

## Data link check

R1:
```
ping 10.10.10.2 count 3
```

SW1:
```
ping 10.10.10.1 count 5
show bridge
```

## SNMP listening check (no secrets shown)

On each VM, in operational mode:
```
ss -lun | grep 161
```
Expected: R1 shows 192.168.233.11:161, SW1 shows 192.168.233.12:161.

## Failure test (R1)

```
configure
set interfaces ethernet eth1 disable
commit
exit
show interfaces
```

Restore:
```
configure
delete interfaces ethernet eth1 disable
commit
save
exit
show interfaces
```

Note: run `save` only after restoring. In this lab `save` was run while eth1 was disabled by mistake, then the saved config was checked and found clean.

## Saved config check

```
show configuration commands | grep eth1
```

## iperf3

R1:
```
iperf3 -s -D
```
SW1:
```
iperf3 -c 10.10.10.1 -t 180
```
Result: about 930 Mbit/s, 0 retransmits.
