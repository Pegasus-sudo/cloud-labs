# Huawei Cloud VPC Basics and Networking Exercises

> Hands-on Huawei Cloud exercise covering VPC and subnet setup, network security controls, and connectivity through NAT Gateway and VPC peering.

**Platform:** Huawei Cloud  
**Exercise type:** Guided hands-on training lab  
**Region visible in console evidence:** AP-Singapore  
**Status:** Exercise completed; evidence reviewed from supplied screenshots

## 1. Objectives

The exercise objectives were to:

- Create VPCs and subnets.
- Configure security groups and Network ACLs to improve the security of resources in a VPC.
- Configure VPC peering connections and NAT gateways.

## 2. Services and components

- **Virtual Private Cloud (VPC):** isolated virtual networks for cloud resources.
- **Subnets:** network segments configured within a VPC.
- **Elastic Cloud Server (ECS):** instances used in the exercise to test connectivity and security rules.
- **Security Groups:** instance-level traffic control.
- **Network ACLs:** subnet-level network access control.
- **VPC Peering:** private connectivity between VPCs.
- **Public NAT Gateway:** network address translation for VPC resources that need external network access.

## 3. Exercise structure

The official exercise is organized into three configuration areas:

### 3.1 VPC basic configurations

1. Create a VPC.
2. Create subnets.

### 3.2 VPC security configurations

1. Create and manage security groups.
2. Create two ECS instances to test whether security-group rules take effect.
3. Create and manage Network ACLs.

### 3.3 VPC connectivity configurations

1. Configure a NAT Gateway for internet access.
2. Create a VPC peering connection to connect different VPCs.

The steps above describe the exercise scope. The evidence summary below distinguishes the configurations visible in the supplied screenshots from steps for which a detailed screenshot was not supplied.

## 4. Architecture and connectivity overview

The supplied console captures show VPC/subnet creation, subnet inventory, a security-group inventory, an inbound Network ACL rule, ECS-to-ECS SSH access, and custom routes using a VPC peering connection. The following is a logical summary of visible components, not a complete exported topology of every resource created during the exercise.

```mermaid
flowchart TB
    subgraph VPC["Huawei Cloud VPC environment"]
        subgraph VPC1["VPC containing exercise ECS"]
            ECS1["ECS: ecs-vpcbasic-01"]
            SUBNET["Subnet entries associated with vpc-01"]
        end
        PEER["VPC peering connection: peering-test"]
        NAT["Public NAT Gateway: nat-test"]
    end
    ECS1 -->|"SSH to private address 192.168.0.112"| PEER
    PEER <-->|"Custom routes shown in route table"| VPC1
    SUBNET --> NAT
    NAT -->|"Configured for external access; end-to-end test not shown"| INTERNET["External network"]
```

> The diagram is intentionally conceptual. The collage does not expose all VPC names, CIDR blocks, route destinations, subnet-to-gateway associations, or the complete peering topology. Those details are not inferred.

## 5. Implementation and evidence reviewed

### 5.1 VPC and subnet configuration

The subnet console capture shows two subnet rows associated with **vpc-01**. The IPv4 CIDR values are truncated, so the exact subnet ranges are not listed. The screenshot also exposes a VPC identifier; this should be redacted in a public-safe copy.

### 5.2 Security groups and Network ACLs

The security-group inventory shows **sg-test** with 9 associated rules in the count column; the inventory does not expose the full rule set. A separate rule-management capture shows a successful deletion notification and one visible enabled IPv4 TCP 22 allow rule. Its source value is truncated, and the capture does not establish the final complete rule set or prove that SSH was restricted to a trusted source.

The Network ACL capture shows the **Inbound Rules** tab for **fw-test**, with an enabled IPv4 **Deny ICMP** rule using `0.0.0.0/0` as both source and destination and **All** for the displayed source/destination port-range fields. The screenshot does not show outbound rules or subnet associations, so it is not enough to describe the complete ACL policy or its effective behavior.

### 5.3 ECS connectivity test

The Huawei Cloud RemoteShell capture shows a terminal on **ecs-vpcbasic-01** running:

```bash
ssh 192.168.0.112
```

The terminal proceeds through host-key confirmation and password authentication, then displays a last-login message and the Huawei Cloud service welcome message. This is evidence that an SSH session to `192.168.0.112` was established. A separate capture shows six successful ping replies from `192.168.1.5` with 0% packet loss; the screenshot does not prove that this address belongs to the peered VPC.

The screenshot does not identify the destination ECS name or show the complete security-group and Network ACL rules governing the connection.

### 5.4 VPC peering and route tables

The route-table capture for **rtb-vpc-02** shows two custom routes using **peering-test** as the next hop:

- `192.168.0.0/16`
- `192.168.0.0/24`

The screenshot confirms that these route entries reference the peering connection. It does not independently show a complete end-to-end connectivity test between both VPCs. The two displayed destination ranges overlap; the route table should be reviewed in the context of the intended VPC CIDRs and route-selection behavior.

### 5.5 Public NAT Gateway

The Public NAT Gateways console shows a gateway named **nat-test** with:

