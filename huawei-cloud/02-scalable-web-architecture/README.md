# Huawei Cloud Scalable Web Architecture: Apache, WordPress and Auto Scaling

> A guided Huawei Cloud exercise covering an ECS-based web-server environment, Apache/PHP package setup, WordPress access, RDS visibility and an alarm-based Auto Scaling policy.

**Platform:** Huawei Cloud  
**Exercise type:** Guided cloud training lab  
**Region visible in console evidence:** AP-Singapore  
**Evidence scope:** Nine screenshots committed in `Screenshots/`  
**Documentation standard:** Verified observations are separated from design recommendations and unverified components.

---

## 1. Objective and scope

The objective of this exercise was to explore the building blocks of a scalable web-hosting environment on Huawei Cloud: compute, web services, application access, database services and automated capacity management.

The available evidence demonstrates an ECS web-server environment, installation of the Apache/PHP-related packages, Apache service startup, browser access to WordPress, an RDS instance visible through Data Admin Service (DAS), and an alarm-based Auto Scaling policy.

**Important scope note:** The screenshots do not establish a complete end-to-end deployment behind Elastic Load Balance (ELB), nor do they prove that WordPress successfully connected to the RDS instance or that Auto Scaling actually added healthy instances. Those items are identified as verification gaps rather than reported as completed outcomes.

## 2. Architecture components

| Component | Role in a web architecture | What the evidence establishes |
|---|---|---|
| Elastic Cloud Server (ECS) | Compute host for the web/application tier | An ECS named `ecs-mp` and its network interface are visible. |
| Virtual Private Cloud (VPC) networking | Provides private addressing and network isolation | The ECS network view shows private address `192.168.0.155`; the full subnet and route configuration is not shown. |
| Security Group | Stateful virtual firewall controlling instance traffic | A security-group inventory is visible, but the individual ingress/egress rules are not captured. |
| Apache HTTP Server | Accepts HTTP requests and serves web content | The `httpd` service is shown as running and an Apache test page was accessible. |
| PHP / PHP-FPM | Provides the PHP runtime and FastCGI process manager used by PHP applications | Package installation output includes PHP and PHP-FPM packages; application-level PHP processing is not independently tested in the screenshots. |
| WordPress | Web application/CMS hosted on the web tier | A WordPress setup page and admin dashboard are visible. |
| Relational Database Service (RDS) | Managed relational database tier | DAS shows an RDS instance named `rds-mp`, using MySQL 8.0.43. A successful WordPress-to-RDS connection is not proven. |
| Auto Scaling (AS) | Adjusts ECS capacity in response to configured conditions | An alarm-based policy is visible; an actual scaling activity is not shown. |
| Elastic Load Balance (ELB) | Distributes client traffic across healthy backend servers | ELB is part of the broader lab context, but no listener, backend server group or health-check configuration is present in the committed screenshots. |

### 2.1 Intended request flow

A typical highly available design for this workload would use the following flow:

1. A client resolves the application hostname and sends an HTTPS request.
2. ELB receives the request on its listener and forwards traffic to healthy ECS web instances in the backend server group.
3. Apache accepts the request on the web instance and passes PHP requests to the PHP runtime/PHP-FPM.
4. WordPress reads or writes application data through a private connection to the managed MySQL database.
5. Auto Scaling adjusts the number of ECS instances according to a monitored metric and the group's capacity limits.

This is the **target logical design**, not a claim that every connection in this flow was validated in the supplied evidence.

```mermaid
flowchart TB
    Client["Client / Browser"]
    DNS["DNS name"]
    ELB["ELB listener and health checks"]
    subgraph VPC["VPC - application network"]
        subgraph App["Web / application tier"]
            ECS1["ECS web instance"]
            Apache1["Apache + PHP-FPM"]
            WP["WordPress"]
            ECS2["Additional ECS instances"]
        end
        DB["Private RDS MySQL instance"]
    end
    AS["Auto Scaling policy"]
    Client --> DNS --> ELB
    ELB --> ECS1
    ELB -. "Additional healthy backends" .-> ECS2
    ECS1 --> Apache1 --> WP
    ECS2 --> Apache1
    WP -->|"Private MySQL connection"| DB
    AS -. "Adjusts ECS capacity" .-> ECS1
    AS -.-> ECS2
```

## 3. ECS and network observations

