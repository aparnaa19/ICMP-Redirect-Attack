# ICMP Redirect Attack and Man-in-the-Middle Lab

How a single forged ICMP packet can change the route a machine uses. I spoofed an ICMP redirect so a victim started sending its traffic through a malicious router, then used that router to rewrite the victim's messages in transit.

The full write-up with screenshots is in [report.pdf](report.pdf).

## Lab setup

Docker containers on a SEED Ubuntu 20.04 VM, with privileged mode on for the containers:

| Container | IP |
|---|---|
| Victim | 10.9.0.5 |
| Attacker | 10.9.0.105 |
| Legitimate router | 10.9.0.11 |
| Malicious router | 10.9.0.111 |
| Hosts on the other network | 192.168.60.5, 192.168.60.6 |

The victim's kernel protection against ICMP redirects was turned off for the lab.

## Task 1: Redirecting the victim

- `ip route` on the victim showed traffic for 192.168.60.0/24 going through the real router (10.9.0.11), which `traceroute` confirmed
- From the attacker, a Scapy script sent an ICMP redirect that pretended to come from 10.9.0.11 and told the victim to use 10.9.0.111 instead
- After flushing the route cache and pinging again, `traceroute` showed the victim's traffic now going through the malicious router

**What the victim refused to accept**

| Experiment | Result |
|---|---|
| Redirect to a gateway outside the local network (8.8.8.8) | Ignored. The route cache didn't change. |
| Redirect to a local IP that doesn't exist (10.9.0.200) | Ignored. Nothing in `ip route show cache`. |
| Turning on `send_redirects` on the malicious router | The attack no longer took effect |

Redirects are only meant to point to another router on the same network, so the kernel drops anything that points elsewhere. I also documented what each `send_redirects` setting (`all`, `default`, `eth0`) controls.

## Task 2: Man-in-the-middle

- Started a Netcat server on 192.168.60.5 (`nc -lp 9090`) and connected to it from the victim
- On the malicious router, a Scapy script caught the victim's TCP packets, replaced my name "APARNA" with "AAAAAA" (same length, so the TCP stream stays valid), and forwarded everything else unchanged
- The victim typed `hi APARNA`, and the server received `hi AAAAAA`
- Only the victim-to-destination direction needs intercepting, since the goal is to change what the victim sends
- I compared filtering the intercepted packets by IP address and by MAC address, and used the MAC filter in the final script

## What I took away from it

- ICMP redirects are trusted with very little proof, which is why most systems now ignore them by default
- Once traffic goes through a machine you control, plain-text protocols can be changed silently
- Defences: turn off accepting ICMP redirects on hosts (`accept_redirects=0`), and use encrypted protocols so intercepted traffic can't be read or altered

## Tools

Scapy (Python), Docker, Netcat, traceroute, `ip route`, Wireshark, SEED Ubuntu 20.04

This was a college assignment for my Master's in Cybersecurity at Illinois Tech. All testing was done in an isolated lab on machines I controlled.
