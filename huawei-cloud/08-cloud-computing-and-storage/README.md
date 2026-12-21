# Cloud Computing and Storage: Discuz! Deployment

## Overview

This Huawei Cloud training exercise builds the compute, application, database, and shared-storage components for a Discuz! forum deployment. The implementation uses a custom ECS image for database-server provisioning, an OBS-hosted initialization script for the web server, VPC network controls, and SFS Turbo mounted over NFS.

> **Scope:** This is a guided training-lab implementation, not a production deployment. The documentation describes only the configuration and verification visible in the retained evidence.

## Objectives

- Create a custom system-disk image from a prepared database ECS.
- Provision a database ECS using the custom image.
- Store a Discuz! initialization script in Object Storage Service (OBS).
- Configure the web subnet and security group, then provision the application ECS.
- Install and initialize Discuz! and verify that the forum loads.
- Create an SFS Turbo file system, install NFS client utilities, and mount the file system on the web ECS.

## Architecture

![Discuz deployment architecture](./screenshots/00-architecture-overview.png)

The lab architecture contains:

- **VPC:** `vpc-primary`
- **Web network:** `subnet-web` with `sg-web`, hosting `ecs-web`
- **Database network:** `subnet-db` with `sg-db`, hosting the database ECS and its image-derived instance
- **IMS:** custom image `img-db`, used as the source image for database-server provisioning
- **OBS:** bucket `discuz-obss`, storing the initialization script
- **SFS Turbo:** shared NFS file system `sfs-turbo-web`, mounted on the web server

The architecture diagram is a logical view of the training environment. It should not be interpreted as proof of high availability or production-grade isolation.

## Implementation

### 1. Create and use a custom image

1. Create a system-disk image named `img-db` from the prepared database ECS.
2. Confirm that the image is available in the image list.
3. Use `img-db` as the boot image when provisioning the database ECS.

Evidence: [image creation](./screenshots/01-create-custom-database-image.png), [image availability](./screenshots/02-custom-image-available.png), and [database ECS configuration](./screenshots/03-database-ecs-from-custom-image.png).

### 2. Prepare and upload the Discuz! initialization script

The initialization script installs the web-server and PHP packages, starts and enables the required services, downloads and extracts the Discuz! package, places the application files under the web root, and restarts Apache.

The script was uploaded to the OBS bucket `discuz-obss`; the OBS task record shows the upload as successful.

Evidence: [initialization script](./screenshots/04-discuz-initialization-script.png), [OBS bucket](./screenshots/05-obs-bucket-created.png), and [successful script upload](./screenshots/06-deployment-script-uploaded.png).

### 3. Configure networking and provision the web ECS

The lab uses separate web and database subnets in `vpc-primary`. The web ECS configuration references `subnet-web` and `sg-web`. The security-group inventory also shows the separate `sg-db` group.

Evidence: [subnet inventory](./screenshots/07-vpc-subnets.png), [security-group inventory](./screenshots/08-web-security-group.png), and [web ECS configuration](./screenshots/09-web-ecs-configuration.png).

The ECS inventory shows the web and database instances in a running state: [ECS instance inventory](./screenshots/10-ecs-instances-running.png).

### 4. Verify the Discuz! application

The browser evidence shows the Discuz! forum page loading from the deployed web server. This confirms that the web application was reachable at the time of the lab capture.

Evidence: [Discuz! forum page](./screenshots/11-discuz-forum-deployed.png).

The screenshot demonstrates page availability; it does not independently prove database failover, application hardening, or performance under load.

### 5. Create and mount SFS Turbo

1. Create the SFS Turbo file system `sfs-turbo-web`.
2. Configure it in `vpc-primary` and `subnet-web`, with `sg-web` selected.
3. Install the NFS client utilities on the web ECS.
4. Use the mount command provided by the SFS console.
5. Verify the mounted NFS file system in the server's mount output.

Evidence: [SFS Turbo creation settings](./screenshots/12-sfs-turbo-configuration.png), [SFS network and mount details](./screenshots/13-sfs-network-mount-details.png), [NFS utilities installation](./screenshots/14-nfs-client-installed.png), and [successful mount verification](./screenshots/15-sfs-mounted-and-verified.png).

The terminal output identifies the NFS mount at `/mnt/sfs_turbo`. This verifies that the file system was mounted; it does not demonstrate persistent mounting after reboot or application-level use of the shared path.

## Validation summary

| Check | Evidence-based result |
|---|---|
| Custom image created | Shown in IMS creation and image inventory |
| Database ECS provisioned from image | ECS configuration references `img-db` |
| Script uploaded to OBS | Upload task status is shown as successful |
| Web and database network resources configured | Subnets and security-group inventory captured |
| Web ECS provisioned | ECS configuration and running-instance inventory captured |
| Discuz! page reachable | Forum page captured in browser |
| SFS Turbo created | File-system configuration captured |
| NFS mount completed | Server mount output shows the SFS NFS mount |

## Security and operational observations

- The captured initialization script applies `chmod -R 777` to the web root. This is overly permissive and should **not** be copied into production. Use an appropriate application owner/group and least-privilege permissions instead.
- Review security-group ingress rules and restrict administrative access to trusted source addresses. Allow only the application and database flows required by the architecture.
- Do not store database credentials, SSH keys, access tokens, or passwords in scripts or repository files.
- The forum screenshot contains the lab server's public IP address. Replace it with a redacted copy before using this repository as a public portfolio artifact.
- The SFS console provides a mount command. Keep the supplied parameters intact when reproducing the lab, and validate mount persistence separately if that is a requirement.
- Release temporary ECS, EIP, and SFS resources after the exercise to avoid unnecessary charges.

## Skills practiced

- Custom image creation and image-based ECS provisioning
- OBS object upload workflow
- Linux initialization scripting and service management
- VPC subnet and security-group configuration
- Discuz! application deployment verification
- SFS Turbo and NFS client configuration
- Evidence-based technical documentation and security review

## Project status

**Implementation completed in the training environment; evidence documented.** The verification statements above are limited to the captured screenshots and do not imply production readiness.