The ECS network-topology screenshot identifies the instance as `ecs-mp` and shows:

- Private network interface address: `192.168.0.155`
- An associated security group named `sg-mp`
- An Elastic IP (EIP) attached in the displayed network view
- A CentOS 7.6 64-bit image

The security-group inventory shows `sg-mp` with nine rules and zero associated instances at the time of that capture. The default security group is also listed. Since the individual rules are not visible, the exact permitted source ranges and ports cannot be confirmed from this screenshot.

### Network security design considerations

For a production-style multi-tier design, traffic should be deliberately restricted:

| Traffic | Recommended source | Destination | Recommended control |
|---|---|---|---|
| Web access | Internet/client networks | ELB listener | Allow only required listener ports, normally TCP 443; redirect HTTP to HTTPS if TCP 80 is enabled. |
| Backend web traffic | ELB backend nodes | ECS web instances | Permit only the application listener port from the ELB/backend source, not from all sources. |
| Administration | Approved administrator IP/VPN | ECS management port | Restrict SSH (TCP 22) to trusted management sources; avoid unrestricted public access. |
| Database | Web/application security group | RDS MySQL endpoint | Permit TCP 3306 only from the application tier. Do not expose MySQL directly to the public internet. |

These are recommended controls. The screenshot set does not expose enough rule detail to confirm that this rule set was implemented.

## 4. Web stack installation and Apache

### 4.1 Packages visible in the installation output

The package-manager screenshot shows installation activity for:

- `httpd` — Apache HTTP Server
- `mariadb` — MariaDB client/server package family
- `php` — PHP runtime
- `php-fpm` — PHP FastCGI Process Manager

The package output is evidence of installation activity; it does not by itself prove that every package was configured, enabled at boot or used by WordPress. The database service shown elsewhere in the screenshots is a managed Huawei RDS MySQL instance, which is distinct from installing a local MariaDB package on ECS.

### 4.2 Apache configuration and service checks

The configuration screenshot shows the directive:

```apache
ServerName localhost:80
```

This sets the server name used by Apache for this configuration context. It is not a virtual-host definition, TLS configuration or proof of a reverse-proxy/load-balancer setup.

The service screenshot shows `httpd` in the **active (running)** state. The same status output reports the service as **disabled**, meaning it was not configured to start automatically at boot in that captured state.

Useful operational checks for a Linux web server include:

```bash
# Check Apache service state
sudo systemctl status httpd

# Validate Apache configuration syntax
sudo apachectl configtest

# Inspect recent Apache service logs
sudo journalctl -u httpd -n 50 --no-pager

# Check whether Apache is enabled at boot
sudo systemctl is-enabled httpd
```

If the service is intended to persist after a reboot, enable it after validating the configuration:

```bash
sudo systemctl enable --now httpd
```

The equivalent PHP-FPM service should be enabled only after confirming the correct service name and that the application requires it:

```bash
sudo systemctl status php-fpm
sudo systemctl enable --now php-fpm
```

The commands above are operational guidance; the screenshots do not show that the enable-at-boot commands were run.

### 4.3 File-permission observation

The terminal evidence includes:

```bash
chmod -R 777 /var/www/html
```

This grants read, write and execute permissions to all users across the web-root tree. It is overly permissive and should not be used as a production fix. Web-server content should be owned by an appropriate deployment/user account, with write access limited to the directories that genuinely require it.

A safer permission model depends on the operating-system user, deployment process and WordPress write requirements. Validate ownership and access before applying recursive permission changes; do not blindly copy a generic ownership command into a live system.

### 4.4 Runtime lifecycle consideration

The ECS image shown is CentOS 7.6, and the package output indicates an older PHP package stream. These are legacy training-environment components and should not be presented as a current production baseline. For a new deployment, select a currently supported operating system and PHP release, verify WordPress compatibility, and apply security updates.

## 5. WordPress and database tier

### 5.1 WordPress evidence

The browser screenshots show:

- A WordPress database-configuration page requesting database connection details.
- A WordPress admin dashboard reachable at a path under `/wordpress/wp-admin/`.

This demonstrates browser access to WordPress pages. The setup page is not proof of a successful database connection. The admin dashboard alone does not identify which database endpoint WordPress is using.

### 5.2 RDS evidence

