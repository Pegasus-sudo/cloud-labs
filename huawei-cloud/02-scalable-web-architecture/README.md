# Huawei Cloud Scalable Web Architecture

> Guided Huawei Cloud training exercise covering an ECS-hosted Apache/WordPress web tier, managed MySQL visibility, ELB configuration, and Auto Scaling.

**Platform:** Huawei Cloud  
**Region shown in console evidence:** AP-Singapore  
**Environment:** Training sandbox  
**Evidence:** Curated screenshots in `Screenshots/`

This README distinguishes what the screenshots demonstrate from configuration drafts and items that remain unverified. It does not present the exercise as a production deployment.

## 1. Objectives

- Build familiarity with VPC/subnet networking and ECS connectivity.
- Install and start the Apache/PHP web stack on a Linux ECS.
- Deploy WordPress and verify browser access.
- Inspect a managed MySQL RDS instance through Data Admin Service (DAS).
- Configure and inspect an Auto Scaling group and its alarm-based policies.
- Explore ELB provisioning, listener, backend-routing and health-check settings.

## 2. Architecture and observed components

| Component | Purpose | Evidence status |
|---|---|---|
| VPC / subnet | Isolated network and private addressing | VPC/subnet names and subnet CIDR are visible. |
| ECS | Compute host for the web tier | ECS `ecs-mp` was used for the web server. |
| Security Group | Controls instance ingress and egress | A security group was associated with ECS; the retained screenshots do not establish its final rule sources. |
| Apache HTTP Server | Handles HTTP requests | Apache test page was reachable from a browser. |
| PHP-FPM | Runs PHP worker processes | Service status showed PHP-FPM active (running). |
| WordPress | Web application/CMS | WordPress admin dashboard was accessible. |
| RDS for MySQL | Managed relational database | DAS showed RDS instance `rds-mp`, MySQL 8.0.43. WordPress-to-RDS integration is not independently proven by the retained evidence. |
| ELB | Distributes requests to backend servers | ELB purchase/listener/backend-routing settings were explored. The captured listener workflow warned that no backend server had been added; working traffic distribution is not demonstrated. |
| Auto Scaling | Adjusts ECS capacity based on monitoring policies | Group capacity, alarm policies and two healthy instances are visible. A policy-triggered scale-out event is not proven. |

### Intended request path

The intended multi-tier pattern is:

1. A client sends an HTTP/HTTPS request to an ELB listener.
2. ELB forwards traffic to healthy ECS instances in a backend server group.
3. Apache serves the web application and PHP-FPM processes PHP requests.
4. WordPress connects to the managed MySQL RDS instance over private networking.
5. Auto Scaling changes the ECS group capacity in response to configured monitoring policies.

This is the intended design. The evidence below identifies which parts were actually observed and which still need validation.

```mermaid
flowchart LR
    Client["Client"] --> ELB["ELB listener"]
    ELB --> ECS["ECS web tier"]
    ECS --> Apache["Apache + PHP-FPM"]
    Apache --> WP["WordPress"]
    WP --> RDS["RDS for MySQL"]
    AS["Auto Scaling policies"] -. "Adjusts ECS capacity" .-> ECS
```

## 3. VPC, subnet and ECS

The subnet console screenshot identifies:

- VPC: `vpc-mp`
- Subnet: `subnet-mp`
- Subnet CIDR: `192.168.0.0/24`
- Availability Zone shown: `Central`
- Route table: `rtb-vpc-mp`

The web-server ECS was named `ecs-mp`. The earlier topology evidence associated the instance with security group `sg-mp`. The current curated set focuses on the subnet overview rather than retaining screenshots with unnecessary resource identifiers.

### Network design considerations

For a multi-tier design, apply least-privilege network access:

| Flow | Recommended control |
|---|---|
| Client to ELB | Expose only required listener ports; use HTTPS for real deployments. |
| ELB to ECS | Permit the application port only from the ELB/backend source. |
| Administrator to ECS | Restrict SSH to trusted administrator IPs or a management network. |
| ECS to RDS | Permit MySQL TCP 3306 only from the application tier. |
| Internet to RDS | Do not expose the database listener publicly. |

