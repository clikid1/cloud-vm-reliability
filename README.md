# Reliability Lab: VM Redundancy & Backup

## Goal
Set up a load balancer, activate daily backups, deploy a web application on two virtual machines, and simulate failover.

## What I Discovered
- How to set up redundant virtual machines in Azure
- How to configure a backend pool for an Azure Load Balancer
- How to use a Recovery Services Vault to enable Azure Backup
- How to validate availability and simulate failover

## Architecture
- Two Ubuntu virtual machines behind an Azure Load Balancer
- A daily backup policy in a Recovery Services Vault
- One VM deallocated to test failover behavior

## Commands Employed
See the command history and section notes in this lab.

## Outcome
After VM1 was deallocated, the app remained accessible because traffic was routed to VM2 by the load balancer.

## Author
Mbilitem Clinton - Cloud Lab at SKILL.SCH
