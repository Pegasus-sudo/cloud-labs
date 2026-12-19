# Huawei Cloud Labs

Hands-on exercises completed as part of Huawei Cloud learning and Solution Architecture training. The documentation focuses on the configuration, connectivity, and operational behavior of core cloud services.

> These entries document training exercises and lab environments. They are not claims of production deployments or Huawei certifications.

## Labs

| # | Lab | Services and concepts | Evidence status |
|---|---|---|---|
| 01 | [VPC Networking](01-vpc-networking/) | VPC, subnets, SSH/ICMP connectivity, security groups, Network ACL inbound rule, VPC peering routes | Evidence linked; selected screenshots and evidence index updated |
| 02 | [Scalable Web Architecture](02-scalable-web-architecture/) | VPC/subnet, ECS, Apache, PHP-FPM, WordPress, RDS for MySQL, ELB configuration, Auto Scaling | Screenshots curated; two healthy AS instances and CPU policies evidenced; ELB backend path and WordPress-to-RDS integration remain unverified |
| 03 | [Auto Scaling Policies](03-auto-scaling-policies/) | AS groups, alarm-based policies, scaling activity | Evidence linked; one alarm scale-in shown |
| 04 | [Cloud Storage Services](04-storage-services/) | EVS, OBS, SFS Turbo, ECS | EVS operations and limited OBS task evidence linked |
| 05 | [RDS for MySQL Management and Connectivity](05-rds-mysql-management-connectivity/) | RDS for MySQL, database port, DAS, connectivity | Documentation updated; screenshots uploaded |
| 06 | [O&M Monitoring and Log Management](06-om-monitoring-and-log-management/) | Cloud Eye, LTS, ICAgent, SMN, resource monitoring, log ingestion, alarm notifications | Lab documented; evidence added |
| 07 | [Highly Reliable Database Solution](07-highly-reliable-database-solution/) | RDS primary/standby, DRS full and incremental synchronization, read replicas, DCS, Discuz! | Lab documented; console evidence included |

## Training context

Huawei Cloud Solution Architecture training is ongoing. These exercises are practical learning activities completed in the training environment; completion of an individual lab does not imply completion of a certification exam.

## Documentation approach

Each lab distinguishes exercise objectives, demonstrated configuration, verification evidence, and remaining gaps. Credentials, active session tokens, personal information, and reusable authentication URLs must not be published. Sandbox account/resource identifiers and temporary public IP addresses should be assessed in context and redacted where they are not needed for technical explanation.