The retained evidence does not show the final security-group source ranges or prove that all these restrictions were applied.

## 4. Web server and WordPress

The ECS environment used CentOS 7.6. The training commands installed Apache and PHP-related components, including `httpd`, `php`, `php-fpm` and MySQL client packages. The retained browser evidence confirms that the Apache HTTP Server test page was reachable.

The PHP-FPM service was also shown as active (running) in the terminal capture reviewed during curation. That terminal screenshot contained a RemoteShell session token in its URL, so it was deliberately excluded from the public evidence set.

The WordPress admin dashboard screenshot confirms that the application was installed far enough to reach its administrative interface. It does not, by itself, prove the database endpoint used by WordPress or demonstrate database failover.

### Operational and security notes

- The captured lab site used HTTP and a temporary public address. Treat this as lab-only access, not a production security pattern.
- A prior terminal capture showed `chmod -R 777 /var/www/html`. This is overly permissive and should not be repeated in a production environment. Use appropriate ownership and least-privilege permissions.
- Apache and PHP-FPM were started during the exercise, but the available service output showed them as disabled at boot. For a persistent deployment, validate configuration and enable required services at boot.
- CentOS 7.6 and the older PHP/WordPress package versions in this exercise are legacy components. Use supported operating-system and runtime versions for new deployments.

Useful validation commands:

```bash
sudo systemctl status httpd
sudo systemctl status php-fpm
sudo apachectl configtest
sudo journalctl -u httpd -n 50 --no-pager
sudo systemctl is-enabled httpd
```

## 5. RDS for MySQL and application integration

The DAS screenshot shows an RDS instance named `rds-mp` running MySQL 8.0.43. The visible database list in that capture did not show a dedicated WordPress database or WordPress application tables.

A WordPress admin page being accessible is not sufficient proof that it is connected to this RDS instance. The following verification is still required before claiming full application/database integration:

1. Confirm the RDS instance status and private connectivity settings.
2. Create or identify the dedicated WordPress database.
3. Restrict TCP 3306 to the ECS application tier.
4. Configure WordPress with the RDS endpoint and a dedicated database user.
5. Verify successful application access after database configuration.
6. Confirm the WordPress tables are present in DAS or an approved database client.

Do not publish database passwords, connection strings containing credentials, or screenshots that reveal them.

## 6. Elastic Load Balance (ELB)

The retained ELB screenshots show configuration exploration rather than a verified live load-balancing path:

- ELB name shown in the purchase summary: `elb-mp`.
- Network type: private IPv4 network.
- Listener configuration shown: TCP on frontend port 80, with client IP transfer enabled.
- Backend routing policy shown: `server_group-mp`, TCP backend protocol, weighted round robin.
- Health check shown as enabled, using TCP on the default backend-server port with a 5-second interval.
- The captured listener workflow showed an empty backend-server section, so backend registration was not demonstrated.

The configuration screen also showed access control as **All IP addresses**. That is broad exposure and should be narrowed where the service requirements allow.

**Verification status:** The screenshots do not prove that ELB provisioning completed, that a backend ECS was registered, that the health check passed, or that client requests were successfully distributed. Do not describe ELB as operational until those checks are captured.

## 7. Auto Scaling configuration and observations

The retained Auto Scaling evidence provides stronger detail than the earlier policy screenshot.

### 7.1 Group capacity

The group creation configuration shows:

| Setting | Value |
|---|---:|
| Auto Scaling group | `as-group-mp` |
| Minimum instances | 1 |
| Expected instances | 2 |
| Maximum instances | 3 |

The Instances tab later showed **two instances** with lifecycle state enabled and health status **Healthy**. The instance-added field showed **Automatically** for both entries.

This confirms the group configuration and the presence of two healthy group instances at the time of capture. It does not identify which event caused those instances to be added.

### 7.2 Alarm-based policies

The policy overview shows two enabled alarm policies:

| Policy | Trigger condition | Scaling action | Cooldown |
|---|---|---|---:|
| `as-policy-mp` | CPU Usage Raw Data ≥ 60% for 3 consecutive periods | Add 1 instance | 300 seconds |
| `as-policy-mp2` | CPU Usage Avg. ≤ 20% for 3 consecutive periods; monitoring interval 5 minutes | Reduce 1 instance | 300 seconds |

