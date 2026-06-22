# windows-server-raid1-simulation
Windows Server RAID 1 volume configuration, disk failure simulation, and data recovery documentation.
# Windows Server RAID 1 Implementation & Fault Tolerance Simulation

## Project Overview
This project demonstrates the implementation of a **RAID 1 (Mirroring)** volume within a virtualized **Windows Server** environment using Oracle VM VirtualBox. The core objective is to design a storage system with high fault tolerance, simulate a critical hardware failure (disk disconnection), and execute data recovery procedures without losing operational integrity.

Additionally, this repository includes an advanced data recovery analysis utilizing specialized software to recover accidentally formatted or deleted partitions.

---

## Environment Setup
* **Operating System:** Windows Server (Virtual Machine)
* **Hypervisor:** Oracle VM VirtualBox
* **Storage Configuration:** * 1 x System Disk (OS Installation)
  * 2 x Dynamically allocated Virtual Hard Disks (VHDs) dedicated to the RAID 1 array.

---

## Step-by-Step Implementation

### 1. Disk Initialization and Storage Provisioning
Before deploying the mirror volume, the newly added virtual disks were brought online and initialized within the Windows Server Disk Management utility.
* **Partition Style:** GPT / MBR initialization based on server standards.

`<img width="1366" height="727" alt="WhatsApp Image 2026-06-16 at 7 51 18 PM" src="https://github.com/user-attachments/assets/0940165a-f218-4218-b58d-97f0ae2becf8" />

`

### 2. Creating the RAID 1 (Mirrored) Volume
A new Mirrored Volume was provisioned across both independent virtual drives. This ensures synchronous data replication; every write operation is executed on both disks simultaneously.

`<img width="1366" height="727" alt="WhatsApp Image 2026-06-16 at 7 52 03 PM" src="https://github.com/user-attachments/assets/129598e8-71cc-413f-8efa-43637b1a1db2" />

`

---

## Hardware Failure Simulation & Disaster Recovery

### 1. Simulating the Disk Failure
To test the architecture's resilience, one of the active disks in the RAID 1 array was forcefully disconnected (simulating a physical drive burnout or cable failure), shifting its status to **Missing / Offline**.

`<img width="1366" height="725" alt="WhatsApp Image 2026-06-16 at 8 05 35 PM" src="https://github.com/user-attachments/assets/b9ea10f2-46af-4ce5-aad1-9c1e40dd2cc2" />

`

### 2. System Behavior & Integrity Check
Despite the severe hardware degradation, the volume remained accessible, and the data inside the drive suffered zero corruption or loss. The server maintained full operational continuity, verifying the success of the RAID 1 design.

### 3. Volume Restoration (Re-syncing)
Once a replacement drive was provisioned, the mirror was successfully rebuilt by triggering the **"Remove Mirror"** and **"Add Mirror"** sequence (or activating the replacement drive), forcing Windows Server to re-synchronize the data blocks across the new array.

---

## Bonus: Forensic Data Recovery Analysis
As part of the systems administration scope, a scenario involving accidental data erasure on a storage partition was analyzed. Using advanced data recovery utilities, a deep sector scan was performed to safely extract and restore lost directory trees.

`<img width="1366" height="731" alt="WhatsApp Image 2026-06-16 at 8 11 44 PM" src="https://github.com/user-attachments/assets/4a669b94-6d4c-4fc2-952e-d4a401df2efb" />

`

* **Key Takeaway:** Understanding file system structures (NTFS/FAT32) allows IT Administrators to mitigate human errors and execute emergency data salvage protocols effectively.
