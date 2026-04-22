# Linux Distribution Comparison

**Course:** IFT 250 — Introduction to UNIX Utilities  
**Institution:** Arizona State University  
**Assignment:** Homework 1

---

## Overview

A research comparison of 13 Unix and Linux distributions spanning enterprise servers, cloud platforms, security tools, desktop environments, and commercial Unix variants. Each distribution was researched for its current version, common purpose, and unique characteristics.

---

## Distribution Comparison Table

| Distribution | Type | Current Version | Common Purpose | Key Differentiators |
|---|---|---|---|---|
| **Red Hat Enterprise Linux (RHEL)** | Enterprise Linux | RHEL 10.1 | Mission-critical servers, virtualization, corporate platforms | Long support cycles, strong certification ecosystem, basis for Rocky/Alma Linux |
| **Ubuntu Server** | Enterprise & Cloud Linux | Ubuntu LTS (Jammy) | Web apps, containers, cloud images (AWS/Azure/GCP) | Most widely adopted enterprise Linux, massive package ecosystem |
| **SUSE Linux Enterprise (SLES)** | Enterprise Linux | SLES (Kernel 6.16) | Stable servers, SAP/HANA, compliant infrastructure | Strong SAP integration, YaST admin tool, popular in Europe |
| **Debian** | Community Linux | Debian 13.3.0 | Stable servers, research, base for other distros | Unmatched stability, 59,000+ packages, foundation for Ubuntu |
| **Fedora Workstation** | Developer Desktop | Fedora 43 | Cutting-edge desktop, development, RHEL testing ground | Fastest kernel adoption, developer-focused, upstream RHEL testing |
| **Ubuntu Desktop** | Desktop Linux | Ubuntu 24.04.3 LTS | General desktop, office work, coding | Extremely beginner-friendly, large community support |
| **Linux Mint** | Desktop Linux | Linux Mint 22.3 | Windows-style desktop, media, light office tasks | Cinnamon desktop mimics Windows UI, based on Ubuntu LTS |
| **Zorin OS** | Desktop Linux | Zorin OS 18 | Windows migration, education labs | Most Windows-like Linux distro, focused on UI familiarity |
| **Kali Linux** | Security Linux | Kali Linux 2025.4 | Penetration testing, forensics, security labs | 600+ preinstalled security tools, industry standard for ethical hacking |
| **macOS** | Commercial Unix (Apple/BSD) | macOS Tahoe | Daily desktop, creative work, software development | Certified Unix, tight hardware/software integration |
| **IBM AIX** | Commercial Unix | AIX 7.3 | High-reliability databases, banking, transaction systems | Runs on IBM Power hardware, extreme reliability |
| **Oracle Solaris** | Commercial Unix | Oracle Solaris 11.4 | Legacy workloads, logical volume management | ZFS filesystem, Solaris Zones lightweight virtualization |
| **BSD Variants** | Unix-like | FreeBSD/OpenBSD/NetBSD | Network appliances, firewalls, secure servers | Strong logical volume management, long-lived enterprise use |

---

## Security-Focused Distributions — Deeper Look

### Kali Linux
The industry standard for penetration testing and ethical hacking. Comes preloaded with hundreds of security tools including Nmap, Metasploit, Wireshark, Burp Suite, and Aircrack-ng. Used by security students and professionals worldwide.

**Personal Note:** I run Kali Linux on my Raspberry Pi 4B as a portable penetration testing platform for home lab experimentation.

### OpenBSD (BSD Variant)
Known in the security community for its proactive security stance — the OpenBSD team performs extensive code audits and has a long history of shipping secure-by-default configurations.

---

## Key Takeaways

- **For enterprise servers:** RHEL and Ubuntu Server dominate the market
- **For cybersecurity:** Kali Linux is the standard; Ubuntu is the common base environment
- **For cloud:** Ubuntu leads on AWS, Azure, and GCP
- **For Windows migration:** Linux Mint and Zorin OS provide the most familiar experience
- **For maximum stability:** Debian's conservative release cycle is unmatched

---

## References

- Red Hat: https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux
- Ubuntu: https://ubuntu.com
- Kali Linux: https://www.kali.org
- Debian: https://www.debian.org
- Fedora: https://www.fedoraproject.org
- IBM AIX: https://www.ibm.com/products/aix
- Oracle Solaris: https://www.oracle.com/solaris/solaris11/

---

[← Back to Portfolio](README.md)