The scale-out threshold is shown as **60%**, not 600%. The policy names, trigger conditions and scaling adjustments are visible in the policy overview.

### 7.3 What remains to be tested

The screenshots show the policy configuration and healthy group members, but do not include a complete test record showing:

- CPU metric behavior during a controlled workload.
- Alarm transition into the triggered state.
- A scaling activity record linked to the alarm.
- Before/after instance counts attributable to that policy execution.
- ELB registering new instances as healthy backends.
- Application availability during scale-out or scale-in.

A configured policy and two healthy instances are not, by themselves, proof of a successful automatic scaling event.

## 8. Evidence index

All retained evidence is stored in [Screenshots/](Screenshots/).

| File | Evidence captured | Important limitation |
|---|---|---|
| [01 — VPC and subnet overview](Screenshots/01-vpc-subnet-overview.png) | Subnet `subnet-mp`, CIDR `192.168.0.0/24`, AZ and route-table association | Does not show all route entries or final security-group rules. |
| [02 — Apache HTTP validation](Screenshots/02-apache-http-validation.png) | Apache test page reachable in a browser | Lab-only HTTP access; public IP is visible. |
| [03 — RDS instance in DAS](Screenshots/03-rds-instance-das-overview.png) | RDS instance `rds-mp` and MySQL 8.0.43 visible in DAS | Does not show WordPress database tables. |
| [04 — WordPress admin dashboard](Screenshots/04-wordpress-admin-dashboard.png) | WordPress admin dashboard accessible | Does not independently verify the database endpoint or ELB path. |
| [05 — ELB provisioning configuration](Screenshots/05-elb-provisioning-configuration.png) | ELB purchase summary for `elb-mp`, private IPv4 network and VPC/subnet selection | Configuration review screen; not proof that provisioning completed. |
| [06 — ELB listener and health-check draft](Screenshots/06-elb-listener-backend-health-check-draft.png) | TCP:80 listener, TCP backend routing, weighted round robin and health-check settings | Backend-server section is empty in the captured setup view; no working backend pool is demonstrated. |
| [07 — Auto Scaling group capacity](Screenshots/07-auto-scaling-group-capacity.png) | Group `as-group-mp` with min 1, expected 2 and max 3 | Creation/configuration view, not a scaling event log. |
| [08 — Auto Scaling policy rules](Screenshots/08-auto-scaling-policy-rules.png) | Enabled CPU scale-out and scale-in alarm policies | Does not show alarm execution history. |
| [09 — Auto Scaling instance health](Screenshots/09-auto-scaling-instance-health.png) | Two automatically added group instances reporting Healthy | Does not establish that a specific alarm caused the additions. |

## 9. Verification summary

| Capability | Status |
|---|---|
| VPC/subnet context | **Evidenced** |
| ECS-based web host | **Used in the exercise** |
| Apache HTTP response | **Evidenced** |
| PHP-FPM service state | **Observed during review; raw terminal capture excluded for session-token exposure** |
| WordPress admin access | **Evidenced** |
| RDS instance visibility in DAS | **Evidenced** |
| WordPress-to-RDS connectivity and schema | **Not independently verified** |
| ELB purchase/listener/backend configuration | **Partially evidenced; backend addition and operational state not verified** |
| Auto Scaling group capacity | **Evidenced** |
| Two healthy Auto Scaling instances | **Evidenced** |
| Alarm-triggered scale-out/scale-in event | **Not verified** |

## 10. Key takeaways

- Separate the web and database tiers and restrict database access to the application tier.
- Validate service state, configuration syntax, boot persistence and client reachability as separate operational checks.
- Treat application access and database integration as separate claims that require separate evidence.
- ELB requires registered, healthy backend servers before it can provide a working distribution path.
- Auto Scaling validation should include the metric, alarm transition, scaling activity, instance health and application availability—not only the policy definition.
- Sanitize screenshots before publishing: remove session tokens, credentials, personal email addresses and unnecessary account identifiers.

---

**Scope:** This is a documented training exercise. The evidence is intentionally conservative: configuration drafts and unverified integrations are not described as completed production capabilities.
