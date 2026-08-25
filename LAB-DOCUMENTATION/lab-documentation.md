# Lab Documentation

## 1. Lab Purpose

The purpose of this lab was to configure Windows Server Backup and test the recovery of critical data following a simulated data-loss incident

The lab focused on the complete backup and recovery process, including preparing test data, configuring a separate backup destination, simulating accidental file deletion, and restoring the deleted files to their original location

---

## 2. Lab Environment

The lab environment consisted of:

* **Operating System:** Windows Server 2022
* **Virtualization Platform:** Oracle VirtualBox
* **Server Name:** WIN-SRV-BACKUP1
* **Primary Disk:** 50 GB virtual disk
* **Backup Disk:** 20 GB virtual disk
* **Backup Software:** Windows Server Backup

A separate virtual disk was added to the server and configured as the backup destination

---

## 3. Test Data Preparation

A folder named `CriticalData` was created on the server at:

`C:\CriticalData`

The following test files were created:

* `EmployeeRecords.txt`
* `FinancialReport.txt`
* `SystemConfiguration.txt`

The files represented critical data that required protection and recovery in the event of accidental deletion

---

## 4. Backup Configuration

The **Windows Server Backup** feature was installed on the server

A separate 20 GB virtual disk was added and configured as the backup destination. The disk was initialized, formatted using NTFS, and assigned as the `BACKUP` volume

Windows Server Backup was then configured to use the separate backup volume

This separation ensured that the backup data was stored independently from the primary server disk containing the critical test data

---

## 5. Backup Operation

A backup operation was configured using Windows Server Backup to protect the server data

The backup included the required server data and system components necessary for recovery

After the backup configuration was completed, the backup was available for use in the recovery scenario

---

## 6. Simulated Data Loss Incident

To test the recovery process, two files were deliberately deleted from:

`C:\CriticalData`

The deleted files were:

* `EmployeeRecords.txt`
* `FinancialReport.txt`

`SystemConfiguration.txt` was intentionally left in place

The Recycle Bin was emptied to simulate a realistic accidental data-loss scenario where the files could not simply be restored through the Recycle Bin

---

## 7. Recovery Process

Windows Server Backup was used to recover the deleted files

The recovery process included:

1. Opening Windows Server Backup
2. Selecting the recovery option
3. Selecting the backup available on the server
4. Choosing **Files and folders** as the recovery type
5. Navigating to the `CriticalData` folder
6. Selecting the deleted files
7. Choosing Original location as the recovery destination
8. Confirming and starting the recovery process

The deleted files were successfully restored to:

`C:\CriticalData`

---

## 8. Recovery Verification

After the recovery process completed, the `CriticalData` folder was checked

All three files were present:

* `EmployeeRecords.txt`
* `FinancialReport.txt`
* `SystemConfiguration.txt`

This confirmed that the deleted files had been successfully recovered from the backup and restored to their original location

---

## 9. Key Outcome

The lab successfully demonstrated a complete backup and disaster recovery workflow

The following objectives were achieved:

* Windows Server Backup was configured
* A separate backup destination was prepared
* Critical test data was created
* A backup was performed
* Accidental data loss was simulated
* Deleted files were recovered from backup
* The recovery was verified successfully

## 10. Key Learning

This lab demonstrated the importance of maintaining a separate backup destination and regularly testing recovery procedures

A successful backup alone does not guarantee recoverability. Testing the recovery process confirmed that the protected data could be restored successfully following a simulated data loss incident