The DAS screenshot shows an RDS instance named `rds-mp` using MySQL 8.0.43. The visible database list does not establish that a dedicated WordPress database and application tables were created.

For a complete application/database verification, the following should be captured without exposing passwords or connection secrets:

1. RDS instance status and connection/network settings.
2. A dedicated application database created for WordPress.
3. A security-group rule allowing MySQL TCP 3306 only from the web/application tier.
4. WordPress configured with the RDS endpoint and the dedicated database credentials.
5. A successful WordPress dashboard load after setup.
6. The WordPress tables visible in DAS or an approved database client.

A database connection should be tested from the application host rather than inferred from the fact that the database console and WordPress page both exist.

Example connectivity check (replace the endpoint with the private RDS endpoint; do not put passwords directly into shell history):

```bash
# Check TCP reachability to the private MySQL endpoint
nc -vz <private-rds-endpoint> 3306
```

TCP reachability only confirms that the network path and port are reachable. It does not authenticate to MySQL or prove that WordPress can query the application database.

## 6. Auto Scaling policy analysis

The Auto Scaling policy screenshot shows the following values:

| Setting | Value visible in console |
|---|---|
| Policy type | Alarm |
| Monitoring resource | AS Groups (specific resource) |
| Trigger condition | CPU Usage Raw Data ≥ 600% |
| Evaluation | 3 consecutive periods |
| Scaling action | Add 5 instances |
| Cooldown | 300 seconds |
| Alarm behavior | Console text indicates the alarm is triggered only once while the condition persists |

### 6.1 Interpreting the configuration

An alarm-based scaling policy links a monitoring condition to a capacity action. When the configured alarm condition is met, the policy requests the configured scaling adjustment. The cooldown period helps prevent repeated scaling actions from being initiated too quickly while the group is responding.

The visible threshold of **600%** is unusual for a conventional CPU utilization metric expressed as a percentage. It may reflect a different raw metric, aggregation, unit convention or a configuration error. The metric definition and alarm details are not included in the screenshot, so this value must be checked against the Huawei Cloud metric's actual unit and the lab instructions before treating it as a meaningful CPU threshold.

The policy screenshot does not show the Auto Scaling group's minimum, desired or maximum instance count. It also does not show a triggered alarm, scaling activity, instance health or successful traffic handling after scale-out.

### 6.2 What a proper scale-out test should verify

A repeatable validation should record:

- Auto Scaling group minimum, desired and maximum capacity.
- The exact metric name, statistic, unit, threshold and evaluation period.
- The alarm state before and after the test.
- The scaling activity record and requested capacity change.
- The ECS instance count before and after the event.
- Health-check status of newly added instances.
- Whether ELB registers the new instances as healthy backends.
- Whether the application remains reachable while capacity changes.

A configured policy is not equivalent to a successful scaling test. No actual scale-out result is claimed in this README.

## 7. Security and reliability considerations

| Area | Risk or concern | Recommended improvement |
|---|---|---|
| Public exposure | The screenshots show an EIP and WordPress accessed over HTTP. | Put public traffic through ELB, use HTTPS, and avoid direct public exposure of backend instances where possible. |
| Security groups | The inventory does not show individual rules. | Review ingress and egress rules; use least privilege and restrict database access to the application tier. |
| Database isolation | RDS connectivity and network placement are not proven. | Use private connectivity and permit TCP 3306 only from the web/application security group. |
| Linux permissions | A recursive `chmod 777` command is visible. | Replace world-writable permissions with controlled ownership and least-privilege access. |
| Service persistence | Apache was running but shown as disabled. | Enable required services at boot and validate after a reboot. |
| Legacy software | CentOS 7.6 and older PHP packages appear in the lab evidence. | Use supported OS/runtime versions for new deployments and patch regularly. |
| Application transport | Browser screenshots show HTTP. | Configure TLS at ELB or the web tier and enforce HTTPS. |
| Scaling reliability | Policy is visible, but capacity limits and scale-out activity are not. | Validate metric semantics, group limits, alarm behavior, backend health and scaling activity. |
| Evidence hygiene | Some original captures include public addressing and RemoteShell session information. | Redact public IPs, session tokens, account identifiers and other operational details before publishing. |

The table describes security and reliability improvements, not controls verified as implemented.

## 8. Screenshot evidence

