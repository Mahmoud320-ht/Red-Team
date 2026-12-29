# Linux Persistence Techniques

A hands-on collection of Linux persistence techniques explored in controlled lab environments, focusing on maintaining access and understanding common post-exploitation mechanisms.

## Overview

This project documents practical Linux persistence methods, demonstrating how attackers may maintain access to compromised systems and how defenders can identify and mitigate these mechanisms.

## Techniques Covered

| Technique | Description |
|---|---|
| SSH Key Persistence | Using SSH authorized keys for persistent authentication. |
| Web Shell Persistence | Establishing access through a server-side shell. |
| Cron Job Persistence | Leveraging scheduled tasks for recurring command execution. |

## Methodology

1. **SSH Key Persistence** – Analyze SSH authentication and authorized key configurations.
2. **Web Shell Persistence** – Examine web-based command execution and associated security risks.
3. **Cron Job Persistence** – Investigate scheduled task configurations and recurring execution.
4. **Validation** – Verify persistence behavior in an isolated lab environment.
5. **Detection & Mitigation** – Identify indicators of persistence and review defensive countermeasures.

## Tools & Technologies

- OpenSSH
- Linux Cron / Crontab
- Web Server Environment
- Linux Command Line

## Practical Evidence

Screenshots documenting the implementation and validation of each persistence technique are available in the `Screenshots/` directory.

## Key Learning Outcomes

- Understanding Linux persistence mechanisms.
- SSH authentication and key management.
- Web shell security implications.
- Linux scheduled task analysis.
- Identifying suspicious persistence configurations.
- Understanding defensive detection and mitigation strategies.

## Disclaimer

This repository is intended for educational purposes and authorized security testing only. All practical activities were conducted in controlled lab environments.
