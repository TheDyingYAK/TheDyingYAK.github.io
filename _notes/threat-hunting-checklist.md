---
title: Threat Hunting Checklist
date: 2025-12-19
kind: checklist
lede: Events worth collecting if you actually want to hunt, not just alert.
---

A working list of telemetry for threat hunting. Heavily based on Binary Defense's Threat Hunter's Checklist.

### Endpoint events

- [ ] Process start and stop events
- [ ] Command-line arguments supplied to the process
- [ ] Process hierarchy (parent of each process)
- [ ] Details of modules (DLLs) loaded by the process
- [ ] File hashes (including import hashes) of every executable run and every module loaded
- [ ] Digital signatures (or lack thereof) and version metadata for each program
- [ ] Files written by the process
- [ ] Selected registry keys and values created and written by processes
- [ ] DNS lookups and network communication by processes
- [ ] Security events including logon, logoff, and identification of remote hosts
- [ ] Web browser history

### Network events

- [ ] Netflow data (metadata about connections, not the content)
- [ ] Identification of network protocols detected
- [ ] Extraction of executable files sent across the network

### Server log events

- [ ] DNS log of queries and responses (all types, including TXT records)
- [ ] HTTP proxy records of requests and metadata about responses
- [ ] Firewall logs (allowed and blocked connections)
- [ ] DHCP logs
- [ ] Domain Controller authentication logs
- [ ] Email server logs, including metadata for messages sent and received

### Source

[Binary Defense Threat Hunter's Checklist (PDF)](https://binarydefense.nyc3.digitaloceanspaces.com/docs/ThreatHuntersCheckList_BinaryDefense.pdf)
