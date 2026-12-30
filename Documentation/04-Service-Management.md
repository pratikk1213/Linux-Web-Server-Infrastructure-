# 04 – Apache Service Management

## Overview

This section covers Apache HTTP Server service management on Red Hat Enterprise Linux (RHEL 9.1) using the `systemctl` command.

## Service Management

Apache HTTP Server was managed using systemd to perform essential service operations, including starting, stopping, restarting, and checking service status.

### 1. Start Apache Service

```bash
sudo systemctl start httpd
```

### 2. Check Apache Service Status

```bash
sudo systemctl status httpd
```

Verified that the Apache service was active and running successfully.

![Apache HTTP Server Service Status](../Screenshots/Service-Management/apache-service-status.png)

### 3. Restart Apache Service

```bash
sudo systemctl restart httpd
```

Restarted the Apache service to verify successful service initialization.

![Apache Service Restart](../Screenshots/Service-Management/apache-service-restart.png)

### 4. Enable Apache at Boot

```bash
sudo systemctl enable httpd
```

Configured Apache to start automatically whenever the RHEL system boots.

Verify the configuration:

```bash
sudo systemctl is-enabled httpd
```

![Apache Automatic Startup Configuration](../Screenshots/Service-Management/apache-service-enabled.png)

## Conclusion

Successfully performed Apache HTTP Server service management using systemd on RHEL 9.1. Verified service status, restart functionality, and automatic startup configuration.
