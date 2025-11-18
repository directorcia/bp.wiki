## Overview

This document explains the security importance of each Windows compliance policy setting tested by the `asd-wincomp-get.ps1` script. Understanding these security controls helps organizations make informed decisions about their endpoint security posture and align with the Australian Signals Directorate (ASD) Blueprint for Secure Cloud.

---

## Password Security Settings

### passwordRequired
**Setting**: Require users to have a password to unlock Windows devices

**Security Importance**: 
- **Primary Defense**: Passwords are the first line of defense against unauthorized physical access to devices
- **Data Protection**: Prevents casual access to sensitive data if a device is lost, stolen, or left unattended
- **Compliance**: Required by most regulatory frameworks (HIPAA, PCI-DSS, GDPR, etc.)
- **Attack Prevention**: Without password protection, attackers gain immediate access to all data, applications, and network resources

**Risks Without This Control**:
- Anyone can access the device and all local data
- Network credentials may be harvested from memory or disk
- Email, documents, and cached data are immediately accessible
- Device can be used as a pivot point for network attacks

---

### passwordBlockSimple
**Setting**: Block simple passwords (sequential, repeated, or common patterns)

**Security Importance**:
- **Brute Force Resistance**: Simple passwords like "1234", "abcd", or "password" can be cracked in seconds
- **Dictionary Attack Prevention**: Blocks commonly used passwords that appear in breach databases
- **Pattern Recognition**: Prevents keyboard patterns (qwerty, asdfgh) that are frequently targeted
- **Reduced Attack Surface**: Forces users to create passwords with actual entropy

**Examples of Blocked Patterns**:
- Sequential numbers: 123456, 654321
- Sequential letters: abcdef, zyxwvu
- Repeated characters: 111111, aaaaaa
- Common words: password, welcome, admin

**Real-World Impact**:
- 80% of data breaches involve weak or stolen passwords (Verizon DBIR)
- Simple passwords can be cracked in under 1 second with modern hardware
- Attackers target simple passwords first due to high success rates

---

### passwordMinimumLength
**Setting**: Minimum number of characters required in passwords (ASD recommends 15+)

**Security Importance**:
- **Exponential Complexity**: Each additional character exponentially increases cracking time
- **Brute Force Mitigation**: Longer passwords take significantly longer to crack
- **Entropy Enhancement**: More characters allow for greater randomness and unpredictability
- **Passphrase Support**: Enables use of memorable passphrases instead of complex short passwords

**Cracking Time Comparison** (using modern GPU):
- 8 characters, complex: ~8 hours
- 10 characters, complex: ~6 months
- 12 characters, complex: ~200 years
- 15 characters, complex: ~30,000+ years

**ASD Reasoning for 15 Characters**:
- Balances security with usability
- Supports passphrase approach (e.g., "CorrectHorseBatteryStaple")
- Resists quantum computing threats (future-proofing)
- Meets Essential Eight maturity level requirements

---

### passwordRequiredType
**Setting**: Type of password complexity required (alphanumeric, numeric, deviceDefault)

**Security Importance**:
- **Character Set Diversity**: Requires mix of uppercase, lowercase, numbers, and symbols
- **Predictability Prevention**: Forces variation that resists pattern-based attacks
- **Credential Stuffing Defense**: Complex passwords are less likely to appear in breach databases
- **Policy Enforcement**: Ensures consistent security baseline across all devices

**Password Type Options**:
- **deviceDefault**: Uses Windows default complexity rules
- **alphanumeric**: Requires letters and numbers (minimum complexity)
- **numeric**: Numbers only (least secure, use only for specific scenarios)

