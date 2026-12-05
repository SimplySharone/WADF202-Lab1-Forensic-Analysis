# WADF202 – Computer and Digital Forensics
## Lab 1: Digital Forensics Case Handling, Autopsy and Sleuth Kit Analysis

**International Cybersecurity and Digital Forensics Academy (ICDFA)**

---

## Contents

1. [Student Information](#1-student-information)
2. [Assignment Overview](#2-assignment-overview)
3. [Laboratory Environment](#3-laboratory-environment)
4. [Workspace and Environment Preparation](#4-workspace-and-environment-preparation) – Evidence 1–2
5. [Evidence Acquisition and Identification](#5-evidence-acquisition-and-identification) – Evidence 3
6. [Cryptographic Hash Verification](#6-cryptographic-hash-verification) – Evidence 4–5
7. [Chain of Custody](#7-chain-of-custody) – Evidence 6
8. [Sleuth Kit Forensic Examination](#8-sleuth-kit-forensic-examination) – Evidence 7–15
9. [Autopsy Case Management and Analysis](#9-autopsy-case-management-and-analysis) – Evidence 16–23
10. [Post-Analysis Integrity Verification](#10-post-analysis-integrity-verification) – Evidence 24
11. [Evidence Register](#11-evidence-register)
12. [Preliminary Forensic Findings](#12-preliminary-forensic-findings)
13. [Forensic Integrity and Evidence Handling](#13-forensic-integrity-and-evidence-handling)
14. [Conclusion](#14-conclusion)
15. [Repository Structure](#15-repository-structure)

---

## 1. Student Information

| Field | Details |
|---|---|
| Student Name | Sharon Omowumi |
| Course Code | WADF202 |
| Course | Computer and Digital Forensics |
| Practical Assignment | Lab 1 – Digital Forensics Case Handling, Autopsy and Sleuth Kit Analysis |
| Operating System | Kali Linux |
| Virtualisation Platform | Oracle VirtualBox |
| Forensic Analysis Tools | Autopsy 2.24, Sleuth Kit 4.14.0 |
| Evidence Image | Ch01InChap01.dd |
| Case Name | WADF202_Lab1 |
| Host Name | SharonKali-Lab |
| Investigator Name (Autopsy) | Sharon_Omowumi |
| Submission Date | 05 December 2026 |

---

## 2. Assignment Overview

This practical laboratory exercise demonstrates the application of digital forensic procedures in the examination of a forensic disk image.

The investigation involves preserving the original evidence, verifying its integrity using cryptographic hashes, examining its filesystem structure, identifying files and deleted entries, and documenting findings using forensic analysis tools.

The examination uses the authorised training image `Ch01InChap01.dd`, supplied as part of the laboratory assignment.

The primary objectives are:

- Establish a structured digital forensic evidence workspace.
- Preserve the original forensic image.
- Calculate and document MD5 and SHA-256 hashes.
- Identify the image format and filesystem.
- Examine the image using Sleuth Kit.
- Create a forensic case and host in Autopsy.
- Identify existing and deleted files.
- Recover relevant files where possible.
- Conduct keyword searches and examine file metadata.
- Tag and document relevant forensic evidence.
- Produce a professional forensic examination report.

---

## 3. Laboratory Environment

| Component | Description |
|---|---|
| Host Machine | Windows computer |
| Virtualisation | Oracle VirtualBox |
| Guest Operating System | Kali Linux (hostname `sharonkali-lab`) |
| Forensic Image Format | Raw DD image |
| Image Name | Ch01InChap01.dd |
| Filesystem | FAT12 |
| Autopsy Version | 2.24 (shown on the Autopsy Forensic Browser start page) |
| Sleuth Kit Version | 4.14.0 (confirmed with `mmls -V`) |
| Hashing Utilities | md5sum, sha256sum |

### 3.1 Forensic Tools

| Tool | Purpose |
|---|---|
| Autopsy | Graphical forensic examination and case management |
| Sleuth Kit | Filesystem and disk image analysis |
| img_stat | Identifies image format and size |
| mmls | Examines partition layout |
| fsstat | Displays filesystem information |
| fls | Lists files and directory entries |
| istat | Examines metadata structures |
| icat | Extracts file content using metadata addresses |
| blkcat | Displays filesystem data units |
| blkls | Extracts unallocated filesystem data |
| tsk_recover | Recovers files from filesystem images |
| md5sum / sha256sum | Calculate MD5 and SHA-256 hashes |

---

## 4. Workspace and Environment Preparation

### 4.1 Evidence Workspace Structure

A dedicated forensic workspace was created in the Kali Linux home directory.

```bash
mkdir -p ~/WADF202_Lab1/{01_Original_Evidence,02_Working_Analysis,03_Recovered_Evidence,04_Autopsy_Case,05_Screenshots,06_Command_Logs,07_Reports,08_Submission}
```

```text
WADF202_Lab1/
├── 01_Original_Evidence/
│   └── Ch01InChap01.dd
├── 02_Working_Analysis/
├── 03_Recovered_Evidence/
├── 04_Autopsy_Case/
├── 05_Screenshots/
├── 06_Command_Logs/
│   └── original_hashes.txt
├── 07_Reports/
│   └── chain_of_custody.txt
└── 08_Submission/
```

The `tree` command listed the eight sub-directories (9 directories in total including the root).

**Forensic handling note:** The original image is retained separately from the working analysis and recovery directories. Analysis is performed against the preserved source image, and generated outputs are stored separately.

#### Evidence 1 – Forensic Workspace Creation

<img width="1363" height="779" alt="EVID-001_Forensic_Workspace" src="https://github.com/user-attachments/assets/5fea3030-cd97-48f5-a0c0-17e24e48829b" />


*Figure 1: Creation and organisation of the forensic evidence workspace.*

### 4.2 Tool and Environment Verification

Before the examination began, the following checks were performed:

- `mmls -V` returned **The Sleuth Kit ver 4.14.0**.
- `which` confirmed that `img_stat`, `fsstat`, `fls`, `istat`, `icat`, `blkcat`, `blkls` and `tsk_recover` are installed in `/usr/bin/`.
- `which` confirmed that `md5sum` and `sha256sum` are installed in `/usr/bin/`.
- `df -h ~` showed 51 GB available on `/dev/sda1` (33% used).
- `autopsy --version` is not a valid flag; Autopsy printed its usage text. The version (2.24) was instead confirmed from the Autopsy Forensic Browser start page (Evidence 16).

#### Evidence 2 – Tool and Environment Verification

<img width="1365" height="943" alt="EVID-002_Tool_Verification" src="https://github.com/user-attachments/assets/f7f8db08-d041-4146-a8ac-b2986edf270e" />


*Figure 2: Verification of the Sleuth Kit version, tool paths, free disk space and hashing utilities.*

---

## 5. Evidence Acquisition and Identification

The authorised training image was downloaded from the instructor-provided source and stored at:

```text
/home/kali/WADF202_Lab1/01_Original_Evidence/Ch01InChap01.dd
```

`ls -lh` listed the file as 1.5M with a timestamp of 5 December, 14:03. The `file` command reported:

> DOS/MBR boot sector, OEM-ID `,'k0nIHC`, root entries 224, sectors 2880 (volumes ≤ 32 MB), sectors/FAT 9, sectors/track 18, FAT (12 bit by descriptor+sectors)

### 5.1 Image File Information

| Property | Observed Result |
|---|---|
| Image Name | Ch01InChap01.dd |
| Image Format | Raw |
| File Size | 1,474,560 bytes (1.5M in `ls -lh`) |
| Sector Size | 512 bytes |
| Total Sectors | 2,880 |
| Identified Filesystem | FAT12 |
| Image Type | Floppy-disk-sized raw image |

#### Evidence 3 – Evidence Image Identification

<img width="1365" height="941" alt="EVID-003_Evidence_Image_Identification" src="https://github.com/user-attachments/assets/da9cfcc5-3460-4efc-9b72-d8787f6dca2c" />


*Figure 3: Identification of the forensic image using `ls -lh` and `file`.*

---

## 6. Cryptographic Hash Verification

Hashes were calculated before analysis to establish an integrity reference.

```bash
md5sum 01_Original_Evidence/Ch01InChap01.dd
sha256sum 01_Original_Evidence/Ch01InChap01.dd
md5sum 01_Original_Evidence/Ch01InChap01.dd > 06_Command_Logs/original_hashes.txt
sha256sum 01_Original_Evidence/Ch01InChap01.dd >> 06_Command_Logs/original_hashes.txt
cat 06_Command_Logs/original_hashes.txt
```

### 6.1 Original Evidence Hashes

| Algorithm | Original Image Hash |
|---|---|
| MD5 | `a117773bcf1fc88ec0ab8e0a349fbbcb` |
| SHA-256 | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |

The values were saved to `06_Command_Logs/original_hashes.txt`. The hashes were calculated a second time after the chain-of-custody record was created (Evidence 6), and both calculations gave identical values.

#### Evidence 4 – MD5 Hash Calculation

<img width="1360" height="946" alt="EVID-004_MD5_Hash" src="https://github.com/user-attachments/assets/b2338275-863a-4857-827f-42764467f3d8" />


*Figure 4: MD5 hash calculation for the original forensic image.*

#### Evidence 5 – SHA-256 Hash Calculation

<img width="1360" height="946" alt="EVID-004_MD5_Hash" src="https://github.com/user-attachments/assets/60bf008d-d665-4eb2-b915-9c64ea24b953" />


*Figure 5: SHA-256 hash calculation and the saved `original_hashes.txt` file.*

---

## 7. Chain of Custody

A chain-of-custody record was created and saved as `07_Reports/chain_of_custody.txt`. It records:

| Field | Value |
|---|---|
| Examiner | Sharon Omowumi |
| Institution | International Cybersecurity and Digital Forensics Academy |
| Evidence ID | EVID-001 |
| Description | Authorised training forensic disk image |
| Filename | Ch01InChap01.dd |
| Source | Instructor-provided Dropbox training download |
| Date received/downloaded | 05 December 2026 |
| Recorded download time | 14:03 (+0100) |
| File size | 1,474,560 bytes |
| Format / filesystem | Raw DD image / FAT12 |
| Storage location | `/home/kali/WADF202_Lab1/01_Original_Evidence/Ch01InChap01.dd` |
| MD5 | `a117773bcf1fc88ec0ab8e0a349fbbcb` |
| SHA-256 | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |

**Evidence handling:** original image preserved in a dedicated directory; not to be modified; examination and recovery outputs stored separately; hashes calculated before forensic analysis.

**Transfer 1:** from the ICDFA authorised training evidence source to the student forensic examiner (Sharon Omowumi), 05 December 2026, for authorised laboratory examination, by download of the instructor-provided training image. No subsequent transfers were recorded at initial acquisition.

> The custody record uses the identifier `EVID-001` for the image itself. This is separate from the screenshot identifiers in this report (Evidence 1–24), which only label figures.

#### Evidence 6 – Chain-of-Custody Documentation

<img width="1376" height="947" alt="EVID-006_Chain_of_Custody" src="https://github.com/user-attachments/assets/91a35f81-9a71-48d4-84ae-d6e77a4899b9" />


*Figure 6: Chain-of-custody record, followed by the repeated MD5 and SHA-256 calculations.*

---

## 8. Sleuth Kit Forensic Examination

### 8.1 Image Statistics – img_stat

```bash
img_stat /home/kali/WADF202_Lab1/01_Original_Evidence/Ch01InChap01.dd
```

| Property | Result |
|---|---|
| Image Type | raw |
| Size in bytes | 1474560 |
| Sector size | 512 |

#### Evidence 7 – Image Statistics

<img width="1348" height="880" alt="EVID-007_img_stat" src="https://github.com/user-attachments/assets/bf696f70-8e87-434b-ad7c-955b48174ca6" />


*Figure 7: Image statistics from `img_stat`.*

### 8.2 Partition Analysis – mmls

```bash
mmls /home/kali/WADF202_Lab1/01_Original_Evidence/Ch01InChap01.dd
```

`mmls` returned no partition entries. This is consistent with a filesystem image that begins directly at sector 0 rather than a partitioned disk image.

#### Evidence 8 – Partition Layout Examination

<img width="1348" height="880" alt="EVID-008_mmls_Partition_Analysis" src="https://github.com/user-attachments/assets/a837a2c5-118c-4d6e-960d-f4863d59e479" />


*Figure 8: `mmls` produced no partition table output.*

### 8.3 Filesystem Statistics – fsstat

```bash
fsstat /home/kali/WADF202_Lab1/01_Original_Evidence/Ch01InChap01.dd
```

| Property | Result |
|---|---|
| Filesystem Type | FAT12 |
| OEM Name | `,'k0nIHC` |
| Volume ID | 0x0 |
| Volume Label (boot sector / root directory) | Empty |
| Sectors before file system | 0 |
| Total range | 0–2879 |
| Reserved / boot sector | 0 |
| FAT 0 | Sectors 1–9 |
| FAT 1 | Sectors 10–18 |
| Data area | Sectors 19–2879 |
| Root directory | Sectors 19–32 |
| Cluster area | Sectors 33–2879 |
| Metadata range | 2–45782 |
| Root directory metadata address | 2 |
| Sector size / cluster size | 512 / 512 bytes |
| Total cluster range | 2–2848 |

**FAT contents reported by `fsstat`:**

| Sector range | Length | End |
|---|---|---|
| 33–236 | 204 sectors | EOF |
| 285–311 | 27 sectors | EOF |

These two chains correspond to the two non-deleted files: 204 × 512 = 104,448 bytes (`Client Info.mdb`) and 27 × 512 = 13,824 bytes (`Income.xls`), matching the sizes in the directory listing.

#### Evidence 9 – Filesystem Statistics

<img width="1348" height="880" alt="EVID-009_fsstat_FAT12" src="https://github.com/user-attachments/assets/2632fd37-6870-4e6a-b560-e30d429ffed1" />


*Figure 9: FAT12 filesystem structure identified using `fsstat`.*

### 8.4 File and Directory Listing – fls

An asterisk (`*`) marks a deleted entry.

```bash
fls -f fat -o 0 /home/kali/WADF202_Lab1/01_Original_Evidence/Ch01InChap01.dd
fls -f fat -r -d -o 0 /home/kali/WADF202_Lab1/01_Original_Evidence/Ch01InChap01.dd
```

**Root directory listing:**

| Type | Status | Metadata address | Name |
|---|---|---|---|
| r/r | Allocated | 5 | Client Info.mdb |
| r/r | **Deleted** | 8 | Billing Letter.doc |
| r/r | **Deleted** | 11 | confirmation.txt |
| r/r | Allocated | 13 | Income.xls |
| r/r | **Deleted** | 15 | letter1.txt |
| r/r | **Deleted** | 17 | Regrets.doc |
| v/v | Virtual | 45779 | $MBR |
| v/v | Virtual | 45780 | $FAT1 |
| v/v | Virtual | 45781 | $FAT2 |
| V/V | Virtual | 45782 | $OrphanFiles |

#### Evidence 10 – Filesystem Directory Listing

<img width="1413" height="944" alt="EVID-010_fls_File_Listing" src="https://github.com/user-attachments/assets/a1b65f6a-73a2-4583-a9e4-3daf7a46065d" />


*Figure 10: Directory entries listed with `fls` (first command in the screenshot).*

**Deleted-only listing (`fls -r -d`):** four entries – `Billing Letter.doc` (8), `confirmation.txt` (11), `letter1.txt` (15) and `Regrets.doc` (17).

#### Evidence 11 – Deleted File Listing

<img width="1413" height="944" alt="EVID-011_fls_Deleted_Files" src="https://github.com/user-attachments/assets/ae2a1179-12ee-4804-b048-ecd84fcd279e" />


*Figure 11: Deleted entries listed with `fls -r -d` (second command in the screenshot).*

### 8.5 Metadata Examination – istat

**Status: Pending.** Planned: `istat` on inodes 5 (allocated), 8 and 17 (deleted).

#### Evidence 12 – File Metadata Examination



### 8.6 File Content Extraction – icat

**Status: Pending.** Planned: `icat` on inodes 11 and 15, output to `03_Recovered_Evidence/`.

#### Evidence 13 – File Content Extraction

*Figure 13: To be added (`EVID-013_icat_File_Extraction.png`).*

### 8.7 Filesystem Data Examination – blkls and blkcat

**Status: Pending.** Planned: `blkls` to extract unallocated data to `02_Working_Analysis/`, and `blkcat` on a data unit taken from the `istat` output.

#### Evidence 14 – Filesystem Data Examination

*Figure 14: To be added (`EVID-014_blkcat_blkls_Analysis.png`).*

### 8.8 File Recovery – tsk_recover

**Status: Pending.** Planned: `tsk_recover` to `03_Recovered_Evidence/`.

#### Evidence 15 – Recovered Files

*Figure 15: To be added (`EVID-015_tsk_recover.png`).*

---

## 9. Autopsy Case Management and Analysis

Autopsy was launched from Kali Linux with the `autopsy` command and accessed in Firefox at `http://localhost:9999/autopsy`.

### 9.1 Autopsy Start Page

The start page identified the application as **Autopsy Forensic Browser 2.24**. Firefox displayed a warning that JavaScript is enabled; Autopsy does not need JavaScript, and the warning is a security recommendation.

#### Evidence 16 – Autopsy Start Page

<img width="988" height="630" alt="Screenshot 2026-12-05 142806" src="https://github.com/user-attachments/assets/d6aad389-0c83-4f75-9aeb-f288362954be" />


*Figure 16: Autopsy Forensic Browser 2.24 with Open Case, New Case and Help options.*

### 9.2 Autopsy Case Creation

| Item | Value |
|---|---|
| Case name | WADF202_Lab1 |
| Host name | SharonKali-Lab |
| Investigator | Sharon_Omowumi |
| Host directory | `/var/lib/autopsy/WADF202_Lab1/SharonKali-Lab/` |
| Configuration file | `/var/lib/autopsy/WADF202_Lab1/SharonKali-Lab/host.aut` |

Autopsy then required an image file to be imported for the host.

#### Evidence 17 – Autopsy Case and Host Creation

<img width="994" height="750" alt="Screenshot 2026-12-05 142831" src="https://github.com/user-attachments/assets/56d1fd79-afea-40a2-9ff4-220ab13acc04" />


*Figure 17: Host `SharonKali-Lab` added to case `WADF202_Lab1`.*

### 9.3 Evidence Image Import and Filesystem Configuration

The "Add a New Image" page was completed as follows:

| Setting | Value |
|---|---|
| Location | `/home/kali/WADF202_Lab1/01_Original_Evidence/` + `Ch01InChap01.dd` |
| Type | Disk (initial selection) |
| Import method | Copy |

The **Copy** method places a copy in the Autopsy evidence locker so the original image is not touched.

Autopsy could not determine the volume system type for the image as a disk image and asked for it to be selected or reclassified as a **volume image**. This is consistent with the Sleuth Kit results, which showed a FAT12 filesystem starting at sector 0 and no partition table (Evidence 8 and 9). After import, the volume was available in Autopsy as `vol1`, displayed as `C:/`.

#### Evidence 18 – Autopsy Image Configuration and Import

<img width="841" height="515" alt="Screenshot 2026-12-05 143522" src="https://github.com/user-attachments/assets/5f647667-616e-480d-855e-18a015f34587" />


*Figure 18: "Add a New Image" page (Disk type, Copy import method).*

### 9.4 Autopsy File Examination

The root directory (`C:/`) of the volume was examined in File Analysis mode.

| Del | Name | Written | Accessed | Created | Size | Meta |
|---|---|---|---|---|---|---|
| | $FAT1 | 0000-00-00 (virtual) | – | – | 4608 | 45780 |
| | $FAT2 | 0000-00-00 (virtual) | – | – | 4608 | 45781 |
| | $MBR | 0000-00-00 (virtual) | – | – | 512 | 45779 |
| ✔ | Billing Letter.doc | 2005-12-09 06:50:28 (CET) | 2005-12-09 00:00:00 | 2005-12-09 06:59:05 | 24064 | 8 |
| | Client Info.mdb | 2005-12-09 06:53:58 (CET) | 2005-12-09 00:00:00 | 2005-12-09 06:59:01 | 104448 | 5 |
| ✔ | confirmation.txt | 2005-12-09 06:52:58 (CET) | 2005-12-09 00:00:00 | 2005-12-09 06:59:06 | 227 | 11 |
| | Income.xls | 2005-12-09 06:52:18 (CET) | 2005-12-09 00:00:00 | 2005-12-09 06:59:07 | 13824 | 13 |
| ✔ | letter1.txt | 2005-12-09 06:51:50 (CET) | 2005-12-09 00:00:00 | 2005-12-09 06:59:09 | 121 | 15 |
| ✔ | Regrets.doc | 2005-12-09 06:50:52 (CET) | 2005-12-09 00:00:00 | 2005-12-09 06:59:09 | 23552 | 17 |

**Observations:**

- The Autopsy listing matches the Sleuth Kit `fls` output: the same six files with the same metadata addresses and sizes.
- Autopsy showed "Error Parsing File (Invalid Characters?)" for the `$OrphanFiles` virtual entry (V/V 45782). The six real files listed normally.
- All file timestamps fall on 9 December 2005 (displayed in CET).

#### Evidence 19 – Autopsy File Listing

![Autopsy file listing](05_Screenshots/EVID-019_Autopsy_File_Listing.png)

*Figure 19: Autopsy File Analysis view of `C:/` for case `WADF202_Lab1`, host `SharonKali-Lab`, investigator `Sharon_Omowumi`, volume `vol1`.*

### 9.5 Deleted File Examination

Autopsy flags deleted entries with a tick in the **Del** column and shows them in red. It marked four files as deleted: `Billing Letter.doc` (meta 8, 24,064 bytes), `confirmation.txt` (meta 11, 227 bytes), `letter1.txt` (meta 15, 121 bytes) and `Regrets.doc` (meta 17, 23,552 bytes). This agrees with the Sleuth Kit `fls -r -d` result (Evidence 11).

#### Evidence 20 – Autopsy Deleted Files

<img width="1863" height="775" alt="Screenshot 2026-12-05 180709" src="https://github.com/user-attachments/assets/972f7b96-2f43-41b1-8a9a-f2850e760fb6" />


*Figure 20: Deleted files (ticked and shown in red) in the Autopsy root directory listing.*

### 9.6 Keyword Search

**Status: Pending.**

#### Evidence 21 – Keyword Search

*Figure 21: To be added (`EVID-021_Keyword_Search.png`).*

### 9.7 Evidence Tagging

**Status: Pending.**

#### Evidence 22 – Evidence Tagging

*Figure 22: To be added (`EVID-022_Evidence_Tagging.png`).*

### 9.8 Autopsy Report Generation

**Status: Pending.**

#### Evidence 23 – Autopsy Report

*Figure 23: To be added (`EVID-023_Autopsy_Report.png`).*

---

## 10. Post-Analysis Integrity Verification

**Status: Pending.** After the analysis is complete, the MD5 and SHA-256 of the original image will be recalculated and compared with the reference values in Section 6.1.

#### Evidence 24 – Post-Analysis Hash Verification

*Figure 24: To be added (`EVID-024_Post_Analysis_Hash_Verification.png`).*

---

## 11. Evidence Register

| Evidence ID | Section | Evidence Description | Status |
|---|---|---|---|
| EVID-001 | 4.1 | Forensic workspace creation | Attached |
| EVID-002 | 4.2 | Tool and environment verification | Attached |
| EVID-003 | 5 | Evidence image identification | Attached |
| EVID-004 | 6 | MD5 hash calculation | Attached |
| EVID-005 | 6 | SHA-256 hash calculation | Attached |
| EVID-006 | 7 | Chain-of-custody documentation | Attached |
| EVID-007 | 8.1 | img_stat image information | Attached |
| EVID-008 | 8.2 | mmls partition analysis | Attached |
| EVID-009 | 8.3 | fsstat filesystem information | Attached |
| EVID-010 | 8.4 | fls directory listing | Attached |
| EVID-011 | 8.4 | fls deleted file listing | Attached |
| EVID-012 | 8.5 | istat metadata examination | Pending |
| EVID-013 | 8.6 | icat file extraction | Pending |
| EVID-014 | 8.7 | blkcat and blkls examination | Pending |
| EVID-015 | 8.8 | tsk_recover file recovery | Pending |
| EVID-016 | 9.1 | Autopsy start page (version 2.24) | Attached |
| EVID-017 | 9.2 | Autopsy case and host creation | Attached |
| EVID-018 | 9.3 | Autopsy image configuration and import | Attached |
| EVID-019 | 9.4 | Autopsy file listing | Attached |
| EVID-020 | 9.5 | Autopsy deleted files | Attached |
| EVID-021 | 9.6 | Autopsy keyword search | Pending |
| EVID-022 | 9.7 | Autopsy evidence tagging | Pending |
| EVID-023 | 9.8 | Autopsy report | Pending |
| EVID-024 | 10 | Post-analysis hash verification | Pending |

---

## 12. Preliminary Forensic Findings

1. The supplied evidence file is a raw DD image of 1,474,560 bytes (1.44 MB floppy-disk size) with 512-byte sectors.
2. Sleuth Kit identified the filesystem as FAT12, starting at sector 0; `mmls` returned no partition entries.
3. MD5 `a117773bcf1fc88ec0ab8e0a349fbbcb` and SHA-256 `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` were recorded and re-calculated with identical results.
4. The root directory contains six file entries: `Client Info.mdb`, `Billing Letter.doc`, `confirmation.txt`, `Income.xls`, `letter1.txt` and `Regrets.doc`.
5. Four of the six (`Billing Letter.doc`, `confirmation.txt`, `letter1.txt`, `Regrets.doc`) are marked as deleted by both `fls` and Autopsy.
6. Only `Client Info.mdb` and `Income.xls` have allocated FAT chains (204 and 27 sectors), matching their directory sizes.
7. An Autopsy case (`WADF202_Lab1`) and host (`SharonKali-Lab`) were created and the image was imported as a volume (`vol1`, `C:/`).

**Important:** These findings describe the filesystem structure and directory entries only. No conclusion about the content of the deleted files, their recoverability or their investigative significance should be drawn until metadata examination, extraction, recovery, keyword search and tagging have been completed and verified.

---

## 13. Forensic Integrity and Evidence Handling

- The original evidence image was preserved in its own directory.
- Cryptographic hashes were calculated before analysis and re-calculated with identical results.
- Autopsy imported the image using the **Copy** method, leaving the original untouched.
- Analysis outputs were organised in separate directories.
- Evidence handling was documented in a chain-of-custody record.
- Findings are based on observed command outputs and forensic tool results.
- Screenshots were retained to support the report.

The hashes in this README are the reference values for any later verification.

---

## 14. Conclusion

This exercise demonstrates the initial stages of a digital forensic investigation using Kali Linux, Autopsy and Sleuth Kit. The training image was preserved and its integrity documented with MD5 and SHA-256 hashes. Its filesystem was identified as FAT12, and both Sleuth Kit and Autopsy listed six root-directory files, four of which are marked as deleted, with consistent names, sizes and metadata addresses.

The remaining steps (metadata examination, content extraction, recovery, keyword search, tagging, report generation and final hash verification) are listed as pending in the evidence register. Final conclusions will be based on verified findings once those steps are complete.

---

## 15. Repository Structure

```text
WADF202-Lab1-Forensic-Analysis/
├── README.md
├── 05_Screenshots/
│   ├── EVID-001_Forensic_Workspace.png
│   ├── EVID-002_Tool_Verification.png
│   ├── EVID-003_Evidence_Image_Identification.png
│   ├── EVID-004_MD5_Hash.png
│   ├── EVID-005_SHA256_Hash.png
│   ├── EVID-006_Chain_of_Custody.png
│   ├── EVID-007_img_stat.png
│   ├── EVID-008_mmls_Partition_Analysis.png
│   ├── EVID-009_fsstat_FAT12.png
│   ├── EVID-010_fls_File_Listing.png
│   ├── EVID-011_fls_Deleted_Files.png
│   ├── EVID-016_Autopsy_Start_Page.png
│   ├── EVID-017_Autopsy_Case_Creation.png
│   ├── EVID-018_Autopsy_Image_Configuration.png
│   ├── EVID-019_Autopsy_File_Listing.png
│   └── EVID-020_Autopsy_Deleted_Files.png
├── 06_Command_Logs/
│   └── original_hashes.txt
├── 07_Reports/
│   └── chain_of_custody.txt
├── 03_Recovered_Evidence/
└── 08_Submission/
    └── Final_Forensic_Report.pdf
```

*The original DD evidence image should not be uploaded to a public GitHub repository unless the instructor explicitly authorises it.*

---

**End of Laboratory Documentation**

**Prepared by:** Sharon Omowumi  
**Institution:** International Cybersecurity and Digital Forensics Academy (ICDFA)  
**Course:** WADF202 – Computer and Digital Forensics
