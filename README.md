# Windows Server Backup & Disaster Recovery Lab

A hands on Windows Server 2022 lab focused on backup configuration, simulated data loss, and file recovery

# Overview

This project demonstrates the use of Windows Server Backup to protect server data and recover deleted files following a simulated data loss incident

The lab was performed in a Windows Server 2022 virtual machine using VirtualBox. A separate virtual disk was configured as the backup destination

# Objectives
- Configure Windows Server Backup
- Configure a separate backup destination
- Create and protect test data
- Simulate accidental data loss
- Recover deleted files from backup
- Verify successful data recovery
- Document the recovery process

# Lab Scenario

Critical test data was created on the server before a backup was configured

Two files were then deliberately deleted to simulate accidental data loss. The recovery process was used to restore the deleted files to their original location

Technologies Used:
- Windows Server 2022
- Windows Server Backup
- Oracle VirtualBox
- Disk Management
- NTFS
- Backup and Recovery
- Project Structure

LAB-DOCUMENTATION — Detailed lab setup, configuration, and recovery process

EVIDENCE — Screenshots demonstrating the backup and recovery workflow

# Outcome

The simulated data loss scenario was successfully resolved by recovering the deleted files from the configured backup
