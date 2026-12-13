
# Active Directory and User Management Lab

## Objective

Build practical experience with Active Directory Domain Services and common user administration tasks relevant to Level 1 IT Support.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Host Operating System | Windows 11 Pro |
| Processor | AMD Ryzen 7 5800X |
| Host Memory | 32 GB DDR4 |
| Virtualisation Software | Oracle VirtualBox |
| Server Operating System | Windows Server 2025 |
| Client Operating System | Windows 11 Pro  |
| Domain Name | To be configured |
| Network Configuration | To be configured |

**Project Status:** In Progress

## Planned Tasks

- [x] Set up a Windows Server virtual machine.
- [ ] Install Active Directory Domain Services.
- [ ] Configure a test domain.
- [ ] Create organisational units for different departments.
- [ ] Create test users and security groups.
- [ ] Practise password resets and account management.
- [ ] Join a Windows client to the domain, if supported by the available editions.
- [ ] Test and document the results.



## 1. Initial Server Configuration

Inspected the Windows Server 2025 environment using
Server Manager to establish a baseline before making
administrative changes.

The initial configuration showed:
- Automatically generated computer name.
- Default workgroup membership.
- Dynamic IP addressing through DHCP.
- Microsoft Defender Firewall enabled.
- Remote Desktop disabled.

![Initial Server Configuration](screenshots/01-initial-server-configuration.png)

### 2. Server Hostname Configuration

Renamed the Windows Server from its automatically
generated hostname to DC01, following a structured
enterprise naming convention.

- DC: Domain Controller
- 01: First server of this type

Verified the hostname using Server Manager and the
hostname command in Command Prompt.

![Server Hostname Configuration](screenshots/02-server-hostname-configured.png)

## Troubleshooting Log

Record any errors, their causes, the steps taken to resolve them and the final result.

## Evidence

Screenshots and configuration notes will be added as the lab progresses.

## Results and Lessons Learned

To be completed after the practical tasks have been performed.
