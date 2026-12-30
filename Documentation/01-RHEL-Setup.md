# 01 – RHEL 9.1 Environment Setup

## 1. Overview

This phase covers the installation and initial environment verification of Red Hat Enterprise Linux (RHEL) 9.1 using VMware Workstation.

RHEL is used as the operating system platform for deploying and managing the Apache HTTP Web Server.

The system environment was verified before proceeding with the web server installation and configuration.

## 2. Environment Specifications

| Component | Details |
|---|---|
| Operating System | Red Hat Enterprise Linux 9.1 |
| Virtualization Platform | VMware Workstation |
| System Architecture | x86_64 |
| Web Server | Apache HTTP Server (httpd) |
| Service Manager | systemd |
| Firewall | firewalld |
| Web Protocol | HTTP |

## 3. Operating System Verification

The installed operating system version was verified using:

```bash
cat /etc/redhat-release
```

This command displays the installed Red Hat Enterprise Linux distribution and release version.

### Screenshot Evidence

![RHEL Version Verification](../Screenshots/01-Environment/01-RHEL-Version.png)

## 4. Kernel and Architecture Verification

The running Linux kernel version was checked using:

```bash
uname -r
```

The system architecture was verified using:

```bash
uname -m
```

These commands help identify the running kernel version and the system's processor architecture.

### Screenshot Evidence

![Kernel and Architecture Verification](../Screenshots/01-Environment/02-Kernel-Version.png)

## 5. Virtual Machine Verification

The RHEL 9.1 virtual machine was started and verified through VMware Workstation.

This confirmed that the virtual machine was operational and ready for Linux administration tasks.

### Screenshot Evidence

![RHEL Virtual Machine](../Screenshots/01-Environment/03-RHEL-VM.png)

## 6. Network Interface Verification

The network interfaces and assigned IP addresses were inspected using:

```bash
ip addr
```

This command displays network interface information, interface states, and assigned IP addresses.

The active network interface and its IPv4 configuration were identified for subsequent connectivity and web server testing.

### Screenshot Evidence

![Network Interface and IP Configuration](../Screenshots/01-Environment/04-IP-Address.png)

## 7. Verification Summary

The initial environment verification was completed.

- RHEL 9.1 operating system verified.
- Linux kernel version checked.
- System architecture identified.
- VMware virtual machine verified.
- Network interface configuration inspected.

## 8. Conclusion

The RHEL 9.1 virtual environment was prepared and verified successfully for the Apache Web Server Deployment project.

The environment provides the foundation for the subsequent network configuration, Apache installation, service management, firewall configuration, and web server testing phases.
