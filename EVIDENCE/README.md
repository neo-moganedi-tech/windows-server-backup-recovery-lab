# Evidence

This folder contains screenshots captured during the Windows Server Backup and Disaster Recovery Lab

The evidence documents the key stages of the backup and recovery workflow, from preparing the test data through to successfully restoring deleted files

## 01-test-data-created.png

Shows the `C:\CriticalData` folder containing the three test files created for the lab:

* `EmployeeRecords.txt`
* `FinancialReport.txt`
* `SystemConfiguration.txt`

This establishes the known-good state of the data before the simulated data loss incident

---

## 02-backup-destination.png

Shows the separate backup destination configured for Windows Server Backup

This demonstrates that backup storage was configured separately from the primary server disk

---

## 03-data loss-simulated.png

Shows the `C:\CriticalData` folder after two files were deleted:

* `EmployeeRecords.txt`
* `FinancialReport.txt`

`SystemConfiguration.txt` remained available

This represents the simulated accidental data loss scenario

---

## 04-recovery-confirmation.png

Shows the Windows Server Backup recovery process configured to restore the deleted files to their original location

This documents the recovery action before it was executed

---

## 05-data-recovery.png

Shows the `C:\CriticalData` folder after the recovery process was completed

All three files are present again, confirming that the deleted files were successfully restored from backup

## Evidence Summary

The screenshots provide a clear evidence trail of the lab:

Test Data - Backup Destination - Simulated Data Loss - Recovery - Successful Data Restoration
