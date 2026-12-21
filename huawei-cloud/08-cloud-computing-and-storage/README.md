# Cloud Computing and Storage

## Overview

This project documents a Huawei Cloud exercise focused on building the compute and storage components for a Discuz! forum deployment.

The exercise covers image-based server provisioning, script-based application initialization, database connectivity, and mounting a shared file system.

## Objectives

- Create a custom image and use it to deploy a MySQL server.
- Use an initialization script to deploy a Discuz! application server.
- Upload the deployment script to Object Storage Service (OBS).
- Configure the required subnet and security group for the web server.
- Create a Scalable File Service (SFS) file system and mount it to a server.

## Architecture and Services

| Component | Huawei Cloud service / feature | Purpose |
|---|---|---|
| Compute | Elastic Cloud Server (ECS) | Hosts the MySQL and Discuz! servers |
| Image | Image Management Service (IMS) / custom image | Reuses a prepared server image for MySQL deployment |
| Object storage | Object Storage Service (OBS) | Stores the Discuz! deployment script |
| Networking | VPC, subnet, security group | Provides network connectivity and access control |
| Shared file storage | Scalable File Service (SFS) | Provides a file system mounted to a server |
| Database | MySQL | Stores Discuz! application data |

## Implementation Workflow

### 1. Create and use a custom image for MySQL

- Prepare the source server.
- Create a custom image.
- Use the image to provision the MySQL server.

### 2. Deploy the Discuz! server using a script

- Create the Discuz! deployment script.
- Upload the script to OBS.
- Configure the web subnet and security group.
- Create the Discuz! ECS instance and initialize it using the script.
- Install Discuz! and configure its connection to the MySQL database.

### 3. Create and mount an SFS file system

- Create an SFS file system.
- Mount the file system to the server.
- Verify that the mounted file system is accessible.

## Screenshots

Evidence will be added to the [screenshots](./screenshots/) directory after review and redaction.

## Validation Checklist

The following items should be confirmed against the screenshots and lab results before marking the project fully verified:

- [ ] Custom image created successfully.
- [ ] MySQL server deployed from the custom image.
- [ ] Deployment script uploaded to OBS.
- [ ] Discuz! server initialized successfully.
- [ ] Discuz! installation completed and database connectivity verified.
- [ ] SFS file system created and mounted successfully.
- [ ] Mounted SFS storage access verified from the server.

## Security and Documentation Notes

- Do not commit passwords, private keys, access tokens, or other credentials.
- Redact account IDs, lab IDs, public IP addresses, and other sensitive identifiers from screenshots where appropriate.
- Document only configurations and outcomes supported by the retained evidence.
- A configured resource should not be described as successfully tested unless the test result is captured or otherwise verified.

## Project Status

<em>In progress — screenshots and implementation evidence are pending review.</em>
