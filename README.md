# Master Boot Record (MBR) and NTFS Image Analysis

## Overview

This project was developed as part of the Digital
Forensics course at the German International
University (GIU).

The project involves a digital forensic examination
of two disk images to investigate disk partition
structures, file system metadata, timestamps,
data integrity, and digital evidence.

The investigation was conducted using Active@ Disk
Editor, FTK Imager, and Autopsy.

## Project Objectives

- Examine the Master Boot Record (MBR) structure.
- Identify and analyze disk partition entries.
- Calculate partition starting and ending sectors.
- Identify unused disk areas.
- Verify forensic image integrity using SHA-256.
- Examine NTFS file system structures.
- Analyze Master File Table (MFT) metadata.
- Investigate file timestamps and attributes.
- Identify resident and non-resident data.
- Locate and extract digital evidence.
- Apply digital forensic investigation principles.

## Task 1: Master Boot Record (MBR) Analysis

### Investigation Tool

Active@ Disk Editor

### Disk Image

diskimage.vhd

### Investigation Methodology

1. Opened the virtual hard disk image using
   Active@ Disk Editor.
2. Located the Master Boot Record in sector 0.
3. Examined partition table entries using
   hexadecimal analysis.
4. Analyzed partition entries at offsets
   0x1BE and 0x1CE.
5. Identified the partition types.
6. Calculated the starting sector, ending sector,
   and total number of sectors for each partition.
7. Examined the partition layout and unused
   disk areas.

### Findings

- Two FAT32 partitions were identified.
- Partition entries were located at offsets
  0x1BE and 0x1CE.
- Partition boundaries and sector counts were
  calculated.
- The disk partition layout and unused areas
  were examined.

## Task 2: NTFS File System Analysis

### Investigation Tools

- FTK Imager
- Autopsy

### Disk Image

Emily removable disk image

### Phase 1: Data Integrity Verification

Verified the SHA-256 hash value of the forensic
disk image before conducting the investigation.

This step was performed to confirm the integrity
of the image against its reference hash.

### Phase 2: NTFS Metadata Analysis

Examined the NTFS file system metadata to
identify timestamps, file system structures,
and Master File Table information.

### Reported Metadata Findings

| Attribute | Result |
|---|---|
| Image creation timestamp | 27/10/2024 at 1:05 PM |
| Image modification timestamp | 27/10/2024 at 1:05 PM |
| Reported MFT size | 16,384 bytes |
| Identified NTFS attribute types | $10, $30, $80, $B0 |

### NTFS Attributes

| Attribute Type | Attribute Name |
|---|---|
| $10 | $STANDARD_INFORMATION |
| $30 | $FILE_NAME |
| $80 | $DATA |
| $B0 | $BITMAP |

### Phase 3: Digital Evidence Extraction

Located and extracted two image files from
the forensic disk image:

- maleware1.png
- maleware2.png

Both files were identified as containing
non-resident data, meaning their file content
was stored outside the corresponding MFT record.

The extracted files were examined as potential
digital evidence during the investigation.

## Key Features

- Digital forensic disk image examination
- Master Boot Record analysis
- Hexadecimal partition table interpretation
- FAT32 partition identification
- Disk sector calculations
- SHA-256 hash verification
- NTFS file system examination
- Master File Table analysis
- Timestamp analysis
- NTFS attribute identification
- Resident and non-resident data analysis
- Digital evidence identification and extraction

## Tools Used

| Tool | Purpose |
|---|---|
| Active@ Disk Editor | Hexadecimal disk and MBR examination |
| FTK Imager | Forensic image examination and evidence extraction |
| Autopsy | File system and digital evidence analysis |
| SHA-256 | Forensic image integrity verification |

## Key Concepts Applied

- Digital Forensics
- Computer Forensics
- Disk Image Analysis
- Master Boot Record (MBR)
- FAT32 File System
- NTFS File System
- Master File Table (MFT)
- Hexadecimal Analysis
- Cryptographic Hashing
- Data Integrity
- File System Metadata
- Timestamp Analysis
- Digital Evidence Extraction
- Chain-of-Custody Principles

## Project Outcomes

The project demonstrates practical digital forensic
investigation techniques through the examination
of disk partition structures and NTFS file system
metadata.

The investigation involved identifying partitions,
calculating disk sector boundaries, verifying image
integrity, interpreting file system attributes,
and extracting potential digital evidence.

## Skills Developed

- Digital Forensics
- Computer Forensics
- Cybersecurity
- Disk Image Analysis
- File System Analysis
- Hexadecimal Analysis
- Digital Evidence Handling
- Forensic Investigation
- Technical Documentation
- Analytical Thinking

## Project Information

- University: German International University (GIU)
- Course: Digital Forensics
- Duration: November 2024
- Project Type: Academic Project

## Ethical and Privacy Disclaimer

This project was conducted for academic and
educational purposes within an authorized
forensic investigation environment.

Only permitted and appropriately sanitized
investigation materials should be publicly shared.

Original forensic disk images, potentially sensitive
evidence, and unverified suspicious files are not
intended for public distribution.

## References

- Active@ Disk Editor
- https://www.disk-editor.org/

- Autopsy Digital Forensics
- https://www.autopsy.com/

- Microsoft NTFS Documentation
- https://learn.microsoft.com/en-us/windows/win32/fileio/master-file-table

- NIST Guide to Integrating Forensic Techniques
  into Incident Response
- https://csrc.nist.gov/pubs/sp/800/86/final
