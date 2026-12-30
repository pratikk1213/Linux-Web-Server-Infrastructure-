# 02 – Apache HTTP Server Installation

## 1. Overview

This phase covers the installation and verification of Apache HTTP Server on Red Hat Enterprise Linux (RHEL) 9.1.

Apache HTTP Server, commonly managed through the `httpd` service on RHEL, is used to host and deliver web content over HTTP.

## 2. Apache HTTP Server Installation

Apache HTTP Server was installed using the DNF package manager.

```bash
sudo dnf install httpd -y
```

The package manager downloaded and installed Apache HTTP Server along with its required dependencies.

### Screenshot Evidence

![Apache HTTP Server Installation](../Screenshots/03-Apache-Installation/01-Apache-Installation.png)

## 3. Apache Package Verification

The installed Apache package was verified using:

```bash
rpm -q httpd
```

This command confirms whether the Apache HTTP Server package is installed on the system and displays its installed package version.

### Screenshot Evidence

![Apache Package Verification](../Screenshots/03-Apache-Installation/02-Apache-Package.png)

## 4. Apache Version Verification

The Apache HTTP Server version was checked using:

```bash
httpd -v
```

This command displays the installed Apache HTTP Server software version and build information.

### Screenshot Evidence

![Apache Version Verification](../Screenshots/03-Apache-Installation/03-Apache-Version.png)

## 5. Initial Apache Service Status

The Apache service status was inspected using:

```bash
systemctl status httpd
```

This command displays the current state of the Apache HTTP Server service and provides information about its systemd service configuration.

### Screenshot Evidence

![Apache Initial Service Status](../Screenshots/03-Apache-Installation/04-Apache-Service-Initial-Status.png)

## 6. Conclusion

Apache HTTP Server was successfully installed and its package, software version, and service status were verified on the RHEL 9.1 virtual machine.

The system is ready for the next phase, which involves Apache service management using systemd.
