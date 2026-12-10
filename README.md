
# Windows Server 2022 & Active Directory Infrastructure
![Windows Server 2022 and Active Directory](<Active-Directory and VirtualBox.png>)
## Project Overview
This project focuses on designing and implementing a corporate IT infrastructure using Windows Server 2022 and Oracle VirtualBox.

The objective is to build a simulated corporate network environment with centralized identity and access management using Active Directory Domain Services (AD DS), DNS, and Windows Server administration technologies.

The project covers infrastructure deployment, network configuration, domain controller implementation, directory services, testing, troubleshooting, and lessons learned.

## Business Requirements and Infrastructure Design

### Business Scenario

The environment demonstrates how an IT administrator can establish and manage a Windows-based corporate domain using Active Directory Domain Services.

### Business Requirements

The simulated organization requires:

- Centralized employee account and identity management.
- Secure authentication through an Active Directory domain.
- Department-based organizational structures.
- Security groups for managing user access.
- Centralized workstation configuration through Group Policy.
- DNS services for domain name resolution.
- Domain-connected workstations for employee access.
- Administrative automation and infrastructure validation.

### Infrastructure Design

The initial infrastructure consists of a Windows Server 2022 virtual machine deployed in Oracle VirtualBox and configured as the organization's Domain Controller.

The server hosts Active Directory Domain Services and DNS for the corporate domain `corp.example.com`.

A Windows 11 client workstation will be introduced in a later implementation phase to demonstrate domain integration and employee authentication.

## Project Objectives

- Deploy and configure Windows Server 2022.
- Configure server networking and internal IP addressing.
- Install and configure Active Directory Domain Services (AD DS).
- Establish a new Active Directory forest and domain.
- Configure and verify DNS.
- Implement centralized identity and domain administration.
- Test domain connectivity and authentication.
- Document technical configurations and troubleshooting.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization Platform | Oracle VirtualBox |
| Server Operating System | Windows Server 2022 |
| Server Role | Domain Controller 1 |
| Active Directory Domain | corp.example.com |
| Forest Name | corp.example.com |
| Internal IPv4 Address | 192.168.50.10 |
| Directory Services | Active Directory Domain Services |
| DNS | Installed and DNS zone verified |

## Implementation Progress

### Phase 1: Windows Server Deployment

- Installed Windows Server 2022.
- Configured the server hostname as Domain Controller 1.
- Configured the network adapters.

### Phase 2: Network Configuration

- Configured the internal network environment.
- Confirmed the domain controller's internal IPv4 address: `192.168.50.10`.

### Phase 3: Active Directory Domain Services

- Installed the Active Directory Domain Services role.
- Promoted the server to a domain controller.
- Created a new Active Directory forest.
- Established the domain `corp.example.com`.

### Phase 4: DNS Configuration

- Installed and configured DNS as part of the domain controller deployment.
- Verified the DNS zone for `corp.example.com`.

## Technologies & Tools

- Windows Server 2022
- Oracle VirtualBox
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Microsoft Management Console (MMC)
- Windows Server Manager

## Upcoming Implementation Phases

- Active Directory Organizational Units (OUs).
- Domain user and security group administration.
- Group Policy configuration and testing.
- Windows 11 client deployment.
- Domain joining and authentication testing.
- Infrastructure validation and troubleshooting.

## Project Documentation

Screenshots, configuration evidence, testing results, and technical documentation will be added as the implementation progresses.

## Project Status

**In Progress**

Initial Windows Server deployment, domain controller configuration, Active Directory forest creation, and DNS zone verification have been completed.
