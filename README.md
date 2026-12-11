\# Hardened Linux Server Runbook: Owner-Controlled UEFI Secure Boot \& Direct UKI



Production-style engineering runbook documenting the hardening of a headless minimal Ubuntu Server host with key-only SSH, an owner-controlled UEFI Secure Boot root of trust, direct Unified Kernel Image (UKI) boot, and active Linux Kernel Lockdown.



\## Threat Model \& Security Goals



\- \*\*Eliminate third-party boot trust:\*\* Replace factory OEM and Microsoft UEFI certificates with an owner-controlled `PK` -> `KEK` -> `db` key hierarchy so the motherboard executes only locally signed kernels.

\- \*\*Shrink the boot attack surface:\*\* Bypass `shimx64.efi`, MOK, and GRUB by booting a single Authenticode-signed Unified Kernel Image (`.efi`) directly from UEFI NVRAM with a locked kernel command line.

\- \*\*Enforce Ring 0 integrity:\*\* Boot into Linux Kernel Lockdown (`integrity` mode) to block unsigned kernel modules and direct kernel memory modification.

\- \*\*Eliminate SSH credential brute-forcing:\*\* Enforce Ed25519 key-only authentication over a minimal headless OS with no desktop environment.

\- \*\*Maintain offline key hygiene:\*\* Store private UEFI signing keys (`.key`) strictly offline and remove them from the target host after enrollment.



\## System \& Hardware Baseline (Sanitized)



| Component | Configuration |

| :--- | :--- |

| \*\*Platform\*\* | HP ZBook 14u G6 (Headless Server) |

| \*\*Operating System\*\* | Minimal Ubuntu Server 26.04.1 LTS (no X11/Wayland) |

| \*\*Kernel\*\* | `7.0.0-44-generic` |

| \*\*Storage Layout\*\* | 256 GB NVMe SSD — 1 GB FAT32 ESP (`/boot/efi`), 1.7 GB `/boot`, LVM ext4 root |

| \*\*Security Hardware\*\* | Discrete TPM 2.0 (`/dev/tpm0`, `/dev/tpmrm0`), UEFI Secure Boot |

| \*\*Admin Interface\*\* | Headless SSH (`admin@ubuntu-server`, `192.168.1.50` placeholder) |



\## Verified Security State



\- \*\*UEFI Secure Boot:\*\* `SecureBoot enabled` (`mokutil --sb-state`)

\- \*\*Kernel Lockdown:\*\* `none \[integrity] confidentiality` (`/sys/kernel/security/lockdown`)

\- \*\*TPM 2.0 Option ROM Audit:\*\* Verified `PCR 2` contains only `EV\_SEPARATOR` before clearing factory keys (confirming zero third-party PCIe/GPU Option ROM dependencies).

\- \*\*Enrolled UEFI Variables:\*\* Owner-only `PK`, `KEK`, and `db`; empty `MokList` confirming complete bypass of the default shim/GRUB chain.

\- \*\*On-Host Key Hygiene:\*\* Zero private `.key` files present on the server; only public certificates (`.crt`), signature lists (`.esl`), and signed enrollment payloads (`.auth`) remain for verification.



\## Repository Structure



\- `docs/01-baseline-and-tpm-audit.md` — Minimal OS install, partition/UEFI audit, and TPM 2.0 PCR 2 verification

\- `docs/02-ssh-hardening.md` — Ed25519 key deployment, `00-hardening.conf`, and `sshd -t` / `sshd -T` checks

\- `docs/03-uefi-keys-and-signed-uki.md` — `PK`/`KEK`/`db` generation, `systemd-ukify` build, and `sbverify`

\- `docs/04-verification-and-rollback.md` — NVRAM enrollment, post-boot validation, kernel upgrade maintenance, and BIOS rollback



\## Planned Phase 3 Hardening (Roadmap)



\- Full-disk LUKS2 encryption sealed to TPM 2.0 PCRs (`systemd-cryptenroll`)

\- Immutable root filesystem verification (`dm-verity`)

\- Default-deny host firewall rules (`nftables` / `ufw`)

