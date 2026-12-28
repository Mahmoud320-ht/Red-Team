# Linux Privilege Escalation

A hands-on collection of Linux privilege escalation techniques, enumeration methods, and practical security assessments.

## Overview

This project documents practical Linux privilege escalation techniques, covering manual enumeration, automated security analysis, privilege misconfigurations, and kernel vulnerability research.

## Techniques & Tools

| Category | Tools / Techniques |
|---|---|
| Manual Enumeration | Linux system and permission analysis |
| Automated Enumeration | LinEnum, Linux Exploit Suggester (LES) |
| Sudo Misconfigurations | Python, GTFOBins |
| Kernel Exploitation | Exploit-DB |
| Credential Analysis | John the Ripper |
| Post-Exploitation | Privileged account creation |

## Methodology

1. **System Enumeration** – Inspect users, groups, permissions, services, and system configurations.
2. **Automated Enumeration** – Use LinEnum and LES to identify potential privilege escalation vectors.
3. **Privilege Analysis** – Investigate sudo permissions and exploitable configurations.
4. **Exploit Research** – Identify and validate relevant vulnerabilities using Exploit-DB.
5. **Privilege Escalation** – Test applicable techniques to obtain elevated privileges.
6. **Post-Exploitation** – Examine privileged account creation and persistence risks.

## Tools Used

- [LinEnum](https://github.com/rebootuser/LinEnum)
- [Linux Exploit Suggester](https://github.com/The-Z-Labs/linux-exploit-suggester)
- [GTFOBins](https://gtfobins.github.io/)
- [Exploit-DB](https://www.exploit-db.com/)
- [John the Ripper](https://www.openwall.com/john/)

## Practical Evidence

Screenshots documenting enumeration results, privilege escalation techniques, exploit research, and root access verification are available in the `Screenshots/` directory.

## Key Learning Outcomes

- Linux privilege and permission analysis.
- Manual and automated enumeration.
- Sudo misconfiguration identification.
- Kernel vulnerability research and exploit validation.
- Understanding local persistence mechanisms.
- Practical Linux post-exploitation techniques.

## Disclaimer

This repository is intended for educational purposes and authorized security testing only. All activities were conducted in controlled lab environments.
