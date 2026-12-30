# 04 – Apache Service Management

## 1. Overview

This section documents the service management and administration of Apache HTTP Server (`httpd`) on Red Hat Enterprise Linux (RHEL 9.1).

The Apache service was managed using `systemctl`, the systemd service management utility. Various service operations were performed to verify service availability, control its execution, and configure automatic startup during system boot.

## 2. Starting the Apache Service

The Apache HTTP Server was started using the `systemctl start` command.

**Command:**

```bash
sudo systemctl start httpd
```

This command initializes the Apache HTTP Server and starts accepting HTTP requests.

## 3. Verifying Apache Service Status

After starting the service, its operational status was checked using the following command.

**Command:**

```bash
sudo systemctl status httpd
```

The service status was verified to ensure that Apache was running without errors.

**Expected Result:**

```text
Active: active (running)
```

### Screenshot Evidence

![Apache HTTP Server Service Status](../Screenshots/04-Service-Management/02-Service-Status.png)

## 4. Configuring Automatic Service Startup

Apache was configured to start automatically whenever the RHEL operating system boots.

**Command:**

```bash
sudo systemctl enable httpd
```

To verify the automatic startup configuration, the following command was executed.

```bash
sudo systemctl is-enabled httpd
```

**Expected Result:**

```text
enabled
```

This ensures that the Apache service is automatically initialized after system startup.

### Screenshot Evidence

![Apache Automatic Startup Configuration](../Screenshots/04-Service-Management/03-Service-Enable.png)

## 5. Restarting the Apache Service

The Apache service was restarted to verify that it could successfully stop and initialize again.

**Command:**

```bash
sudo systemctl restart httpd
```

The service status was checked again after restarting.

```bash
sudo systemctl status httpd
```

**Expected Result:**

```text
Active: active (running)
```

### Screenshot Evidence

![Apache Service Restart Verification](../Screenshots/04-Service-Management/04-Service-Restart.png)

## 6. Stopping the Apache Service

The Apache service was stopped to verify service control functionality.

**Command:**

```bash
sudo systemctl stop httpd
```

The service status was checked to confirm that Apache had stopped successfully.

```bash
sudo systemctl status httpd
```

**Expected Result:**

```text
Active: inactive (dead)
```

### Screenshot Evidence

![Apache Service Stop Verification](../Screenshots/04-Service-Management/05-Service-Stop.png)

## 7. Final Service Verification

After completing the service management operations, Apache was started again to restore normal web server functionality.

**Commands:**

```bash
sudo systemctl start httpd
sudo systemctl is-active httpd
```

**Expected Result:**

```text
active
```

This final verification confirmed that the Apache HTTP Server was operational.

### Screenshot Evidence

![Apache Final Active Service Verification](../Screenshots/04-Service-Management/06-Service-Active.png)

## 8. Service Management Commands Reference

| Command | Purpose |
|---|---|
| `systemctl start httpd` | Start Apache |
| `systemctl stop httpd` | Stop Apache |
| `systemctl restart httpd` | Restart Apache |
| `systemctl reload httpd` | Reload Apache configuration |
| `systemctl status httpd` | Check service status |
| `systemctl enable httpd` | Enable automatic startup |
| `systemctl is-enabled httpd` | Verify startup configuration |
| `systemctl is-active httpd` | Verify running status |

## 9. Conclusion

Successfully performed Apache HTTP Server service management on Red Hat Enterprise Linux 9.1 using systemd.

The practical implementation covered starting, stopping, restarting, monitoring, and enabling the Apache service at system boot.

These operations provided hands-on experience with Linux service administration, systemd utilities, and basic web server maintenance.
