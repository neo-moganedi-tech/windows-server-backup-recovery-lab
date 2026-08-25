# Incident Report: Simulated Data Loss and Recovery

## Incident Title

Critical Files Accidentally Deleted

## Environment

* **Server:** WIN-SRV-BACKUP1
* **Operating System:** Windows Server 2022
* **Affected Location:** `C:\CriticalData`
* **Recovery Tool:** Windows Server Backup

---

## 1. Incident Description

A simulated data-loss incident was performed to test the effectiveness of the configured backup and recovery process

Two critical files were deliberately deleted from the `C:\CriticalData` directory:

* `EmployeeRecords.txt`
* `FinancialReport.txt`

The Recycle Bin was then emptied to simulate a situation where the files could not be restored through normal file recovery methods

---

## 2. Impact

The simulated incident resulted in the loss of two files containing critical test data

The following file remained unaffected:

* `SystemConfiguration.txt`

The objective was to determine whether the deleted files could be successfully restored from the available backup

---

## 3. Investigation and Recovery

The following recovery process was performed:

1. Opened 'Windows Server Backup'
2. Selected the 'Recover' option
3. Selected the available backup created before the data-loss simulation
4. Chose 'Files and folders' as the recovery type
5. Navigated to `C:\CriticalData`
6. Selected the deleted files for recovery
7. Selected 'Original location' as the recovery destination
8. Confirmed the recovery operation
9. Started the recovery process

---

## 4. Root Cause

The root cause of the simulated incident was the deliberate deletion of:

* `EmployeeRecords.txt`
* `FinancialReport.txt`

This represented an accidental user deletion scenario

---

## 5. Corrective Action

The deleted files were restored using Windows Server Backup

The recovery operation returned both files to their original location:

`C:\CriticalData`

---

## 6. Verification

Following the recovery, the `C:\CriticalData` folder was checked

The following files were present:

* `EmployeeRecords.txt`
* `FinancialReport.txt`
* `SystemConfiguration.txt`

This confirmed that the recovery was successful

---

## 7. Resolution

**Status: Resolved**

The simulated data-loss incident was successfully resolved by restoring the deleted files from the available backup

---

## 8. Lessons Learned

This incident demonstrated that backups are only valuable if data can be successfully recovered when needed

The lab reinforced the importance of:

* Maintaining separate backup storage
* Protecting critical data
* Testing recovery procedures
* Verifying restored data after recovery
* Documenting incidents and corrective actions
