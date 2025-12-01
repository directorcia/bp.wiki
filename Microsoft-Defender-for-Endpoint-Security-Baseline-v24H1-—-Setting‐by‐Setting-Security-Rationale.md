# Microsoft Defender for Endpoint Security Baseline v24H1 — Setting-by-Setting Security Rationale

This guide explains every individual control in the Microsoft Defender for Endpoint Security Baseline (Version 24H1) deployed by `asd-d4e-baseline-set.ps1`, including what is configured and why it strengthens security. Each entry includes the friendly name, configured value, and security rationale. Where applicable, additional operational notes are provided.

**Baseline Metadata:**
- **Template:** Microsoft Defender for Endpoint Security Baseline
- **Version:** 24H1
- **Platform:** Windows 10 and later
- **Total Settings:** 65
- **Categories:** 8 (alphabetically organized)

---

## Table of Contents

1. [Attack Surface Reduction Rules (19 settings)](#attack-surface-reduction-rules)
2. [BitLocker (15 settings)](#bitlocker)
3. [Device Guard (1 setting)](#device-guard)
4. [Device Installation (1 setting)](#device-installation)
5. [DMA Guard (1 setting)](#dma-guard)
6. [Firewall (8 settings)](#firewall)
7. [Microsoft Defender (11 settings)](#microsoft-defender)
8. [Smart Screen (9 settings)](#smart-screen)
9. [Operational Guidance](#operational-guidance)
10. [References](#references)

---

## Attack Surface Reduction Rules

Attack Surface Reduction (ASR) rules reduce the attack surface by blocking behaviors commonly used by malware, ransomware, and exploit kits. Each rule can be configured to Block, Audit, or Warn.

### 1) Block execution of potentially obfuscated scripts

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockexecutionofpotentiallyobfuscatedscripts`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, blocks scripts (js/vbs/ps) that appear obfuscated.
- **Why it improves security:** Obfuscation is a hallmark of malicious scripts attempting to evade detection. Blocking obfuscated scripts stops fileless malware, ransomware droppers, and PowerShell-based attacks that hide their intent through encoding or string manipulation.
- **Operational note:** May require exceptions for legitimate enterprise scripts that use compression or encoding. Test in Audit mode first.

### 2) Block Office communication apps from creating child processes

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockofficecommunicationappfromcreatingchildprocesses`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Prevents Outlook and other Office communication apps from spawning processes.
- **Why it improves security:** Email is a primary initial access vector. Blocking child processes prevents macro-based malware, phishing attachments, and malicious scripts from executing via Outlook, reducing exploitation of CVE-like vulnerabilities (e.g., CVE-2017-11882).
- **Operational note:** Legitimate plugins or add-ins may be affected. Document approved add-ins and test thoroughly.

### 3) Block all Office applications from creating child processes

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockallofficeapplicationsfromcreatingchildprocesses`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Prevents Word, Excel, PowerPoint, etc. from launching executables.
- **Why it improves security:** Office documents are heavily targeted for malware delivery. Blocking child process creation stops macro-enabled malware (e.g., Emotet, Qbot) from downloading and executing second-stage payloads via cmd.exe, powershell.exe, or wscript.exe.
- **Operational note:** May break legitimate automation (e.g., Excel launching external tools). Use controlled folder access and document allow-lists where needed.

### 4) Block Win32 API calls from Office macros

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockwin32apicallsfromofficemacros`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Prevents macros from calling Win32 APIs directly.
- **Why it improves security:** Win32 API calls enable macros to perform system-level operations (file I/O, registry manipulation, process injection). Blocking this prevents sophisticated macro-based attacks that bypass VBA security restrictions.
- **Operational note:** Enterprise macros using Win32 APIs must be rewritten or digitally signed and allow-listed.

### 5) Block executable files from running unless they meet prevalence, age, or trusted list criterion

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockexecutablefilesrunningunlesstheymeetprevalenceagetrustedlistcriterion`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Blocks execution of rare or newly-created files.
- **Why it improves security:** Zero-day threats and targeted malware have low prevalence. This rule uses cloud-based reputation to block unknown executables, stopping custom malware, ransomware variants, and supply-chain compromises before widespread detection.
- **Operational note:** Can block legitimate custom business applications. Maintain a trusted list of internal applications and use code-signing certificates.

### 6) Block JavaScript or VBScript from launching downloaded executable content

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockjavascriptorvbscriptfromlaunchingdownloadedexecutablecontent`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Prevents scripts from executing downloaded .exe files.
- **Why it improves security:** Drive-by downloads and phishing attacks often use JavaScript/VBScript to silently download and execute malware. Blocking this chain stops ransomware (e.g., Locky, Cerber) and banking trojans from initial execution.
- **Operational note:** Legitimate software installers using script wrappers may need exclusions.

### 7) Block untrusted and unsigned processes that run from USB

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockuntrustedunsignedprocessesthatrunfromusb`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Blocks execution of unsigned files from removable media.
- **Why it improves security:** USB devices are a common malware vector (e.g., BadUSB, Stuxnet-style attacks). Requiring code signatures or trusted publishers prevents rogue USB drives from introducing malware, ransomware, or data exfiltration tools.
- **Operational note:** Requires organizational code-signing infrastructure or documented trusted software. May impact portable applications.

### 8) Block Adobe Reader from creating child processes

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockadobereaderfromcreatingchildprocesses`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Prevents Adobe Reader/Acrobat from spawning processes.
- **Why it improves security:** PDF exploits frequently leverage child process creation to execute malware (e.g., CVE-2018-4990). Blocking child processes stops PDF-based phishing attacks, ransomware delivery, and JavaScript exploits from running payloads.
- **Operational note:** Some PDF forms or legitimate scripts may be affected. Use Adobe Reader DC with Protected View enabled.

### 9) Block credential stealing from the Windows local security authority subsystem (lsass.exe)

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockcredentialstealingfromwindowslocalsecurityauthoritysubsystem`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Protects lsass.exe from process injection and memory dumping.
- **Why it improves security:** LSASS contains password hashes and Kerberos tickets. Credential dumping tools (Mimikatz, ProcDump) target lsass for privilege escalation and lateral movement. This rule prevents process injection attacks and memory scraping, protecting against pass-the-hash and pass-the-ticket attacks.
- **Operational note:** Critical for preventing credential theft during active intrusions. Ensure LSA Protection (Credential Guard) is also enabled.

### 10) Block webshell creation for servers

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockwebshellcreationforservers`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Detects and blocks webshell creation patterns on server systems.
- **Why it improves security:** Webshells provide persistent remote access after initial compromise (e.g., Exchange vulnerabilities, SQL injection). Blocking webshell creation disrupts post-exploitation activities and persistent backdoor establishment.
- **Operational note:** Primarily relevant for servers (IIS, Exchange). May have limited impact on client endpoints.

### 11) Block abuse of exploited vulnerable signed drivers

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockabuseofexploitedvulnerablesigneddrivers`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Blocks execution of known-vulnerable signed kernel drivers.
- **Why it improves security:** Attackers use legitimately signed but vulnerable drivers to gain kernel-level access (e.g., BYOVD - Bring Your Own Vulnerable Driver). This enables rootkit installation, disabling security software, and persistent system compromise. Blocking vulnerable drivers stops BYOVD techniques used by ransomware groups and APTs.
- **Operational note:** Microsoft maintains a blocklist of vulnerable drivers. May require driver updates if legitimate software uses flagged drivers.

### 12) Block persistence through WMI event subscription

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockpersistencethroughwmieventsubscription`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Prevents creation of malicious WMI event subscriptions.
- **Why it improves security:** WMI event subscriptions provide fileless persistence mechanisms used by APTs and commodity malware. Blocking malicious subscriptions prevents stealthy persistence that survives reboots and bypasses traditional autorun detection.
- **Operational note:** Legitimate management tools (SCCM, monitoring agents) use WMI. Ensure enterprise management infrastructure is documented and excluded.

### 13) Block use of copied or impersonated system tools

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockuseofcopiedorimpersonatedsystemtools`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Blocks execution of tools masquerading as Windows system binaries.
- **Why it improves security:** Attackers copy legitimate Windows tools (psexec, certutil, bitsadmin) to unusual locations or rename them to evade detection. This rule detects and blocks these living-off-the-land binary (LOLBin) evasion techniques, stopping fileless attacks and lateral movement.
- **Operational note:** Legitimate portable tool suites may trigger blocks. Use original Windows tools from System32 directory.

### 14) Block Office applications from injecting code into other processes

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockofficeapplicationsfrominjectingcodeintootherprocesses`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Prevents Office apps from injecting code into running processes.
- **Why it improves security:** Process injection is a common evasion and privilege escalation technique. Malicious Office macros use injection to hide malware in legitimate processes (explorer.exe, svchost.exe), evading process-based detection and user scrutiny.
- **Operational note:** Some Office add-ins use code injection for legitimate purposes. Test and document approved add-ins.

### 15) Use advanced protection against ransomware

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_useadvancedprotectionagainstransomware`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Enables behavioral analysis and cloud-based detection for ransomware.
- **Why it improves security:** Combines machine learning, behavioral monitoring, and reputation analysis to detect ransomware before encryption begins. Stops known and unknown ransomware variants (WannaCry, Ryuk, LockBit) by detecting encryption patterns and suspicious file modifications.
- **Operational note:** Provides defense-in-depth against ransomware. Pair with controlled folder access and regular backups.

### 16) Block process creations originating from PSExec and WMI commands

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockprocesscreationsfrompsexecandwmicommands`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Blocks processes spawned via PSExec or WMI command execution.
- **Why it improves security:** PSExec and WMI are favored by attackers for lateral movement and remote code execution during active intrusions. Blocking these vectors stops hands-on-keyboard attacks, ransomware propagation, and credential dumping across networks.
- **Operational note:** Breaks legitimate remote administration tools. Use enterprise tools (SCCM, Intune Remote Actions) instead, or create allow-lists for specific admin scenarios.

### 17) Block Office applications from creating executable content

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockofficeapplicationsfromcreatingexecutablecontent`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Prevents Office apps from creating .exe, .dll, .scr, or other executable files.
- **Why it improves security:** Stops macro-based malware from dropping executables to disk. This disrupts the infection chain used by document-based malware families (Emotet, TrickBot) that rely on Office documents to deliver executables.
- **Operational note:** May affect legitimate macro-based workflows that generate executables. Consider VBA signing and allow-listing.

### 18) Block rebooting machine in Safe Mode

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockrebootingmachineinsafemode`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Prevents malware from forcing reboot into Safe Mode.
- **Why it improves security:** Ransomware and rootkits reboot into Safe Mode to disable security software before encryption or persistence installation. Blocking Safe Mode reboots prevents this evasion technique and maintains security agent protection.
- **Operational note:** May complicate troubleshooting scenarios. Document procedure for authorized Safe Mode access.

### 19) Block executable content from email client and webmail

- **Definition ID:** `device_vendor_msft_policy_config_defender_attacksurfacereductionrules_blockexecutablecontentfromemailclientandwebmail`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Blocks execution of files downloaded from email or webmail.
- **Why it improves security:** Email is the primary malware delivery mechanism. This rule stops phishing attachments and malicious links from executing payloads directly from email clients (Outlook) or webmail (OWA, Gmail), reducing initial access vectors.
- **Operational note:** Users should save files to disk first for legitimate executables. Educate users on safe file handling practices.

---

## BitLocker

BitLocker provides full disk encryption to protect data at rest from physical theft, unauthorized access, and offline attacks. These settings configure encryption requirements for system drives, fixed drives, and removable media.

### 20) Fixed Drives Recovery Options

- **Definition ID:** `device_vendor_msft_bitlocker_fixeddrivesrecoveryoptions`
- **Configured Value:** Enabled (recovery options configured)
- **Effect:** Configures recovery key backup and data recovery agent settings for fixed drives.
- **Why it improves security:** Ensures recovery keys are backed up to Active Directory/Entra ID, preventing permanent data loss while maintaining encryption protection. Data Recovery Agents provide enterprise-controlled recovery mechanisms for forensics and compliance.
- **Operational note:** Recovery keys stored in AD/Entra ID enable helpdesk-driven recovery. Document recovery procedures.

### 21) Fixed Drives Require Encryption

- **Definition ID:** `device_vendor_msft_bitlocker_fixeddrivesrequireencryption`
- **Configured Value:** Enabled
- **Effect:** Requires encryption of all non-removable data drives.
- **Why it improves security:** Encrypts secondary hard drives and data volumes, preventing data theft from lost/stolen devices or removed drives. Protects sensitive data (user files, databases, backups) with hardware-backed encryption keys.
- **Operational note:** Encryption occurs transparently in background. Minimal performance impact on modern hardware with AES-NI.

### 22) Fixed Drives Encryption Type

- **Definition ID:** `device_vendor_msft_bitlocker_fixeddrivesencryptiontype`
- **Configured Value:** Enabled (Full Disk Encryption or Used Space Only)
- **Effect:** Specifies full disk vs. used space encryption method.
- **Why it improves security:** Full disk encryption (recommended) encrypts entire volume including free space, preventing data recovery from previously deleted files. Used space encryption is faster for new deployments but provides less protection.
- **Operational note:** Used space encryption acceptable for new devices. Use full disk for maximum security.

### 23) System Drives Enable Preboot PIN Exception on Decap-able Devices

- **Definition ID:** `device_vendor_msft_bitlocker_systemdrivesenableprebootpinexceptionondecapabledevice`
- **Configured Value:** Disabled
- **Effect:** Requires TPM+PIN even on UEFI-DECAP capable devices.
- **Why it improves security:** Disabling this exception enforces multi-factor authentication (TPM + user PIN) at boot time, preventing unauthorized boot from stolen devices even with hardware security features. Protects against evil maid attacks and physical theft.
- **Operational note:** Users must enter PIN at every boot. Consider usability impact vs. security requirements.

### 24) System Drives Enhanced PIN

- **Definition ID:** `device_vendor_msft_bitlocker_systemdrivesenhancedpin`
- **Configured Value:** Disabled
- **Effect:** Restricts PIN to numeric only (not alphanumeric).
- **Why it improves security:** While disabling enhanced PIN reduces complexity, numeric PINs are simpler for users and reduce boot failures. Balance usability with requirement for minimum PIN length (6+ digits).
- **Operational note:** Numeric PINs easier to enter on pre-boot keyboards. Compensate with longer minimum PIN length.

### 25) System Drives Recovery Options

- **Definition ID:** `device_vendor_msft_bitlocker_systemdrivesrecoveryoptions`
- **Configured Value:** Enabled (recovery key backup required)
- **Effect:** Enforces recovery key backup to AD/Entra ID for OS drives.
- **Why it improves security:** Prevents BitLocker enablement without recovery key backup, ensuring enterprise can recover encrypted OS drives in emergency scenarios (forgotten PIN, hardware failure, disk migration).
- **Operational note:** Critical for helpdesk support. Ensure AD/Entra ID backup is working before deployment.

### 26) System Drives Enable Preboot Input Protectors on Slates

- **Definition ID:** `device_vendor_msft_bitlocker_systemdrivesenableprebootinputprotectorsonslates`
- **Configured Value:** Enabled
- **Effect:** Enables PIN/password input on tablets and convertibles without physical keyboards.
- **Why it improves security:** Ensures slate/tablet devices still require authentication at boot despite lacking dedicated keyboards. Maintains security posture across all device form factors.
- **Operational note:** Users need on-screen keyboard or USB keyboard for pre-boot authentication.

### 27) System Drives Encryption Type

- **Definition ID:** `device_vendor_msft_bitlocker_systemdrivesencryptiontype`
- **Configured Value:** Enabled (Full Disk Encryption recommended)
- **Effect:** Specifies encryption method for OS drive.
- **Why it improves security:** Full disk encryption of C: drive prevents offline attacks, memory forensics, and hibernation file analysis. Protects OS, system files, and pagefile from unauthorized access.
- **Operational note:** Modern PCs with SSD and AES-NI have minimal performance impact.

### 28) System Drives Require Startup Authentication

- **Definition ID:** `device_vendor_msft_bitlocker_systemdrivesrequirestartupauthentication`
- **Configured Value:** Enabled (TPM+PIN or TPM+Key)
- **Effect:** Enforces multi-factor authentication at boot.
- **Why it improves security:** TPM-only authentication protects against offline attacks but not physical theft with power-on. Adding PIN or startup key provides second factor, stopping unauthorized boot even with stolen device.
- **Operational note:** Balance between usability (TPM+PIN) and security (TPM+Key+PIN). PIN recommended for enterprise.

### 29) Removable Drives Configure BitLocker

- **Definition ID:** `device_vendor_msft_bitlocker_removabledrivesconfigurebde`
- **Configured Value:** Enabled
- **Effect:** Allows/requires BitLocker on USB drives and external media.
- **Why it improves security:** Prevents data loss from lost or stolen USB drives. Encrypts portable storage containing sensitive data (backups, file transfers, patient records), ensuring compliance with data protection regulations.
- **Operational note:** Users need BitLocker To Go reader on non-Windows systems. Consider user training.

### 30) Removable Drives Require Encryption

- **Definition ID:** `device_vendor_msft_bitlocker_removabledrivesrequireencryption`
- **Configured Value:** Enabled (write protection if not encrypted)
- **Effect:** Blocks writing to unencrypted removable drives.
- **Why it improves security:** Enforces encryption policy by preventing data from being written to unencrypted USB drives. Stops accidental or intentional data leakage via removable media, enforcing zero-trust data protection.
- **Operational note:** Users must encrypt USB drives before use. Provide self-service encryption process.

### 31) Allow Warning for Other Disk Encryption

- **Definition ID:** `device_vendor_msft_bitlocker_allowwarningforotherdiskencryption`
- **Configured Value:** Enabled
- **Effect:** Warns before converting third-party encryption to BitLocker.
- **Why it improves security:** Prevents accidental data loss during migration from third-party encryption solutions. Ensures conscious decision-making when transitioning encryption technologies.
- **Operational note:** Relevant during migration projects from non-Microsoft encryption tools.

### 32) Configure Recovery Password Rotation

- **Definition ID:** `device_vendor_msft_bitlocker_configurerecoverypasswordrotation`
- **Configured Value:** Configured (rotation enabled)
- **Effect:** Automatically rotates BitLocker recovery passwords after use.
- **Why it improves security:** Prevents reuse of recovery passwords after helpdesk-assisted recovery or self-service scenarios. Limits exposure window if recovery password is compromised or observed. Enforces zero-trust principle of credential rotation.
- **Operational note:** Ensure AD/Entra ID backup occurs before rotation. Test helpdesk recovery workflows.

### 33) Require Device Encryption

- **Definition ID:** `device_vendor_msft_bitlocker_requiredeviceencryption`
- **Configured Value:** Enabled
- **Effect:** Mandates BitLocker enablement on all capable devices.
- **Why it improves security:** Ensures uniform encryption policy across enterprise. Prevents gaps where users might disable encryption or new devices remain unencrypted. Supports compliance requirements (HIPAA, PCI-DSS, GDPR) for data-at-rest protection.
- **Operational note:** Verify TPM 2.0 availability on target hardware. Non-compliant devices require hardware upgrade.

### 34) Encryption Method by Drive Type

- **Definition ID:** `device_vendor_msft_bitlocker_encryptionmethodbydrivetype`
- **Configured Value:** Enabled (XTS-AES 256-bit recommended)
- **Effect:** Specifies encryption algorithm for different drive types.
- **Why it improves security:** XTS-AES 256-bit provides strongest available BitLocker encryption, protecting against cryptanalytic attacks and future quantum computing threats. Different algorithms can be specified for OS, fixed, and removable drives based on threat model.
- **Operational note:** XTS-AES 256 requires Windows 10 1511+. Verify hardware support for performance optimization.

---

## Device Guard

Device Guard (now part of Windows Defender Application Control and Credential Guard) provides hardware-based security to protect credentials and enforce code integrity.

### 35) Turn on Credential Guard

- **Definition ID:** `device_vendor_msft_policy_config_deviceguard_lsacfgflags`
- **Configured Value:** **⭐ ASD-Configured:** Enable with UEFI lock
- **Effect:** Enables Credential Guard with UEFI lock to prevent disable via software.
- **Why it improves security:** Credential Guard uses virtualization-based security (VBS) to isolate LSASS credentials in a protected environment. This prevents pass-the-hash, pass-the-ticket, and credential dumping attacks even from kernel-mode malware or rootkits. UEFI lock prevents unauthorized disablement via registry or GPO changes.
- **Operational note:** Requires TPM 2.0, UEFI with Secure Boot, and VBS-capable hardware. Once enabled with UEFI lock, cannot be disabled without physical access to firmware.
- **ASD Alignment:** ASD Blueprint specifically mandates Credential Guard enablement as a key security control.

---

## Device Installation

Device installation policies control which hardware devices can be installed on Windows systems, preventing malicious or vulnerable devices from introducing security risks.

### 36) Block hardware device installation by setup classes

- **Definition ID:** `device_vendor_msft_policy_config_deviceinstallation_preventinstallationofmatchingdevicesetupclasses`
- **Configured Value:** Enabled with blocklist: `{d48179be-ec20-11d1-b6b8-00c04fa372a7}` (SBP-2 drive - IEEE 1394/FireWire storage devices)
- **Effect:** Prevents installation of IEEE 1394 (FireWire) storage devices.
- **Why it improves security:** FireWire/Thunderbolt devices support Direct Memory Access (DMA), allowing physical attackers to bypass OS security and read/write memory directly. Blocking FireWire prevents DMA attacks that can extract BitLocker keys, dump credentials, or inject malicious code. Protects against "evil maid" attacks and physical penetration testing.
- **Operational note:** FireWire devices rarely used in modern enterprise. If legitimate FireWire storage needed, consider device-specific exception policies.

---

## DMA Guard

DMA Guard protects against Direct Memory Access (DMA) attacks from Thunderbolt and external PCIe devices.

### 37) Enumeration of external devices incompatible with Kernel DMA Protection

- **Definition ID:** `device_vendor_msft_policy_config_dmaguard_deviceenumerationpolicy`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, blocks external DMA-capable devices unless they support Input-Output Memory Management Unit (IOMMU).
- **Why it improves security:** Modern Thunderbolt and external PCIe devices can access system memory directly via DMA. Without IOMMU protection, malicious devices (rogue Thunderbolt peripherals, evil maid attacks) can read encryption keys, credentials, and sensitive data from memory. DMA Guard ensures only devices with DMA remapping support can connect.
- **Operational note:** Requires IOMMU/VT-d support in hardware. Some older Thunderbolt docks may be incompatible.

---

## Firewall

Windows Defender Firewall provides network-based protection to block unauthorized inbound connections and control outbound traffic. These settings configure firewall behavior for domain, private, and public network profiles.

### 38) Stateful File Transfer Protocol (FTP)

- **Definition ID:** `vendor_msft_firewall_mdmstore_global_disablestatefulftp`
- **Configured Value:** **⭐ ASD-Configured:** Disabled (Stateful FTP disabled)
- **Effect:** Disables stateful FTP inspection in Windows Firewall.
- **Why it improves security:** FTP is an insecure, plaintext protocol. Disabling stateful FTP inspection encourages migration to secure alternatives (SFTP, FTPS, HTTPS). Stateful FTP creates dynamic firewall rules that can be exploited for port scanning or firewall bypass.
- **Operational note:** Modern file transfers should use SFTP or HTTPS. FTP should be blocked at network perimeter.
- **ASD Alignment:** ASD Blueprint explicitly requires disabling stateful FTP.

### 39) Number of seconds a security association can be idle before it's deleted

- **Definition ID:** `vendor_msft_firewall_mdmstore_global_saidletime`
- **Configured Value:** **⭐ ASD-Configured:** 300 seconds (5 minutes)
- **Effect:** IPsec Security Associations expire after 5 minutes of inactivity.
- **Why it improves security:** Shorter SA lifetimes reduce exposure window if IPsec keys are compromised. Limits persistent connections that could be hijacked or abused for reconnaissance. Enforces periodic re-authentication and rekeying.
- **Operational note:** 300 seconds balances security with connection stability. May increase connection establishment overhead for frequently idle VPN connections.
- **ASD Alignment:** ASD Blueprint specifies 300-second timeout.

### 40) Preshared key encoding

- **Definition ID:** `vendor_msft_firewall_mdmstore_global_presharedkeyencoding`
- **Configured Value:** **⭐ ASD-Configured:** UTF8
- **Effect:** Uses UTF-8 encoding for IPsec pre-shared keys.
- **Why it improves security:** UTF-8 supports full character set for stronger pre-shared keys, enabling passphrases with international characters and special symbols. Increases key entropy and reduces brute-force attack success rates.
- **Operational note:** Ensure all IPsec peers support UTF-8 encoding. Modern Windows systems default to UTF-8.
- **ASD Alignment:** ASD Blueprint mandates UTF-8 encoding.

### 41) Certificate revocation list (CRL) verification

- **Definition ID:** `vendor_msft_firewall_mdmstore_global_crlcheck`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, validates IPsec certificates against Certificate Revocation Lists.
- **Why it improves security:** Prevents use of compromised or revoked certificates in IPsec connections. Stops attackers from using stolen certificates after revocation for man-in-the-middle attacks.
- **Operational note:** Requires network access to CRL distribution points. May delay connection establishment if CRL unreachable.

### 42) Packet queuing

- **Definition ID:** `vendor_msft_firewall_mdmstore_global_enablepacketqueue`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Controls packet queuing for IPsec-encrypted traffic.
- **Why it improves security:** When properly configured, improves IPsec gateway forwarding performance while maintaining packet integrity and sequencing.
- **Operational note:** Primarily relevant for IPsec gateway scenarios. Minimal impact on endpoints.

### 43) Firewall profile private

- **Definition ID:** `vendor_msft_firewall_mdmstore_privateprofile_enablefirewall`
- **Configured Value:** **⭐ ASD-Configured:** Allowed (Enabled)
- **Effect:** Enables Windows Firewall for private network profile.
- **Why it improves security:** Private networks (home, office) still require firewall protection against compromised devices, lateral movement, and insider threats. Enforces defense-in-depth by maintaining host-based firewall regardless of network perimeter security.
- **Operational note:** Configure inbound rules carefully to allow legitimate business traffic. Default is block inbound, allow outbound.
- **ASD Alignment:** ASD Blueprint requires firewall enabled for all profiles.

**Private Profile Sub-Settings:**

#### 43a) Inbound connections blocked

- **Configured Value:** **⭐ ASD-Configured:** Yes
- **Effect:** Blocks all unsolicited inbound connections by default.
- **Why it improves security:** Default deny posture prevents unauthorized network access, port scanning, and exploitation of vulnerable services. Only explicitly allowed connections (via inbound rules) are permitted.

#### 43b) Unicast responses to multicast broadcasts required

- **Configured Value:** **⭐ ASD-Configured:** Yes
- **Effect:** Requires unicast responses to multicast discovery requests.
- **Why it improves security:** Prevents network mapping and host discovery via broadcast/multicast enumeration. Reduces visibility to network reconnaissance and lateral movement scanning.

#### 43c) Connection security rules from group policy not merged

- **Configured Value:** **⭐ ASD-Configured:** Yes
- **Effect:** Local connection security rules are ignored; only GPO/Intune rules apply.
- **Why it improves security:** Prevents local administrators or malware from weakening IPsec requirements via local rules. Enforces centralized security policy.

#### 43d) Incoming traffic required

- **Configured Value:** **⭐ ASD-Configured:** Yes (Enforced)
- **Why it improves security:** Ensures firewall is actively filtering inbound traffic, not just monitoring. Provides actual protection rather than logging-only mode.

#### 43e) Policy rules from group policy not merged

- **Configured Value:** **⭐ ASD-Configured:** Yes
- **Effect:** Local firewall rules are ignored.
- **Why it improves security:** Prevents privilege escalation via local firewall rule creation. Stops malware from adding rules to allow C2 communication. Enforces enterprise policy exclusively.

### 44) Firewall profile public

- **Definition ID:** `vendor_msft_firewall_mdmstore_publicprofile_enablefirewall`
- **Configured Value:** **⭐ ASD-Configured:** Allowed (Enabled)
- **Effect:** Enables Windows Firewall for public network profile (airports, coffee shops, untrusted networks).
- **Why it improves security:** Public networks are high-risk environments with potential eavesdroppers and attackers. Firewall provides critical protection against network-based attacks when outside trusted perimeter. Blocks SMB, RDP, and file sharing attacks common on public Wi-Fi.
- **Operational note:** Most restrictive profile. Ensure VPN or secure remote access works correctly.
- **ASD Alignment:** ASD Blueprint requires firewall enabled for all profiles.

**Public Profile Sub-Settings:**

#### 44a) Inbound connections blocked

- **Configured Value:** **⭐ ASD-Configured:** Yes
- **Why it improves security:** Critical for public networks. Blocks all unsolicited inbound, preventing exploitation and network attacks.

#### 44b) Unicast responses to multicast broadcasts required

- **Configured Value:** **⭐ ASD-Configured:** Yes
- **Why it improves security:** Hides device from network enumeration on untrusted networks.

#### 44c) Connection security rules from group policy not merged

- **Configured Value:** **⭐ ASD-Configured:** Yes
- **Why it improves security:** Enforces enterprise IPsec policy even on public networks.

#### 44d) Incoming traffic required

- **Configured Value:** **⭐ ASD-Configured:** Yes
- **Why it improves security:** Enforces active filtering on public networks.

#### 44e) Policy rules from group policy not merged

- **Configured Value:** **⭐ ASD-Configured:** Yes
- **Why it improves security:** Prevents local rule creation that could weaken public network protection.

### 45) Firewall profile domain

- **Definition ID:** `vendor_msft_firewall_mdmstore_domainprofile_enablefirewall`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, firewall is active when connected to domain network.
- **Why it improves security:** Even on trusted corporate networks, firewall provides defense-in-depth against compromised devices, lateral movement, and insider threats. Maintains consistent security posture across network locations.
- **Operational note:** Domain profile typically least restrictive. Configure inbound rules for domain-joined services.

---

## Microsoft Defender

Microsoft Defender Antivirus provides real-time protection, behavior monitoring, and cloud-powered threat detection. These settings optimize detection capabilities and security posture.

### 46) Turn on real-time protection

- **Definition ID:** `device_vendor_msft_policy_config_defender_allowrealtimemonitoring`
- **Configured Value:** Not configured (uses baseline default - enabled)
- **Effect:** Real-time scanning monitors file and process activity continuously.
- **Why it improves security:** Real-time protection is the primary defense against malware execution. Detects and blocks threats at runtime before they can execute, install, or spread. Critical for zero-day threat prevention.
- **Operational note:** Essential security control. Disabling real-time protection should never be permanent and requires risk acceptance.

### 47) Additional amount of time (0-50 seconds) to extend cloud protection timeout

- **Definition ID:** `device_vendor_msft_policy_config_defender_cloudextendedtimeout`
- **Configured Value:** **⭐ ASD-Configured:** 50 seconds
- **Effect:** Extends cloud lookup timeout to maximum 50 seconds.
- **Why it improves security:** Allows Microsoft Defender to fully leverage cloud-based threat intelligence for unknown files. Extended timeout ensures suspicious files are thoroughly analyzed by cloud ML models before execution, improving zero-day detection rates. Prevents timeout-based evasion tactics.
- **Operational note:** May delay file execution for unknown/rare files. Acceptable tradeoff for improved detection.
- **ASD Alignment:** ASD Blueprint sets maximum timeout for thorough cloud analysis.

### 48) Scan all downloaded files and attachments

- **Definition ID:** `device_vendor_msft_policy_config_defender_allowioavprotection`
- **Configured Value:** Not configured (uses baseline default - enabled)
- **Effect:** IOAV (IE/Outlook Attachment Virus scanning) inspects downloads and email attachments.
- **Why it improves security:** Downloads and email attachments are primary malware delivery vectors. Real-time scanning at point of download prevents initial access before files reach disk or user execution.
- **Operational note:** Minimal performance impact. Critical for phishing and drive-by download protection.

### 49) Scan type

- **Definition ID:** `device_vendor_msft_policy_config_defender_scanparameter`
- **Configured Value:** **⭐ ASD-Configured:** Quick scan
- **Effect:** Scheduled scans use Quick scan mode (common malware locations).
- **Why it improves security:** Quick scans balance detection effectiveness with system performance. Focus on high-risk areas (user profile, startup locations, memory) where malware commonly hides. Complements real-time protection with periodic checks for persistent threats.
- **Operational note:** Full scans can be run on-demand or less frequently. Quick scans suitable for regular scheduled scanning.
- **ASD Alignment:** ASD Blueprint specifies Quick scan for routine scanning.

### 50) Defender schedule scan day

- **Definition ID:** `device_vendor_msft_policy_config_defender_schedulescanday`
- **Configured Value:** **⭐ ASD-Configured:** Everyday
- **Effect:** Antivirus scans run daily.
- **Why it improves security:** Daily scanning ensures recent malware infections are detected quickly, limiting dwell time. Catches malware that evaded real-time protection or was introduced via physical media. Provides defense-in-depth layer.
- **Operational note:** Scans run during low-activity periods or when idle. Minimal user impact on modern hardware.
- **ASD Alignment:** ASD Blueprint mandates daily scanning frequency.

### 51) Scheduled scan start time

- **Definition ID:** `device_vendor_msft_policy_config_defender_schedulescantime`
- **Configured Value:** Not configured (uses baseline default - 2:00 AM)
- **Effect:** Scans start at specified time if system is on.
- **Why it improves security:** Scheduling during off-hours reduces user disruption while maintaining regular scanning cadence. Catches-up scans run when system is next available if missed.
- **Operational note:** Consider work patterns (night shift workers, 24/7 operations) when scheduling.

### 52) Defender sample submission consent

- **Definition ID:** `device_vendor_msft_policy_config_defender_submitsamplesconsent`
- **Configured Value:** **⭐ ASD-Configured:** Send safe samples automatically
- **Effect:** Suspicious files automatically submitted to Microsoft for analysis.
- **Why it improves security:** Sample submission enables rapid threat intelligence sharing and zero-day detection. Microsoft analyzes submitted samples to update global threat definitions, protecting all users. "Safe samples" filters out files containing sensitive data.
- **Operational note:** Review data handling policies if subject to strict privacy regulations. Consider "prompt" mode for highly sensitive environments.
- **ASD Alignment:** ASD Blueprint enables automatic safe sample submission for threat intelligence sharing.

### 53) Cloud-delivered protection level

- **Definition ID:** `device_vendor_msft_policy_config_defender_cloudblocklevel`
- **Configured Value:** Not configured (uses baseline default - High)
- **Effect:** Sets aggressiveness of cloud-based blocking decisions.
- **Why it improves security:** Higher protection levels leverage ML models and reputation data more aggressively, blocking suspicious files before full analysis completes. Improves zero-day detection at cost of potential false positives.
- **Operational note:** High+ levels recommended for security-sensitive environments. Monitor for false positives.

### 54) Scan removable drives during full scan

- **Definition ID:** `device_vendor_msft_policy_config_defender_allowfullscanremovabledrivescanning`
- **Configured Value:** **⭐ ASD-Configured:** Yes
- **Effect:** Full scans include USB drives and external storage.
- **Why it improves security:** Removable drives are common malware vectors (BadUSB, infected flash drives, contractor devices). Scanning removable media detects malware before it spreads to network or other systems. Catches threats from physical supply chain.
- **Operational note:** May extend scan time if large external drives connected. Educates users about removable media risks.
- **ASD Alignment:** ASD Blueprint mandates scanning removable drives.

### 55) Defender potentially unwanted app action

- **Definition ID:** `device_vendor_msft_policy_config_defender_puaprotection`
- **Configured Value:** **⭐ ASD-Configured:** Block
- **Effect:** Blocks Potentially Unwanted Applications (PUA) - adware, bundlers, toolbars, crypto miners.
- **Why it improves security:** PUAs degrade security posture by introducing vulnerabilities, degrading performance, collecting telemetry, and providing footholds for more serious malware. Blocking PUAs reduces attack surface and improves system hygiene.
- **Operational note:** May block legitimate software bundles. User education on approved software sources reduces false positives.
- **ASD Alignment:** ASD Blueprint enforces PUA blocking.

### 56) Turn on cloud-delivered protection

- **Definition ID:** `device_vendor_msft_policy_config_defender_allowcloudprotection`
- **Configured Value:** Not configured (uses baseline default - enabled)
- **Effect:** Enables Microsoft cloud-based threat intelligence and analysis.
- **Why it improves security:** Cloud protection provides real-time access to latest threat intelligence, ML-based detection models, and behavioral analytics. Critical for detecting zero-day threats, polymorphic malware, and emerging attack techniques before definition updates arrive.
- **Operational note:** Requires internet connectivity for full effectiveness. On-premises detection capabilities remain functional offline.

---

## Smart Screen

Microsoft Defender SmartScreen protects against phishing, malware downloads, and malicious websites using reputation-based filtering and behavioral analysis.

### 57) Block users from ignoring SmartScreen warnings

- **Definition ID:** `device_vendor_msft_policy_config_internetexplorer_disablebypassofsmartscreenwarningsaboutuncommonfiles`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, users cannot bypass SmartScreen warnings for uncommon/unrecognized files.
- **Why it improves security:** Prevents users from ignoring warnings about potentially malicious downloads. Stops social engineering attacks that rely on user override of security warnings. Enforces organizational security policy over user judgment.
- **Operational note:** May frustrate users downloading legitimate but uncommon software. Provide exception process for business-approved applications.

### 58) Turn on Windows SmartScreen

- **Definition ID:** `device_vendor_msft_policy_config_admx_windowsexplorer_enablesmartscreen`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, SmartScreen checks files and apps for malicious content before execution.
- **Why it improves security:** SmartScreen uses reputation data and behavioral analysis to detect malware, phishing, and PUAs. Protects against drive-by downloads, trojanized software, and zero-day threats. Integrates with Windows Defender for comprehensive protection.
- **Operational note:** Critical protection layer for file downloads and application execution.

### 59) Require SmartScreen for Microsoft Edge Legacy

- **Definition ID:** `device_vendor_msft_policy_config_internetexplorer_preventmanagingsmartscreenfilter`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, enforces SmartScreen in Internet Explorer and Edge Legacy.
- **Why it improves security:** Prevents users from disabling SmartScreen in browser settings. Maintains web protection even if users attempt to bypass for convenience or at attacker instruction.
- **Operational note:** Edge Legacy deprecated. Focus on modern Edge and Windows-level SmartScreen.

### 60) Block malicious site access

- **Definition ID:** `device_vendor_msft_policy_config_microsoft_edge~policy~microsoft_edge~smartscreen_smartscreenenabled`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, blocks access to sites identified as malicious.
- **Why it improves security:** Prevents phishing attacks, drive-by downloads, and credential theft via malicious websites. Real-time reputation checks protect against newly compromised legitimate sites and targeted phishing campaigns.
- **Operational note:** Rare false positives on legitimate sites. Provide reporting mechanism for user feedback.

### 61) Block unverified file download

- **Definition ID:** `device_vendor_msft_policy_config_microsoft_edge~policy~microsoft_edge~smartscreen_preventsmartscreenpromptoverrideforfiles`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, users cannot bypass SmartScreen download warnings.
- **Why it improves security:** Enforces file reputation checks and prevents execution of unverified downloads. Stops users from running malicious files despite warnings. Critical for preventing initial access via phishing and social engineering.
- **Operational note:** Blocks unknown/rare downloads. Educate users on requesting IT review for legitimate business software.

### 62) Configure Microsoft Defender SmartScreen

- **Definition ID:** `device_vendor_msft_policy_config_microsoft_edge~policy~microsoft_edge~smartscreen_smartscreenenabled`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** Global control for SmartScreen functionality in Edge browser.
- **Why it improves security:** Centralized configuration ensures SmartScreen is active and cannot be disabled by users. Provides consistent web protection across enterprise.
- **Operational note:** Should be enabled in production. Monitor for site compatibility issues.

### 63) Prevent bypassing Microsoft Defender SmartScreen prompts for sites

- **Definition ID:** `device_vendor_msft_policy_config_microsoft_edge~policy~microsoft_edge~smartscreen_preventsmartscreenpromptoverride`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, blocks users from bypassing SmartScreen site warnings.
- **Why it improves security:** Prevents users from accessing phishing sites, malware distribution pages, and known-malicious domains despite warnings. Critical for stopping credential theft and drive-by downloads.
- **Operational note:** Occasionally blocks legitimate sites recently compromised. Provide exception request process.

### 64) Prevent bypassing of Microsoft Defender SmartScreen warnings about downloads

- **Definition ID:** `device_vendor_msft_policy_config_microsoft_edge~policy~microsoft_edge~smartscreen_preventsmartscreenpromptoverrideforfiles`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, enforces download reputation checks without user bypass.
- **Why it improves security:** Stops malware downloads even when users attempt to override warnings. Prevents social engineering attacks that instruct users to "click through" security prompts.
- **Operational note:** Balance security with user productivity. Provide clear process for legitimate software approval.

### 65) Configure Microsoft Defender SmartScreen to block potentially unwanted apps

- **Definition ID:** `device_vendor_msft_policy_config_microsoft_edgev80diff~policy~microsoft_edge~smartscreen_smartscreenpuaenabled`
- **Configured Value:** Not configured (uses baseline default)
- **Effect:** When enabled, blocks downloads of PUA (adware, toolbars, crypto miners).
- **Why it improves security:** Prevents installation of low-quality software that degrades security, introduces vulnerabilities, and provides footholds for attackers. Maintains system hygiene and reduces support burden.
- **Operational note:** Complements Defender PUA protection. May block software bundles - educate users on approved software sources.

---

## Operational Guidance

### Deployment Strategy

1. **Pilot Group Testing:** Deploy to test group of 50-100 users representing different departments, roles, and hardware configurations. Monitor for 2-4 weeks.

2. **Compatibility Validation:**
   - **ASR Rules:** Start in Audit mode, review logs for false positives, then move to Block mode.
   - **BitLocker:** Verify TPM 2.0 availability and backup infrastructure (AD/Entra ID) before requiring encryption.
   - **Credential Guard:** Confirm hardware compatibility (VBS, TPM, UEFI Secure Boot) before deployment.
   - **Firewall Rules:** Document required inbound ports/applications before blocking unsolicited traffic.

3. **User Communication:**
   - Notify users of BitLocker PIN requirements and recovery procedures.
   - Explain SmartScreen warnings and exception request process.
   - Provide guidance on removable drive encryption (BitLocker To Go).
   - Communicate ASR rule impact on macro-enabled documents.

4. **Phased Rollout:**
   - **Phase 1:** Non-ASD settings (Microsoft baseline defaults)
   - **Phase 2:** ASD-specific settings (12 settings) with close monitoring
   - **Phase 3:** ASR rules in Audit mode
   - **Phase 4:** ASR rules in Block mode after log review

5. **Exception Management:**
   - Document all setting exceptions with business justification.
   - Review exceptions quarterly for continued necessity.
   - Use allow-lists (file paths, certificates, publishers) instead of disabling protections.
   - Track exception requests via ticketing system for audit trail.

### Monitoring and Maintenance

1. **Compliance Monitoring:**
   - Use Intune compliance policies to track BitLocker enablement.
   - Monitor Defender health reports for outdated signatures or disabled protection.
   - Track firewall rule violations in security event logs.
   - Review ASR rule block events in Microsoft Defender for Endpoint portal.

2. **Incident Response:**
   - BitLocker recovery keys stored in Entra ID accessible to helpdesk.
   - Credential Guard cannot be disabled without firmware access (UEFI lock).
   - ASR rules may reveal ongoing attacks - investigate all Block events.
   - SmartScreen blocks indicate potential phishing - engage security team.

3. **Regular Reviews:**
   - **Monthly:** Review ASR rule false positives and adjust allow-lists.
   - **Quarterly:** Evaluate BitLocker encryption coverage and recovery key backup.
   - **Annually:** Reassess security baseline version for updates (v24H2, v25H1).
   - **Ongoing:** Monitor Microsoft security advisories for new threat mitigations.

### Troubleshooting Common Issues

**Issue:** BitLocker requires recovery key after Windows updates
- **Cause:** TPM measurements changed due to firmware/boot config updates.
- **Solution:** Retrieve recovery key from Entra ID. Suspend BitLocker before major updates.

**Issue:** ASR rules block legitimate business applications
- **Cause:** Application behavior resembles malware techniques.
- **Solution:** Add file/folder/certificate exclusions. Consider code-signing internal tools.

**Issue:** Credential Guard prevents third-party authentication tools
- **Cause:** VBS isolation incompatible with some credential managers.
- **Solution:** Update to compatible tool versions or use Windows Credential Manager.

**Issue:** Firewall blocks required inbound services
- **Cause:** Default deny posture without explicit allow rules.
- **Solution:** Create specific inbound firewall rules for business applications (RDP, file shares, custom apps).

**Issue:** Users cannot write to USB drives
- **Cause:** BitLocker required on removable drives.
- **Solution:** Encrypt USB drives using BitLocker To Go. Provide self-service instructions.

### Compliance Alignment

This baseline aligns with multiple security frameworks:

- **ASD Blueprint for Secure Cloud:** 12 explicitly configured settings match ASD requirements
- **NIST Cybersecurity Framework:** Protect function (PR.AC, PR.DS, PR.PT)
- **CIS Controls:** Control 3 (Data Protection), Control 8 (Malware Defenses), Control 10 (Malware Defenses)
- **ISO 27001:** A.8.2.3 (Handling of assets), A.12.2.1 (Controls against malware)
- **PCI-DSS:** Requirement 5 (Protect all systems against malware), Requirement 10 (Track and monitor access)
- **HIPAA Security Rule:** 164.312(a)(1) (Access Control), 164.312(d) (Encryption)
- **GDPR:** Article 32 (Security of processing - encryption and confidentiality)

---

## References

### Official Documentation

- **ASD Blueprint:** [Microsoft Defender for Endpoint Security Baseline](https://blueprint.asd.gov.au/configuration/intune/endpoint-security/security-baselines/microsoft-defender-for-endpoint-baseline/)
- **Microsoft Learn:** [Security baselines for Windows 10 and later](https://learn.microsoft.com/en-us/mem/intune/protect/security-baselines)
- **Microsoft Learn:** [Use Attack Surface Reduction rules](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/attack-surface-reduction)
- **Microsoft Learn:** [BitLocker overview](https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-overview)
- **Microsoft Learn:** [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/credential-guard)
- **Microsoft Learn:** [Windows Defender Firewall](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-firewall/windows-firewall-with-advanced-security)

### Security Research

- **MITRE ATT&CK Framework:** [Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/)
- **NSA Cybersecurity:** [Adopting Encrypted DNS](https://media.defense.gov/2021/Jan/14/2002564889/-1/-1/0/CSI_ENCRYPTED_DNS.PDF)
- **Australian Cyber Security Centre:** [Essential Eight Maturity Model](https://www.cyber.gov.au/acsc/view-all-content/publications/essential-eight-maturity-model)

### CIAOPS Resources

- **GitHub Repository:** [https://github.com/directorcia/bp](https://github.com/directorcia/bp)
- **Deployment Script:** `asd-d4e-baseline-set.ps1`
- **JSON Configuration:** [dep.json](https://raw.githubusercontent.com/directorcia/bp/main/Intune/Policies/Endpoint/Baselines/dep.json)
- **Related Baselines:**
  - Microsoft Edge Security Baseline: `asd-edge-baseline-set.ps1`
  - Windows Security Baseline: Coming soon

---

## Changelog

**Version 1.0 (December 2025)**
- Initial release covering all 65 settings in v24H1 baseline
- ASD Blueprint alignment documented (12 ASD-specific settings)
- Organized by 8 security categories
- Security rationale provided for each setting
- Operational guidance and troubleshooting included

**Future Updates:**
- v24H2/v25H1 baseline version updates
- Additional ASR rule analysis as new rules are added
- Integration with Microsoft Defender for Endpoint telemetry
- Enhanced compliance framework mapping

---

**Document Version:** 1.0  
**Last Updated:** December 2025  
**Author:** CIAOPS  
**License:** Educational use - Verify settings meet organizational requirements before deployment