| Screenshot | What it supports | Evidence limitation |
|---|---|---|
| [01 — Security-group inventory](Screenshots/01-security-group-inventory.jpg) | Security-group names, rule counts and associated-instance counts | Individual ingress/egress rules are not shown. |
| [02 — ECS network topology](Screenshots/02-ecs-network-topology.jpg) | ECS `ecs-mp`, private IP `192.168.0.155`, security-group association and EIP presence | Does not show the full VPC/subnet/route configuration. |
| [03 — Web-stack package installation](Screenshots/03-web-stack-package-install.png) | Package installation output for Apache, MariaDB, PHP and PHP-FPM | Does not prove all services were configured or enabled. |
| [04 — Apache configuration](Screenshots/04-apache-configuration.png) | Apache configuration editor showing `ServerName localhost:80` | Does not show the complete virtual-host or TLS configuration. |
| [05 — Apache service running](Screenshots/05-apache-service-running.png) | `httpd` active (running) status | Status also shows the service disabled at boot; `chmod -R 777` is visible. |
| [06 — DAS database list](Screenshots/06-das-database-list.png) | RDS instance `rds-mp`, MySQL 8.0.43, and the visible database list | Does not prove a WordPress database or application tables exist. |
| [07 — WordPress database setup](Screenshots/07-wordpress-database-setup-page.png) | WordPress setup wizard requesting database connection details | Does not prove a successful database connection. |
| [08 — WordPress admin dashboard](Screenshots/08-wordpress-admin-dashboard.png) | WordPress admin dashboard was accessible | Does not prove the database endpoint or deployment topology. |
| [09 — Auto Scaling policy](Screenshots/09-auto-scaling-policy.png) | Alarm policy threshold, add-five-instances action and 300-second cooldown | Does not show group capacity limits or an executed scale-out. |

## 9. Verification summary

| Capability | Status based on committed evidence |
|---|---|
| ECS web-server environment | **Partially evidenced** — instance and network details are visible. |
| Apache installation/startup | **Evidenced** — package output and active service status are visible. |
| Apache browser response | **Evidenced** — default test page is visible. |
| PHP application execution | **Not independently verified** — packages are shown, but no PHP test output is captured. |
| WordPress browser access | **Evidenced** — setup page and admin dashboard are visible. |
| WordPress-to-RDS integration | **Not verified** — no successful connection or application table evidence. |
| ELB traffic distribution | **Not verified** — no listener/backend/health-check evidence. |
| Auto Scaling policy configuration | **Evidenced** — policy row is visible. |
| Automatic scale-out and healthy backend registration | **Not verified** — no scaling activity or before/after capacity evidence. |

## 10. Key technical takeaways

- An ECS instance, its private network interface and a security-group association form the compute/network foundation of a cloud-hosted web tier.
- Apache service state and browser reachability are separate checks: a running service should still be validated from a client path.
- Installing PHP packages does not by itself prove that a PHP application is executing correctly.
- A WordPress page being reachable does not prove which database it uses; application-to-database connectivity must be tested directly.
- Security groups should express the intended tier-to-tier communication paths, especially for database access.
- Auto Scaling policy configuration, alarm triggering, instance provisioning, backend health and application availability are distinct stages that should each be validated.
- Operational hardening matters: service persistence, least-privilege file permissions, supported software versions, HTTPS and sanitized evidence all affect deployment quality.

## 11. Recommended next evidence to add

To strengthen this project as a cloud engineering portfolio entry, prioritize the following:

1. **Network controls:** sanitized security-group rule details showing web, administration and database traffic restrictions.
2. **ELB path:** listener, backend server group, health-check configuration and a successful application request through the ELB endpoint.
3. **Database integration:** RDS private endpoint/network settings, WordPress database and tables, and successful application access without exposing credentials.
4. **Auto Scaling validation:** group min/desired/max capacity, metric/alarm details, scaling activity and healthy instance registration in ELB.
5. **Operational hardening:** Apache/PHP-FPM boot persistence, corrected web-root permissions, HTTPS and supported OS/runtime versions.

Do not add screenshots or describe any of these as completed until the corresponding configuration or test has actually been performed.

---

**Evidence handling:** The current screenshot set includes captures with public addressing, RemoteShell session information and/or console identity details. Replace these with sanitized copies before treating the repository as public portfolio evidence. If any exposed RemoteShell session token could still be valid, terminate that session.
