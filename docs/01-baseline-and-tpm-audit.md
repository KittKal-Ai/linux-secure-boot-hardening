\# 01 — Baseline Operating System \& TPM 2.0 Hardware Audit



\## Objective



Establish a minimal headless Linux baseline, apply all pending security patches, inspect the storage and UEFI boot chain, and audit TPM 2.0 firmware measurements before modifying UEFI Secure Boot keys.



\## 1. Base OS Installation \& Remote Access



\- Wiped the existing OS from `/dev/nvme0n1` and installed minimal \*\*Ubuntu Server 26.04.1 LTS\*\* with OpenSSH Server enabled and zero desktop packages (no X11/Wayland).

\- Connected headlessly over SSH from the administration workstation (`ssh admin@192.168.1.50`) so all hardening steps remain reproducible over the terminal.



\## 2. System Patching \& TPM Tooling



Updated all base packages (79 total updates, including 29 security patches) and installed the TPM 2.0 inspection utilities:



```bash

sudo apt update \&\& sudo apt upgrade -y \&\& sudo apt install -y tpm2-tools

```



\## 3. Storage, Boot \& Secure Boot Baseline Audit



Inspected disk partitions, UEFI NVRAM boot entries, and factory Secure Boot state prior to making changes:



```bash

lsblk -f

efibootmgr -v

mokutil --sb-state

```



\### Baseline Findings



| Check | Command | Verified Result |

| :--- | :--- | :--- |

| \*\*Partition Layout\*\* | `lsblk -f` | 1 GB FAT32 EFI System Partition (`/boot/efi`), 1.7 GB `/boot`, and LVM `ext4` root volume (`/dev/mapper/ubuntu--vg-ubuntu--lv`, 97.87 GB; unencrypted during Layer 1 prototyping). |

| \*\*UEFI Boot Chain\*\* | `efibootmgr -v` | Default factory Ubuntu entry (`Boot0007`) pointing to `\\EFI\\ubuntu\\shimx64.efi`, alongside unused PXE and USB boot entries. |

| \*\*Secure Boot State\*\* | `mokutil --sb-state` | `SecureBoot enabled` (factory HP/Microsoft keys active). |



\## 4. TPM 2.0 \& Option ROM Safety Verification



Before clearing third-party Microsoft and OEM Secure Boot keys, verified that no PCIe, GPU, or Thunderbolt hardware relied on Microsoft-signed Option ROM drivers during POST (which can cause a permanent black screen once third-party keys are removed).



\### Verify Kernel TPM Device Nodes



```bash

ls -l /dev/tpm\*

```



\- Confirmed both `/dev/tpm0` (raw device) and `/dev/tpmrm0` (in-kernel resource manager) were present and active.



\### Decode Binary BIOS Event Log



```bash

sudo tpm2\_eventlog /sys/kernel/security/tpm0/binary\_bios\_measurements

```



\- Inspected measurements across both \*\*SHA-1\*\* and \*\*SHA-256\*\* PCR banks.

\- \*\*PCR 2 (External Option ROM Code):\*\* Contained only `EV\_SEPARATOR`, confirming zero third-party PCIe/GPU/Thunderbolt Option ROM drivers execute during boot. Clearing factory keys was verified safe.

\- \*\*PCR 7 (Secure Boot Policy \& Certificates):\*\* Recorded baseline factory certificate measurements prior to owner key enrollment.