**Windows Default Complexity Rules**:
- Must contain characters from at least 3 of these categories:
  - Uppercase letters (A-Z)
  - Lowercase letters (a-z)
  - Numbers (0-9)
  - Special characters (!@#$%^&*)
- Cannot contain username or display name
- Must meet minimum length requirement

---

### passwordMinutesOfInactivityBeforeLock
**Setting**: Time before device automatically locks due to inactivity (ASD recommends 15 minutes or less)

**Security Importance**:
- **Unattended Device Protection**: Automatically secures devices when users step away
- **Shoulder Surfing Prevention**: Limits window for visual eavesdropping
- **Physical Access Control**: Reduces opportunity for unauthorized access in shared environments
- **Session Hijacking Prevention**: Minimizes risk of session takeover

**Attack Scenarios Prevented**:
- **Opportunistic Access**: Co-worker, visitor, or cleaner accessing unlocked device
- **Tailgating**: Attacker following employee and using unattended workstation
- **Social Engineering**: Physical access enables installation of keyloggers or malware
- **Data Theft**: Direct copying of files from unlocked device

**Best Practice Timing**:
- High-security environments: 5 minutes
- Standard business environments: 10-15 minutes
- Public/shared spaces: 3-5 minutes
- Balance security with user productivity

---

### passwordExpirationDays
**Setting**: Number of days before password must be changed

**Security Importance** (Nuanced):
- **Traditional View**: Regular changes limit exposure time of compromised passwords
- **Modern Perspective**: Frequent changes often lead to weaker passwords and password reuse
- **NIST Guidance**: Password expiration no longer recommended unless compromise suspected
- **ASD Approach**: Focus on password complexity and length over frequent rotation

**Why ASD Sets This to null (No Expiration)**:
- Long, complex passwords (15+ characters) are sufficiently strong
- Password expiration leads to predictable patterns (Summer2024!, Summer2025!)
- Users tend to reuse passwords across systems when forced to change frequently
- Multi-factor authentication provides better protection than regular password changes
- Focus shifts to breach detection rather than scheduled changes

**When Expiration IS Important**:
- Known credential compromise or breach
- Shared/service accounts (though these should use certificates instead)
- Regulatory requirements that mandate expiration
- High-turnover environments

---

### passwordPreviousPasswordBlockCount
**Setting**: Number of previous passwords that cannot be reused

**Security Importance**:
- **Password Cycling Prevention**: Stops users from rotating through small set of passwords
- **Historical Breach Protection**: Prevents reuse of passwords that may have been compromised
- **Compliance**: Many frameworks require password history (e.g., PCI-DSS requires 4)
- **Change Effectiveness**: Ensures password changes actually improve security

**Common Scenarios Without This Control**:
- User changes password from "Password1" to "Password2" then back to "Password1"
- Rapid cycling through password1, password2, password3 to return to favorite
- Reusing old password that was compromised in previous breach

**ASD Approach** (null/not enforced):
- With no password expiration, history becomes less critical
- Focus is on password strength rather than frequency of change
- Aligns with modern password guidance from NIST
- If expiration is enforced, history should be 12-24 passwords

---

## Device Health & Attestation

### requireHealthyDeviceReport
**Setting**: Device must report as healthy via Windows Health Attestation service

**Security Importance**:
- **Boot Integrity Verification**: Confirms device booted with trusted firmware and OS
- **Malware Detection**: Identifies devices with rootkits or boot-level compromises
- **Configuration Validation**: Verifies security settings are actually enforced
- **Zero Trust**: Continuous verification of device trustworthiness before granting access

**What Health Attestation Validates**:
- Secure Boot is enabled and functioning
- UEFI firmware is trusted and unmodified
- Boot components are digitally signed
- Early Launch Anti-Malware (ELAM) is running
- Code integrity policies are enforced
- BitLocker is protecting data
- Windows Defender is active and updated

**Attack Types Prevented**:
- **Bootkits**: Malware that loads before OS and hides from detection
- **Rootkits**: Kernel-level malware with system-level persistence
- **Firmware Attacks**: UEFI/BIOS malware that survives OS reinstallation
- **Configuration Tampering**: Local disabling of security controls

**Enterprise Value**:
- Provides cryptographic proof of device security state
- Enables conditional access policies based on device health
- Supports zero trust architecture implementation
- Detects sophisticated attacks that bypass traditional antivirus

---

### tpmRequired
**Setting**: Device must have Trusted Platform Module (TPM) chip

**Security Importance**:
- **Hardware Root of Trust**: Provides tamper-resistant cryptographic operations
- **Key Protection**: Securely stores encryption keys separate from main memory
- **Boot Integrity**: Measures boot process to detect unauthorized modifications
- **Credential Guard**: Enables virtualization-based security for credential protection

**TPM Security Functions**:
- **Key Generation**: Creates encryption keys that never leave hardware
- **Sealed Storage**: Encrypts data that can only be decrypted if system is in known good state
- **Attestation**: Proves to remote systems that device is trustworthy
- **Random Number Generation**: Provides cryptographically secure randomness

**Technologies That Require TPM**:
- BitLocker full disk encryption
- Windows Hello for Business (passwordless authentication)
- Credential Guard (protects against Pass-the-Hash attacks)
- Device Health Attestation
- Virtual Smart Cards
- Secure Boot measurements

**Without TPM**:
- Encryption keys stored in software can be extracted
- Boot process cannot be cryptographically verified
- Advanced Windows security features unavailable
- Vulnerable to sophisticated memory and firmware attacks

**Modern Requirement**:
- TPM 2.0 required for Windows 11
- Standard in all modern business-grade devices
- Essential component of hardware-based security
- Recommended by NIST, NSA, and ASD

---

## Firmware & Boot Security

### secureBootEnabled
**Setting**: UEFI Secure Boot must be enabled

**Security Importance**:
- **Bootkit Prevention**: Blocks malware from loading during boot process
- **Firmware Integrity**: Ensures only trusted, signed firmware and bootloaders run
- **Chain of Trust**: Verifies every component from firmware to OS kernel
- **Rootkit Defense**: Prevents kernel-mode malware from persisting across reboots

**How Secure Boot Works**:
1. UEFI firmware verified by hardware manufacturer's key
2. Bootloader verified by Microsoft's key
3. OS kernel verified by bootloader
4. Drivers verified by kernel
5. Each step refuses to load untrusted code

**Attack Types Blocked**:
- **Bootkits**: Malware like TDL4, Rovnix, or BlackLotus
- **Unauthorized OS Loading**: Prevents booting of malicious OS from external media
- **Firmware Rootkits**: UEFI malware like LoJax or MosaicRegressor
- **Ransomware Persistence**: Blocks boot-level ransomware like NotPetya variants

**Real-World Examples**:
- **BlackLotus (2023)**: First UEFI bootkit to bypass Secure Boot (CVE-2022-21894)
- **LoJax (2018)**: UEFI rootkit installed by APT28 (Russian state actors)
- **VPNFilter (2018)**: Firmware malware affecting 500,000+ devices

**Critical for**:
- Windows 11 (hard requirement)
- Enterprise security posture
- Compliance with government security frameworks
- Protection against nation-state threats

---

### earlyLaunchAntiMalwareDriverEnabled
**Setting**: Early Launch Anti-Malware (ELAM) driver must be enabled

**Security Importance**:
- **Boot-Time Protection**: Antimalware loads before other drivers
- **Driver Verification**: Evaluates trustworthiness of drivers during boot
- **Rootkit Detection**: Identifies malicious drivers before they can hide
- **Loading Order Control**: Ensures security software has priority

**How ELAM Works**:
1. ELAM driver is first third-party driver to load (after Windows core)
2. Evaluates each subsequent driver before it loads
3. Classifies drivers as good, bad, or unknown
4. OS decides whether to allow, block, or audit based on classification
5. Windows Defender or third-party antivirus provides ELAM driver

**Protection Against**:
- **Kernel-Mode Rootkits**: Malware running at kernel privilege level
- **Driver-Based Malware**: Malicious drivers with system-level access
- **Persistence Mechanisms**: Boot-time malware that survives reboots
- **Anti-Detection Techniques**: Rootkits that hide from security tools

**Integration with Windows Security**:
- Required for Measured Boot
- Feeds data to Health Attestation service
- Enables attack surface reduction rules
- Supports Windows Defender Application Control

**Why It Matters**:
- Drivers run with highest privilege (kernel mode)
- Malicious drivers can disable all other security controls
- Traditional antivirus loads too late to detect boot-time threats
- Essential for defending against advanced persistent threats (APTs)

---

### codeIntegrityEnabled
**Setting**: Code Integrity (Device Guard/WDAC) must be enabled

**Security Importance**:
- **Execution Control**: Only trusted, signed code can run
- **Application Whitelisting**: Blocks unauthorized applications and scripts
- **Zero-Day Protection**: Prevents exploitation via unsigned malware
- **Living-Off-The-Land Defense**: Blocks misuse of legitimate tools

**Code Integrity Protection Modes**:
- **Kernel Mode Code Integrity (KMCI)**: Blocks unsigned/untrusted kernel drivers
- **User Mode Code Integrity (UMCI)**: Blocks unsigned/untrusted applications
- **Hypervisor Code Integrity (HVCI)**: Uses virtualization to protect code integrity checks

**Attack Types Prevented**:
- **Fileless Malware**: Scripts and executables that don't touch disk
- **Malicious Macros**: Office documents with embedded threats
- **PowerShell Attacks**: Unauthorized scripts and command execution
- **DLL Injection**: Malicious libraries loaded into legitimate processes
- **Code Caves**: Malware injected into legitimate executables

**Enterprise Deployment**:
- Start in audit mode to identify legitimate applications
- Use Microsoft's recommended block rules
- Create custom policies for line-of-business applications
- Deploy in enforced mode after testing

**Maturity Levels**:
- **Basic**: Block known bad software
- **Intermediate**: Allow only signed applications
- **Advanced**: Allow only specific applications (strict whitelist)

**Challenges & Solutions**:
- **Challenge**: Legacy or unsigned LOB applications
- **Solution**: Create catalog files to sign internal applications
- **Challenge**: User resistance to restrictions
- **Solution**: Gradual rollout with user education
- **Challenge**: Policy management complexity
- **Solution**: Use Intune/SCCM for centralized policy deployment

---

## Encryption & Data Protection

### bitLockerEnabled
**Setting**: BitLocker drive encryption must be enabled

**Security Importance**:
- **Data-at-Rest Protection**: Encrypts entire drive, protecting against physical theft
- **Compliance Requirement**: Mandated by most data protection regulations
- **Lost Device Security**: Ensures data is unreadable if device is lost or stolen
- **Secure Disposal**: Makes data recovery impossible after device disposal

**Threat Scenarios Addressed**:
- **Laptop Theft**: Device stolen from car, airport, hotel, or office
- **Disposal/Resale**: Old devices sold or donated without proper data wiping
- **Repair Scenarios**: Device sent for repair with sensitive data on drive
- **Physical Attacks**: Drive removed and connected to forensic hardware
- **Cold Boot Attacks**: Memory dumping to extract encryption keys
- **Evil Maid Attacks**: Physical tampering while device unattended

**BitLocker Protection Features**:
- **Full Volume Encryption**: Encrypts everything including system files and hibernation file
- **AES Encryption**: Uses AES-128 or AES-256 (government-grade encryption)
- **TPM Integration**: Keys sealed in hardware, resistant to extraction
- **Pre-Boot Authentication**: Optional PIN/password before OS loads
- **Network Unlock**: Automatic unlock when connected to corporate network
- **Recovery Keys**: Secure backup for forgotten PINs or hardware failure

**Compliance & Regulations**:
- **GDPR**: Required for personal data protection
- **HIPAA**: Mandated for healthcare data
- **PCI-DSS**: Required for systems handling payment data
- **Essential Eight**: ASD maturity level requirement
- **State Laws**: Required by data breach notification laws in many jurisdictions

**Without BitLocker**:
- All data readable by anyone with physical access
- Regulatory violations and potential fines
- Data breaches from lost/stolen devices
- Reputational damage from preventable data exposure

**Modern Considerations**:
- BitLocker is built-in to Windows Pro/Enterprise (no extra cost)
- Minimal performance impact on modern hardware
- Automatic key escrow to Azure AD/Intune
- Can be deployed remotely via Intune/GPO

---

### storageRequireEncryption
**Setting**: Device storage must be encrypted

**Security Importance**:
- **Comprehensive Protection**: Ensures encryption covers all storage, not just OS drive
- **Removable Media**: Can extend to USB drives and external storage
- **Multi-Drive Systems**: Protects data across multiple internal drives
- **Cloud Storage Sync**: Some policies extend to synchronized cloud folders

**Additional Protection Beyond BitLocker**:
- Applies to all storage volumes (data drives, SD cards, etc.)
- Can enforce encryption on removable storage via policy
- Validates encryption is active and functioning
- Prevents data spillage to unencrypted media

**Enterprise Data Loss Prevention**:
- Stops users from copying data to unencrypted USB drives
- Protects data on secondary hard drives
- Ensures encryption on virtual machines
- Complements Data Loss Prevention (DLP) policies

---

## Firewall Protection

### activeFirewallRequired
**Setting**: Windows Firewall (or equivalent) must be active on all network profiles

**Security Importance**:
- **Network Attack Prevention**: Blocks inbound connections from malicious sources
- **Lateral Movement Defense**: Prevents attackers from spreading through network
- **Port Exposure Control**: Limits which services are accessible remotely
- **Profile-Based Protection**: Different rules for domain, private, and public networks

**Three Network Profiles**:
1. **Domain Profile**: Connected to corporate domain (most permissive)
2. **Private Profile**: Home or trusted networks (moderate restrictions)
3. **Public Profile**: Coffee shops, hotels, airports (most restrictive)

**Attack Types Blocked**:
- **Port Scans**: Reconnaissance attempts to find vulnerable services
- **Remote Exploits**: Attacks targeting services like SMB, RDP, or WinRM
- **Worm Propagation**: Malware spreading via network connections (WannaCry, NotPetya)
- **Command and Control**: Some malware communication channels
- **Lateral Movement**: Attackers jumping from one system to another

**Common Vulnerable Services (If Firewall Disabled)**:
- **SMB (445)**: File sharing exploits (EternalBlue, etc.)
- **RDP (3389)**: Remote access brute-force and exploits
- **WinRM (5985/5986)**: PowerShell remoting attacks
- **NetBIOS (137-139)**: Legacy protocol vulnerabilities
- **LLMNR/NBT-NS**: Name resolution poisoning attacks

**Real-World Impact**:
- **WannaCry (2017)**: Disabled firewalls allowed SMB worm to spread globally
- **NotPetya (2017)**: Exploited open SMB ports for lateral movement
- **Ryuk Ransomware**: Uses open ports to propagate across enterprise networks

**Best Practices**:
- Never disable firewall completely
- Use most restrictive settings for public networks
- Allow only necessary inbound connections
- Monitor firewall logs for attack attempts
- Use host-based firewall + network firewall (defense in depth)

---

## Antivirus & Anti-Malware Protection

### defenderEnabled
**Setting**: Windows Defender Antivirus must be enabled and running

**Security Importance**:
- **Real-Time Threat Detection**: Continuously monitors for malware and suspicious behavior
- **Signature-Based Detection**: Identifies known threats using virus definitions
- **Behavioral Analysis**: Detects unknown threats based on suspicious actions
- **Cloud-Powered Protection**: Leverages Microsoft's global threat intelligence

**Protection Layers**:
- **File Scanning**: Examines files when accessed, downloaded, or executed
- **Process Monitoring**: Watches running programs for malicious behavior
- **Network Inspection**: Analyzes network traffic for threats
- **Browser Protection**: Blocks malicious websites and downloads
- **Exploit Protection**: Mitigates exploitation techniques (DEP, ASLR, etc.)

**Modern Capabilities**:
- **Machine Learning**: AI-powered detection of zero-day threats
- **Sandboxing**: Runs suspicious files in isolated environment
- **Tamper Protection**: Prevents malware from disabling Defender
- **Controlled Folder Access**: Ransomware protection for important folders
- **Attack Surface Reduction**: Rules to block common attack techniques

**Why Windows Defender**:
- Built into Windows (no extra cost)
- Consistently top-rated in independent tests (AV-TEST, AV-Comparatives)
- Deep OS integration and performance optimization
- Automatic updates via Windows Update
- Integrated with Microsoft 365 Defender for enterprise visibility

---

### defenderVersion
**Setting**: Minimum version of Windows Defender signatures/definitions

**Security Importance**:
- **Up-to-Date Protection**: Ensures latest threat signatures are installed
- **Zero-Day Response**: New malware definitions often released within hours of discovery
- **Outbreak Prevention**: Protects against rapidly spreading threats
- **Vulnerability Coverage**: Updates include exploit detection rules

**Signature Update Frequency**:
- Multiple times per day during active outbreaks
- Daily for routine updates
- On-demand updates when new threats detected
- Cloud-delivered protection provides real-time updates

**Why This Matters**:
- New malware variants appear every few seconds globally
- Outdated signatures leave systems vulnerable to recent threats
- Ransomware campaigns often exploit narrow time windows
- Compliance frameworks require current antivirus definitions

---

### signatureOutOfDate
**Setting**: Block access if antivirus signatures are out of date

**Security Importance**:
- **Enforced Currency**: Prevents devices with stale protection from accessing resources
- **Compliance Enforcement**: Ensures all devices meet minimum security baseline
- **Outbreak Containment**: Isolates potentially vulnerable devices during active threats
- **User Accountability**: Encourages users to keep systems updated

**Typical Threshold**: Signatures older than 7-14 days are considered outdated

**Impact on Device Access**:
- Device marked as non-compliant in Intune
- Conditional Access may block access to corporate resources
- User prompted to update before access restored
- Temporary inconvenience prevents larger security incidents

---

### rtpEnabled (Real-Time Protection)
**Setting**: Real-time protection must be enabled in Windows Defender

**Security Importance**:
- **Immediate Threat Response**: Blocks malware at the moment of execution
- **Continuous Monitoring**: Always-on protection unlike scheduled scans
- **Behavioral Detection**: Identifies threats based on actions, not just signatures
- **Zero-Day Defense**: Can block unknown threats using heuristics and AI

**Real-Time Protection Components**:
- **On-Access Scanning**: Files scanned when opened or executed
- **Behavior Monitoring**: Processes watched for suspicious activity
- **Intrusion Prevention**: Network traffic inspected for exploits
- **Script Scanning**: PowerShell, JavaScript, VBScript analyzed before execution

**Without Real-Time Protection**:
- Malware can execute freely until next scheduled scan
- Ransomware can encrypt files before detection
- Exploits succeed before manual scan detects them
- User must rely on scheduled scans (often evaded by malware)

**Performance Considerations**:
- Modern hardware: minimal impact (<5% CPU)
- Optimized to avoid scanning trusted files repeatedly
- Cloud-powered protection reduces local processing
- Users disabling RTP often see negligible performance gain but massive security loss

---

### antivirusRequired
**Setting**: Device must have active antivirus protection

**Security Importance**:
- **Baseline Protection**: Ensures minimum level of malware defense
- **Third-Party Support**: Allows approved non-Microsoft antivirus solutions
- **Defense Layer**: Part of defense-in-depth strategy
- **Regulatory Compliance**: Most frameworks require antivirus protection

**Accepts**:
- Windows Defender (recommended for Microsoft 365 environments)
- Third-party antivirus registered with Windows Security Center
- Enterprise endpoint protection platforms (EPP)

**Validation Method**:
- Checks Windows Security Center API
- Verifies antivirus is running and updated
- Ensures real-time protection is active
- Confirms security product is not in error state

---

### antiSpywareRequired
**Setting**: Device must have active anti-spyware protection

**Security Importance**:
- **Privacy Protection**: Blocks software that monitors user activity
- **Credential Theft Prevention**: Stops keyloggers and password stealers
- **Data Exfiltration Defense**: Prevents unauthorized transmission of sensitive data
- **Adware/PUP Protection**: Blocks potentially unwanted programs

**Types of Spyware Blocked**:
- **Keyloggers**: Record keystrokes to steal passwords
- **Screen Scrapers**: Capture screenshots of sensitive information
- **Banking Trojans**: Steal financial credentials (e.g., Zeus, Emotet)
- **Information Stealers**: Exfiltrate documents, cookies, saved passwords
- **Surveillance Software**: Monitor user activity without consent
- **Adware**: Displays unwanted ads and tracks browsing

**Modern Spyware Threats**:
- Often bundled with legitimate-looking software
- Difficult to detect without specialized tools
- Can be remotely controlled by attackers
- Frequently used in corporate espionage and APTs

---

## Operating System Version Control

### osMinimumVersion & osMaximumVersion
**Setting**: Acceptable range of Windows OS versions

**Security Importance**:
- **Vulnerability Management**: Ensures devices run supported OS versions with security patches
- **End-of-Life Protection**: Blocks unsupported OS versions (Windows 7, 8, etc.)
- **Feature Availability**: Modern security features require recent OS versions
- **Zero-Day Risk**: Older OS versions have unpatched vulnerabilities

**Why Minimum Version Matters**:
- **Windows 10 19041 (2004)**: Includes critical security features
  - Windows Defender Application Guard improvements
  - Enhanced sign-in security
  - DNS over HTTPS support
  - Improved ransomware protection
  
**Unsupported Versions (Critical Risk)**:
- **Windows 7**: End of support January 2020 (no security updates)
- **Windows 8.1**: End of support January 2023 (no security updates)
- **Windows 10 versions < 21H2**: Out of support, known vulnerabilities

**Known Exploits in Unsupported Versions**:
- **BlueKeep (CVE-2019-0708)**: Windows 7/2008 RDP vulnerability
- **EternalBlue (MS17-010)**: Windows 7/8 SMB vulnerability (WannaCry)
- **PrintNightmare (CVE-2021-34527)**: Print Spooler vulnerability
- Hundreds of unpatched vulnerabilities accumulating over time

**Maximum Version Considerations**:
- Control rollout of new Windows versions
- Ensure application compatibility testing completed
- Prevent automatic upgrades before validation
- Typically set to null (allow latest) in most environments

**Best Practice**:
- Minimum: Windows 10 21H2 (19044) or later
- Ideal: Windows 11 with latest updates
- Block: All Windows 7/8/8.1 systems
- Strategy: Stay within Microsoft's support lifecycle

---

## Threat Protection & Advanced Security

### deviceThreatProtectionEnabled
**Setting**: Microsoft Defender for Endpoint (MDE) integration enabled

**Security Importance**:
- **Advanced Threat Detection**: Goes beyond traditional antivirus
- **Endpoint Detection & Response (EDR)**: Detailed visibility into attacks
- **Automated Investigation**: AI-powered incident analysis and response
- **Threat Intelligence**: Integration with Microsoft's global threat data

**Capabilities Beyond Traditional Antivirus**:
- **Attack Timeline**: Complete reconstruction of attack chain
- **Behavioral Analysis**: Identifies sophisticated attack techniques (MITRE ATT&CK)
- **File Detonation**: Suspicious files analyzed in cloud sandbox
- **Live Response**: Security team can remotely investigate devices
- **Threat Hunting**: Proactive searching for threats across fleet
- **Integration**: Connects with SIEM, SOAR, and security stack

**Advanced Threats Detected**:
- **Advanced Persistent Threats (APTs)**: Nation-state actors
- **Fileless Malware**: Memory-only attacks without file artifacts
- **Living-Off-The-Land**: Misuse of legitimate tools (PowerShell, WMI, etc.)
- **Lateral Movement**: Attackers spreading through network
- **Credential Theft**: Pass-the-Hash, Pass-the-Ticket attacks
- **Ransomware**: Early detection before encryption begins

**Real-World Detection Examples**:
- Detects SolarWinds-style supply chain attacks
- Identifies Cobalt Strike beacons (common in ransomware)
- Catches credential dumping (Mimikatz, etc.)
- Recognizes ransomware pre-encryption behaviors

---

### deviceThreatProtectionRequiredSecurityLevel
**Setting**: Minimum acceptable threat level for device access

**Security Importance**:
- **Risk-Based Access**: Blocks high-risk devices from corporate resources
- **Conditional Access**: Integrates with Azure AD for dynamic policy enforcement
- **Threat Containment**: Isolates compromised devices automatically
- **Compliance Enforcement**: Ensures devices meet security thresholds before access

**Threat Levels**:
- **Secured**: No threats detected, all security controls functioning
- **Low**: Minor issues (outdated signatures, low-severity alerts)
- **Medium**: Moderate threats detected, requires attention
- **High**: Severe threats detected, device should be isolated
- **Not Available**: Cannot determine threat level (compliance check failed)

**Conditional Access Integration**:
1. Device attempts to access corporate resource (Email, SharePoint, etc.)
2. Azure AD checks device threat level via MDE
3. If threat level exceeds policy threshold:
   - Access denied
   - User notified to contact IT
   - Security team alerted
4. Device can only access resources after remediation

**Enterprise Use Cases**:
- **Zero Trust**: Continuous verification of device trustworthiness
- **Incident Response**: Automatic containment during active compromise
- **Risk Management**: Different access levels based on threat posture
- **Compliance**: Demonstrate security controls for audits

**Recommended Settings**:
- **Most Restrictive**: Block devices with medium or higher threats
- **Balanced**: Block devices with high threats only
- **Least Restrictive**: Block only devices with confirmed compromise
- **ASD Recommendation**: Unavailable (rely on other controls if MDE not deployed)

---

### configurationManagerComplianceRequired
**Setting**: Microsoft Endpoint Configuration Manager (MECM/SCCM) compliance required

**Security Importance**:
- **Configuration Baseline Enforcement**: Ensures devices meet organizational standards
- **Patch Management Validation**: Verifies required updates are installed
- **Application Control**: Confirms approved software is installed and configured
- **Policy Compliance**: Validates device configuration matches approved baseline

**Configuration Manager Compliance Checks**:
- Security update compliance
- Configuration baseline adherence
- Software deployment status
- Hardware inventory accuracy
- Certificate validity
- Registry and file settings
- Custom scripts and rules

**Enterprise Scenarios**:
- **Hybrid Management**: Co-management with Intune
- **On-Premises Systems**: Devices not cloud-managed
- **Legacy Applications**: Software not supported in Intune
- **Complex Policies**: Advanced configuration requiring MECM

**ASD Guidance** (null/not enforced):
- Modern cloud-first approach prefers Intune
- MECM adds complexity in pure cloud environments
- Consider for hybrid or on-premises scenarios
- Not required if using Intune exclusively

---

## Mutually Exclusive Settings

### passwordComplexity vs passwordRequiredType
**Security Note**: These settings serve similar purposes but use different APIs

**Why Only One Can Be Enforced**:
- Microsoft Graph API limitation
- Both control password complexity requirements
- `passwordRequiredType` is newer and more flexible
- Setting both creates API conflicts

**Recommended Approach**:
- Use `passwordRequiredType` (modern method)
- Set to "deviceDefault" for Windows complexity rules
- Ignore `passwordComplexity` (legacy setting)
- ASD Blueprint uses `passwordRequiredType`

---

## Defense in Depth Strategy

### Why Multiple Controls Matter

**Layered Security Model**:
```
Physical Security (Device) → Firmware (Secure Boot, TPM)
         ↓
Boot Protection (ELAM, Measured Boot)
         ↓
OS Security (Code Integrity, Encryption)
         ↓
Network Security (Firewall, Network Protection)
         ↓
Endpoint Protection (Defender, EDR)
         ↓
Access Control (Passwords, MFA)
         ↓
Data Protection (Encryption, DLP)
```

**No Single Point of Failure**:
- If one control fails, others still provide protection
- Attackers must defeat multiple layers to succeed
- Increases cost and complexity for attackers
- Provides multiple detection opportunities

**Real-World Attack Chains Broken by These Controls**:

1. **Ransomware Attack**:
   - Blocked by: Email filtering → Defender → Code Integrity → Controlled Folder Access → BitLocker (limits damage)

2. **Pass-the-Hash Attack**:
   - Blocked by: TPM → Credential Guard → Defender for Endpoint → Network segmentation

3. **Physical Theft**:
   - Blocked by: Password → BitLocker → TPM → Secure Boot (prevents offline attacks)

4. **Supply Chain Attack**:
   - Blocked by: Code Integrity → Secure Boot → ELAM → Defender → EDR

---

## Compliance Frameworks Alignment

### ASD Essential Eight
These settings directly support Essential Eight mitigation strategies:
- **Application Control**: Code Integrity, Defender
- **Patch Applications**: OS version controls
- **Patch Operating Systems**: Windows Update enforcement
- **Multi-Factor Authentication**: Windows Hello (requires TPM)
- **Regular Backups**: BitLocker protects backup data

### NIST Cybersecurity Framework
- **Identify**: Asset inventory (device compliance reporting)
- **Protect**: Encryption, access controls, secure boot
- **Detect**: Defender, EDR, real-time protection
- **Respond**: Conditional access, device isolation
- **Recover**: Recovery keys, data protection

### CIS Controls
- **CIS Control 4**: Secure Configuration (compliance policies)
- **CIS Control 5**: Account Management (password policies)
- **CIS Control 8**: Audit Log Management (health attestation)
- **CIS Control 10**: Malware Defenses (Defender settings)
- **CIS Control 14**: Security Awareness (enforced security)

### GDPR / Data Protection
- **Article 32**: Security of Processing (encryption, access control)
- **Article 5**: Data Security Principles (confidentiality via BitLocker)
- **Breach Notification**: Encryption reduces breach scope

---

## Cost of Non-Compliance

### Security Incident Costs (2024 Average)
- **Data Breach**: $4.45 million average cost (IBM)
- **Ransomware**: $5.13 million including downtime and recovery
- **Credential Theft**: $4.3 million average cost
- **Insider Threat**: $6.8 million average cost

### Specific Incident Examples
- **Unencrypted Laptop Theft**: $100,000 - $500,000 (notification, credit monitoring, fines)
- **Malware Outbreak**: $1 million - $10 million (remediation, downtime, reputation)
- **Ransomware**: $200,000 - $2 million (ransom, recovery, business interruption)

### Regulatory Fines
- **GDPR**: Up to €20 million or 4% of global revenue
- **HIPAA**: Up to $1.5 million per violation category per year
- **PCI-DSS**: $5,000 - $100,000 per month until compliant

### Indirect Costs
- Loss of customer trust and reputation
- Competitive disadvantage
- Insurance premium increases
- Executive and board liability
- Legal fees and settlements

---

## Implementation Priority

### Critical (Deploy First)
1. **BitLocker**: Protect against physical theft
2. **Password Requirements**: Block unauthorized access
3. **Defender Enabled**: Basic malware protection
4. **Firewall Active**: Block network attacks
5. **OS Minimum Version**: Ensure supported, patchable systems

### High Priority (Deploy Soon)
6. **Secure Boot**: Prevent firmware/boot attacks
7. **TPM Required**: Enable hardware-based security
8. **Real-Time Protection**: Active threat response
9. **Device Health Attestation**: Verify device trustworthiness
10. **Code Integrity**: Application control

### Medium Priority (Plan for Deployment)
11. **ELAM**: Boot-time malware protection
12. **Inactivity Timeout**: Unattended device protection
13. **Signature Currency**: Current threat definitions
14. **Threat Protection**: Advanced threat detection (MDE)

### Ongoing Optimization
15. **Password Policies**: Balance security and usability
16. **OS Version Control**: Stay current with Windows releases
17. **Monitoring & Refinement**: Adjust based on threat landscape

---

## Conclusion

Every setting tested by `asd-wincomp-get.ps1` serves a specific security purpose backed by real-world attack patterns and incident data. These controls work together to:

✅ **Prevent** attacks before they succeed (secure boot, code integrity, firewall)  
✅ **Detect** threats quickly (Defender, EDR, health attestation)  
✅ **Contain** compromised devices (conditional access, threat levels)  
✅ **Protect** data even when devices are lost (BitLocker, encryption)  
✅ **Comply** with industry standards and regulations  
✅ **Reduce** financial and reputational risk  

The ASD Blueprint for Secure Cloud represents cumulative knowledge from thousands of security incidents and decades of defensive experience. Implementing these controls significantly reduces attack surface and improves security posture.

**Remember**: Security is not about perfection—it's about making attacks too difficult, too expensive, and too detectable for most adversaries to succeed.

---

**References**:
- ASD's Blueprint for Secure Cloud: https://blueprint.asd.gov.au/
- ASD Essential Eight: https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- Microsoft Security Baselines: https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-security-configuration-framework/
- Verizon Data Breach Investigations Report: https://www.verizon.com/business/resources/reports/dbir/
- IBM Cost of a Data Breach Report: https://www.ibm.com/security/data-breach

**Last Updated**: November 19, 2025