- **Status:** Normal
- **Scenario:** VPC
- **CIDR block shown:** 192.168.0.0/24

The public IP field is partially visible in the collage and is intentionally omitted. The screenshot confirms the gateway's displayed status and CIDR block, but does not by itself prove that an ECS instance successfully reached the internet through the gateway.

## 5.6 Committed screenshot evidence

| Screenshot | Evidence captured |
|---|---|
| [VPC and subnet creation](Screenshots/01-vpc-subnet-creation.jpg) | Console reports successful creation of `vpc-01` and `subnet-01` |
| [Subnet inventory](Screenshots/02-subnet-inventory.jpg) | Two subnet rows, `subnet-01` and `subnet-02`, associated with `vpc-01`; CIDRs are truncated |
| [Security-group inventory](Screenshots/03-security-group-inventory.jpg) | `sg-test` appears in the inventory with a displayed rule count of 9; individual rules are not shown |
| [Security-group rule cleanup](Screenshots/04-security-group-rule-cleanup.jpg) | Successful deletion notification and one visible TCP 22 allow rule; source is truncated and final rule set is not established |
| [Network ACL inbound rule](Screenshots/05-network-acl-inbound-rule.jpg) | `fw-test` inbound tab shows an enabled IPv4 Deny ICMP rule with all-source/all-destination ranges |
| [SSH session to private ECS](Screenshots/06-ssh-private-ecs-session.jpg) | SSH from `ecs-vpcbasic-01` to `192.168.0.112` reaches the remote login banner |
| [Private-address ping test](Screenshots/07-private-ip-ping-test.jpg) | Six replies from `192.168.1.5`; 0% packet loss in the displayed test |
| [VPC peering route table](Screenshots/08-vpc-peering-route-table.jpg) | `rtb-vpc-02` shows two custom routes using `peering-test` as next hop |

## 6. Verification summary

| Area | Evidence visible | What can be stated |
|---|---|---|
| VPC and subnets | Creation dialog reports VPC and subnet creation complete; inventory shows two subnet rows | `vpc-01`, `subnet-01`, and `subnet-02` are visible; exact CIDRs are cropped |
| ECS connectivity | SSH session to 192.168.0.112 reaches the remote login banner | SSH login succeeded |
| ICMP connectivity | Six ping replies from 192.168.1.5; 0% packet loss | ICMP connectivity to that address succeeded from the shown ECS session |
| VPC peering | `rtb-vpc-02` shows routes `192.168.0.0/16` and `192.168.0.0/24` using `peering-test` as next hop | Custom routes reference the peering connection; end-to-end peering is not independently established |
| Public NAT Gateway | nat-test shows Normal; CIDR 192.168.0.0/24 | Gateway is present and displayed as Normal |
| Security groups | `sg-test` inventory shows 9 rules; rule page shows a deletion notice and one TCP 22 allow rule with truncated source | Inventory and partial rule evidence are visible; final complete rule set and effective restrictions are not established |
| Network ACLs | `fw-test` inbound tab shows enabled IPv4 Deny ICMP from/to `0.0.0.0/0` | One inbound rule is visible; outbound rules, subnet associations, and effective behavior are not shown |
| Internet egress | NAT Gateway configuration is visible | Successful internet access test is not shown |

## 7. Security and operational considerations

- Apply least-privilege rules to security groups and Network ACLs. Permit only the required protocols, ports, and source/destination ranges.
- Keep SSH access restricted to trusted administrative sources; avoid exposing management access broadly.
- For VPC peering, review both sides' route tables and ensure the intended network ranges do not conflict.
- Review NAT Gateway SNAT rules and associated subnet routing before relying on it for outbound access.
- Avoid publishing public IP addresses, account identifiers, credentials, or other sensitive console details in screenshots.
- A gateway status of **Normal** indicates the displayed resource status; it is not a substitute for an end-to-end connectivity test.

These are security and operational recommendations, not claims that every control was configured or tested in this exercise.

## 8. Key takeaways

- Practiced the core Huawei Cloud VPC workflow: networks, subnets, security controls, and connectivity.
- Observed custom route entries that use a VPC peering connection as the next hop.
- Established an SSH session to a private ECS address from Huawei Cloud RemoteShell.
- Reviewed a Public NAT Gateway displayed in Normal status.
- Identified the importance of validating route tables, security rules, and end-to-end connectivity separately.

## 9. Evidence and possible improvements

The selected screenshots are stored individually in `Screenshots/` and linked above. Some captures expose sandbox account context, resource identifiers, or network addresses. Review these details before using the screenshots in a public portfolio; no credentials or passwords should be published.

To make this lab record more complete, add sanitized original screenshots showing:

- VPC and subnet details, including full CIDR blocks.
- Complete security-group inbound and outbound rules with source ranges visible.
- Network ACL outbound rules, subnet associations, and the two-ECS rule-effect tests.
- Both sides of the VPC peering connection and confirmation that the displayed route destinations match the intended VPC CIDRs.
- NAT Gateway SNAT configuration and a successful outbound connectivity test.

Do not publish passwords, private keys, account identifiers, or sensitive public IP information.
