# Network Traffic Analysis with Traceroute and Wireshark

## Overview

This project documents a hands-on analysis of the `traceroute` mechanism using packet captures in Wireshark. It examines how ICMP is used to reveal the path packets take across the network, how the TTL (Time to Live) field drives that mechanism, and how each of these elements can be identified directly in captured traffic.

The analysis was performed using `tracert -4 people.csail.mit.edu` on Windows, with simultaneous packet capture in Wireshark.

## What This Demonstrates

- Reading and interpreting `traceroute` output (hop numbers, round-trip times, hostnames/IP addresses, timeouts)
- Filtering and analyzing ICMP traffic in Wireshark
- Understanding how TTL is used to enumerate routers along a network path
- Correlating command-line tool output with the underlying raw packets

## Key Findings

### How traceroute works

Traceroute sends a sequence of packets with incrementing TTL values (1, 2, 3, ...). Each router along the path decrements the TTL by 1; when a packet's TTL reaches 0, that router discards it and returns an ICMP "Time Exceeded" message. By sending packets with TTL = 1, 2, 3, ..., traceroute forces each router on the path to reveal itself one hop at a time.

### ICMP packet types observed

| Type | Name | Role |
|---|---|---|
| 8 | Echo Request | Sent by the client for each hop, with increasing TTL |
| 11 | Time Exceeded | Sent by an intermediate router when a packet's TTL reaches 0 |
| 0 | Echo Reply | Sent by the destination once a packet reaches it with sufficient TTL |

### Wireshark filter used

```
icmp
```
This isolates traceroute-related traffic from all other captured packets (e.g. reducing 4742 total packets down to 114 relevant ICMP packets in this capture).

More specific filters used during analysis:
```
icmp.type == 8   # Echo Request
icmp.type == 11  # Time Exceeded
icmp.type == 0   # Echo Reply
```

### Role of the TTL field

TTL limits how many routers (hops) a packet may traverse before being discarded. Each router decrements the TTL by 1; when it reaches 0, the packet is dropped and an ICMP error is returned to the sender. This mechanism, originally designed to prevent packets from circulating the network indefinitely, is what traceroute exploits to make otherwise invisible routers visible.

### Correlating traceroute output with Wireshark

| traceroute output | Where to find it in Wireshark |
|---|---|
| Hop number | Not shown directly — inferred from the TTL value in the IPv4 header of the sent Echo Request |
| Router IP address | Directly visible in the "Source" column of ICMP Type 11 packets, or under Internet Protocol → Source |
| Round-trip time (RTT) | Not shown directly — calculated from the timestamp difference between an Echo Request and its corresponding ICMP reply |

## Files

- `tracert-output.png` — command-line output of `tracert -4 people.csail.mit.edu`
- `wireshark-capture.png` — Wireshark capture showing ICMP Echo Request / Time Exceeded / Echo Reply packets

## Technologies

- ICMP
- Wireshark (packet capture and filtering)
- Windows `tracert` / Linux `traceroute`
- TCP/IP fundamentals (TTL, routing)

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.