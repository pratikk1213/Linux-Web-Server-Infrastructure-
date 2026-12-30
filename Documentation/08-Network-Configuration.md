# 08 – Network Configuration and Connectivity Verification

## 1. Overview

This phase covers network interface identification, IP address verification, routing configuration, and network connectivity testing on Red Hat Enterprise Linux (RHEL) 9.1.

The network configuration was inspected to ensure that the virtual machine could communicate with its default gateway, access external networks, and resolve domain names successfully.

## 2. Network Interface Identification

The network interfaces and their operational status were inspected using:

```bash
ip -br addr
```

The active network interface was identified as `ens160`.

The interface was assigned the following IPv4 address:

- **Network Interface:** ens160
- **IPv4 Address:** 192.168.91.128
- **Subnet Prefix:** /24
- **Interface Status:** UP

### Screenshot Evidence

![Network Interface Configuration](../Screenshots/02-Network/01-Network-Interface.png)

## 3. Default Gateway and Routing Verification

The system routing table was inspected using:

```bash
ip route
```

The default gateway was identified as `192.168.91.2`.

The routing information confirmed that the virtual machine had a default route configured through the `ens160` network interface.

### Screenshot Evidence

![Default Gateway and Routing Table](../Screenshots/02-Network/02-Default-Gateway.png)

## 4. Gateway Connectivity Testing

Connectivity between the RHEL virtual machine and its default gateway was tested using:

```bash
ping -c 4 192.168.91.2
```

The test completed successfully, confirming communication between the virtual machine and its configured gateway.

## 5. Internet Connectivity Testing

External network connectivity was verified using Google's public DNS IP address:

```bash
ping -c 4 8.8.8.8
```

The test returned four successful replies with zero packet loss, confirming external IP connectivity.

## 6. DNS Resolution Verification

Domain name resolution was checked using:

```bash
getent hosts google.com
```

The command successfully resolved the domain name and returned corresponding IPv6 addresses.

This confirmed that DNS resolution was functioning correctly.

### Screenshot Evidence

![DNS Resolution Verification](../Screenshots/02-Network/05-DNS-Resolution.png)

## 7. Network Verification Summary

The network configuration and connectivity checks were completed successfully.

- Active network interface identified as `ens160`.
- IPv4 address verified as `192.168.91.128/24`.
- Default gateway identified as `192.168.91.2`.
- Gateway connectivity verified successfully.
- External IP connectivity verified with zero packet loss.
- DNS resolution verified successfully.

## 8. Conclusion

The RHEL 9.1 virtual machine has a functional network configuration with successful gateway communication, external network connectivity, and DNS resolution.

The network environment is ready for the next phase of the project: Apache HTTP Server installation and configuration.

## 9. Screenshot Evidence

The following screenshots provide practical evidence of the network configuration and connectivity verification performed on the RHEL 9.1 virtual machine.

### 9.1 Network Interface and IP Address Verification

![Network Interface Configuration](../Screenshots/02-Network/01-Network-Interface.png)

### 9.2 Default Gateway and Routing Table

![Default Gateway Verification](../Screenshots/02-Network/02-Default-Gateway.png)

### 9.3 Gateway Connectivity Verification

![Gateway Connectivity Test](../Screenshots/02-Network/03-Gateway-Connectivity.png)

### 9.4 Internet Connectivity Verification

![Internet Connectivity Test](../Screenshots/02-Network/04-Internet-Connectivity.png)

### 9.5 DNS Resolution Verification

![DNS Resolution Test](../Screenshots/02-Network/05-DNS-Resolution.png)
