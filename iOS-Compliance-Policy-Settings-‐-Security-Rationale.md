## Overview

This document explains the security importance of each iOS/iPadOS compliance policy setting tested by the `asd-ioscomp-get.ps1` script. Understanding these security controls helps organizations make informed decisions about their mobile endpoint security posture and align with the Australian Signals Directorate (ASD) Blueprint for Secure Cloud.

---

## Passcode Security Settings

### passcodeRequired

**Setting:** Require users to have a passcode to unlock iOS/iPadOS devices

**Security Importance:**

• **Primary Defense:** Passcodes are the first line of defense against unauthorized physical access to mobile devices
• **Data Protection:** Prevents casual access to sensitive data if a device is lost, stolen, or left unattended
• **Compliance:** Required by most regulatory frameworks (HIPAA, PCI-DSS, GDPR, etc.)
• **Attack Prevention:** Without passcode protection, attackers gain immediate access to all data, applications, email, and network resources

**Risks Without This Control:**

• Anyone can access the device and all corporate data
• Email, documents, and cached credentials are immediately accessible
• Device can be used to pivot into corporate networks
• Personal and corporate data exposed to unauthorized access

**Mobile-Specific Risks:**

• Mobile devices are more easily lost or stolen than desktops
• Devices often contain sensitive business and personal data
• Access to authenticator apps, email, and cloud storage
• Corporate apps and VPN configurations accessible

---

### passcodeBlockSimple

**Setting:** Block simple passcodes (sequential, repeated, or common patterns)

**Security Importance:**

• **Brute Force Resistance:** Simple passcodes like "0000", "1234", or "1111" can be cracked in seconds
• **Pattern Recognition:** Prevents easily observed passcode patterns
• **Shoulder Surfing Defense:** Complex patterns harder to observe and remember
• **Reduced Attack Surface:** Forces users to create passcodes with actual entropy

**Examples of Blocked Patterns:**

• Sequential numbers: 123456, 654321, 0000
• Repeated digits: 1111, 9999
• Simple patterns: 1357, 2468
• Ascending/descending sequences

**Real-World Impact:**

• Most common passcodes (0000, 1234) represent 20% of all passcodes
• Simple passcodes can be guessed by observation alone
• Automated tools try simple passcodes first
• Prevents "lazy" passcode selection that undermines security

---

### passcodeMinimumLength

**Setting:** Minimum number of characters required in passcodes (ASD recommends 15+)

**Security Importance:**

• **Exponential Complexity:** Each additional character exponentially increases cracking time
• **Brute Force Mitigation:** Longer passcodes take significantly longer to guess
• **Biometric Complement:** Strong passcode backs up Face ID/Touch ID when they fail
• **Supports Alphanumeric:** Enables use of memorable passphrases

**Cracking Time Comparison (iOS passcode):**

• 4 digits (10,000 combinations): ~10 minutes
• 6 digits (1 million combinations): ~11 hours
• 8 characters, alphanumeric: ~6 months
• 15 characters, complex: ~30,000+ years

**ASD Reasoning for 15 Characters:**

• Balances security with mobile usability
• Supports passphrase approach
• Resists sophisticated attacks
• Aligns with desktop security standards
• Biometrics reduce frequent passcode entry burden

**iOS Passcode Features:**

• Automatic data protection encryption tied to passcode
• Progressive delays after failed attempts
• Option to erase data after 10 failed attempts
• Biometric fallback reduces typing burden

---

### passcodeRequiredType

**Setting:** Type of passcode complexity required (alphanumeric, numeric)

**Security Importance:**

• **Character Set Diversity:** Alphanumeric requires mix of letters, numbers, and symbols
• **Predictability Prevention:** Forces variation that resists pattern-based attacks
• **Keyspace Expansion:** More character types = exponentially more possible combinations
• **Policy Enforcement:** Ensures consistent security baseline across all iOS devices

**Passcode Type Options:**

• **alphanumeric:** Letters, numbers, and special characters (most secure)
• **numeric:** Numbers only (less secure but better than nothing)
• **deviceDefault:** Uses iOS default complexity rules

**Comparison:**

• 6-digit numeric: 1 million combinations
• 6-character alphanumeric (lowercase only): 308 million combinations
• 6-character alphanumeric (mixed case + numbers): 56 billion combinations
• 8-character alphanumeric (full): 218 trillion combinations

**Best Practice:**

• Use alphanumeric for maximum security
• Combine with biometric authentication (Face ID/Touch ID)
• Enable "Require Alphanumeric Value" policy
• Consider user experience with biometric backup

---

### passcodeMinutesOfInactivityBeforeLock

**Setting:** Time before device automatically locks due to inactivity (ASD recommends immediate or very short timeout)

**Security Importance:**

• **Unattended Device Protection:** Automatically secures devices when users step away
• **Shoulder Surfing Prevention:** Limits window for visual eavesdropping
• **Public Space Security:** Critical for mobile devices used in airports, cafes, transit
• **Data Exposure Control:** Minimizes time sensitive data is visible on screen

**Attack Scenarios Prevented:**

• **Opportunistic Access:** Someone picking up unattended device
• **Visual Surveillance:** Camera-based data harvesting in public spaces
• **Theft While Active:** Device stolen while unlocked and in use
• **Social Engineering:** Physical access enables app access, data viewing

**Mobile-Specific Considerations:**

• Devices frequently left on tables, desks, in cars
• Public usage exposes screens to observation
• Theft opportunity is higher for portable devices
• Balance between security and convenience (biometrics help)

**Best Practice Timing:**

• High-security environments: Immediate (30 seconds)
• Standard business: 2-5 minutes
• Public-facing roles: 1-2 minutes
• Use biometrics to reduce inconvenience

**ASD Recommendation:**

• Setting to 0 or very low value (immediate lock)
• Face ID/Touch ID makes frequent unlocking seamless
• Protects against quick-grab theft scenarios

---

### passcodeExpirationDays

**Setting:** Number of days before passcode must be changed (ASD recommends 365 days)

**Security Importance (Nuanced):**

• **Traditional View:** Regular changes limit exposure time of compromised passcodes
• **Modern Perspective:** Frequent changes often lead to weaker passcodes and predictable patterns
• **NIST Guidance:** Passcode expiration no longer recommended unless compromise suspected
• **ASD Approach:** Annual expiration balances security with usability

**Why ASD Sets This to 365 Days:**

• Long, complex passcodes (15+ characters) are sufficiently strong
• Too-frequent expiration leads to predictable patterns (Summer2024!, Summer2025!)
• Mobile users more likely to write down or simplify passcodes if changed often
• Biometric authentication reduces passcode exposure
• Focus on passcode complexity rather than frequent rotation

**When Expiration IS Important:**

• Known credential compromise or breach
• Regulatory requirements that mandate expiration
• High-turnover environments (shared devices, contractors)
• Device used by multiple people temporarily

**Mobile Considerations:**

• Biometrics reduce passcode entry frequency
• Users less likely to comply with strict policies on personal devices (BYOD)
• Balance security with user adoption and compliance

---

### passcodePreviousPasscodeBlockCount

**Setting:** Number of previous passcodes that cannot be reused (ASD recommends 5)

**Security Importance:**

• **Password Cycling Prevention:** Stops users from rotating through small set of passcodes
• **Historical Breach Protection:** Prevents reuse of passcodes that may have been compromised
• **Compliance:** Many frameworks require passcode history
• **Change Effectiveness:** Ensures passcode changes actually improve security

**Common Scenarios Without This Control:**

• User changes passcode from "Summer2024!" to "Summer2025!" repeatedly
• Rapid cycling through favorite passcodes to return to preferred one
• Reusing old passcode that was compromised in previous breach

**ASD Approach (5 previous passcodes):**

• Reasonable balance preventing immediate reuse
• With annual expiration, prevents 5-year cycle
• Sufficient to break simple rotation patterns
• Not so large as to encourage weak passcode selection

**Mobile-Specific Considerations:**

• Users may have fewer memorized passcodes than for desktop
• Biometric authentication reduces memory burden
• History should prevent obvious patterns but remain practical

---

### passcodeMinimumCharacterSetCount

**Setting:** Minimum number of character set types required (uppercase, lowercase, numbers, symbols)

**Security Importance:**

• **Character Diversity:** Requires mixing different character types
• **Keyspace Expansion:** Each character set multiplies possible combinations
• **Pattern Breaking:** Prevents single-type passcodes (all numbers, all lowercase)
• **Complexity Enforcement:** Ensures minimum level of unpredictability

**Character Set Categories:**

1. Lowercase letters (a-z)
2. Uppercase letters (A-Z)
3. Numbers (0-9)
4. Special characters (!@#$%^&*)

**Security Impact by Character Set Count:**

• **1 character set (numeric only):** 10^n combinations
• **2 character sets (lowercase + numbers):** 36^n combinations
• **3 character sets (mixed case + numbers):** 62^n combinations
• **4 character sets (all types):** 94^n combinations

**ASD Recommendation (1):**

• Minimum of one character set ensures at least letters OR numbers
• With 15+ character length requirement, even single set provides strong security
• Balances security with mobile keyboard usability
• Alphanumeric requirement handles complexity

---

## Device Security Settings

### securityBlockJailbrokenDevices

**Setting:** Block devices that have been jailbroken or rooted

**Security Importance:**

• **Platform Integrity:** Jailbreaking bypasses iOS security controls
• **Malware Risk:** Jailbroken devices can install unapproved/malicious apps
• **Sandboxing Bypass:** Apps can escape sandbox and access other app data
• **Security Feature Disable:** Jailbreaking often disables core iOS protections

**What Jailbreaking Enables:**

• Installation of apps from outside App Store (no Apple vetting)
• Modification of system files and settings
• Removal of security restrictions
• Access to sensitive system APIs
• Installation of tweaks that bypass security controls

**Attack Scenarios on Jailbroken Devices:**

• **Malware Installation:** Trojans, spyware, keyloggers from untrusted sources
• **Data Exfiltration:** Apps can access data from other apps
• **Credential Theft:** Bypass keychain protections
• **Network Attacks:** Install tools for man-in-the-middle attacks
• **Persistence:** Malware can survive app deletion

**Corporate Risk:**

• Corporate data accessible to malicious apps
• VPN credentials and certificates at risk
• Email and document access compromised
• Compliance violations (HIPAA, PCI-DSS prohibit jailbroken devices)
• Loss of mobile device management (MDM) enforcement

**Detection Methods:**

• iOS checks for Cydia (jailbreak app store)
• System file integrity checks
• Security framework validation
• Unauthorized system modifications detected

**Why This is Critical:**

• Jailbreaking is intentional removal of security controls
• Cannot trust security posture of jailbroken device
• Corporate data should never be accessible on compromised device
• No way to ensure policies are enforced on jailbroken device

---

### deviceThreatProtectionEnabled

**Setting:** Mobile Threat Defense (MTD) integration enabled

**Security Importance:**

• **Mobile-Specific Threats:** Detects threats unique to mobile devices
• **Network Protection:** Identifies malicious WiFi, man-in-the-middle attacks
• **App Analysis:** Detects malicious or risky apps
• **Phishing Defense:** Protects against mobile phishing attacks

**Mobile Threat Defense Capabilities:**

• **Malicious App Detection:** Identifies trojans, spyware, and risky apps
• **Network Security:** Detects rogue WiFi access points and man-in-the-middle attacks
• **OS Vulnerability Analysis:** Identifies unpatched iOS vulnerabilities
• **Phishing Protection:** Blocks malicious SMS/iMessage and web links
• **Configuration Analysis:** Detects insecure device settings

**Threats Specific to Mobile:**

• **Malicious WiFi:** Fake access points in coffee shops, airports
• **SMS Phishing (Smishing):** Fake messages impersonating banks, IT dept
• **Malicious Profiles:** Installation of unauthorized configuration profiles
• **App-Based Threats:** Credential stealers disguised as legitimate apps
• **Zero-Click Exploits:** Advanced attacks requiring no user interaction (Pegasus, etc.)

**Real-World Mobile Threats:**

• **Pegasus Spyware:** Nation-state surveillance software (NSO Group)
• **Banking Trojans:** Mobile malware targeting financial apps
• **Fake VPN Apps:** Malicious apps disguised as security tools
• **Enterprise App Clones:** Fake versions of corporate apps

**Enterprise Value:**

• Extends Conditional Access to mobile threat posture
• Provides visibility into mobile security risks
• Enables risk-based access decisions
• Protects corporate data on personal devices (BYOD)

**MTD Solutions:**

• Microsoft Defender for Endpoint (mobile)
• Zimperium
• Lookout
• Check Point Harmony Mobile
• Pradeo

---

### deviceThreatProtectionRequiredSecurityLevel

**Setting:** Minimum acceptable threat level for device access (ASD recommends medium)

**Security Importance:**

• **Risk-Based Access:** Blocks high-risk devices from corporate resources
• **Conditional Access:** Integrates with Azure AD for dynamic policy enforcement
• **Threat Containment:** Isolates compromised devices automatically
• **Compliance Enforcement:** Ensures devices meet security thresholds

**Threat Levels:**

• **Secured:** No threats detected, all security controls functioning
• **Low:** Minor issues (outdated OS, low-severity app risks)
• **Medium:** Moderate threats detected (risky WiFi, suspicious apps)
• **High:** Severe threats detected (malware, network attacks, jailbreak)
• **Not Available:** Cannot determine threat level

**Conditional Access Integration:**

1. User attempts to access corporate resource (Email, SharePoint, etc.)
2. Azure AD checks device threat level via MTD
3. If threat level exceeds policy threshold:
   - Access denied
   - User notified to contact IT or remediate
   - Security team alerted
4. Device can only access resources after remediation

**ASD Recommendation (Medium):**

• Block devices with medium or higher threats
• Allows low-severity issues while blocking meaningful risks
• Balances security with user productivity
• Provides time for remediation before complete lockout

**Example Scenarios:**

• **Low Threat:** Outdated iOS version → Allow with warning
• **Medium Threat:** Connected to suspicious WiFi → Block access, require network change
• **High Threat:** Jailbroken device → Permanent block until issue resolved

---

## Operating System Version Control

### osMinimumVersion & osMaximumVersion

**Setting:** Acceptable range of iOS/iPadOS versions

**Security Importance:**

• **Vulnerability Management:** Ensures devices run supported iOS versions with security patches
• **Zero-Day Protection:** Recent iOS versions include fixes for actively exploited vulnerabilities
• **Feature Availability:** Modern security features require recent OS versions
• **Compatibility:** Ensures MDM and app compatibility

**Why Minimum Version Matters:**

• **iOS 14.8.1:** Includes critical security patches for known exploits
• **iOS 15+:** Enhanced privacy controls, iCloud Private Relay, Hide My Email
• **iOS 16+:** Lockdown Mode, Rapid Security Response, Safety Check
• **iOS 17+:** Advanced phishing protection, stolen device protection

**Unsupported Versions (Critical Risk):**

• **iOS 12 and earlier:** End of support, no security updates
• **iOS 13:** Limited support, missing critical security features
• **iOS 14 (early versions):** Known exploits (Pegasus, etc.)

**Known Exploits in Older Versions:**

• **Pegasus (NSO Group):** Zero-click exploit via iMessage (iOS 14)
• **FORCEDENTRY:** Zero-click exploit in iOS 14.4-14.6
• **Trident:** iOS 9 exploit chain (CVE-2016-4655, 4656, 4657)
• **Checkm8:** Hardware bootrom exploit affecting iPhone X and earlier

**osMinimumBuildVersion:**

• More granular than version number
• Ensures specific security patches are applied
• Example: iOS 14.8.1 (build 18H107) includes critical security fixes
• Useful for targeting specific vulnerability patches

**ASD Recommendation:**

• **Minimum Version:** iOS 14.8.1 or later
• **Minimum Build:** 18H107 (includes zero-day patches)
• **Ideal:** iOS 16+ for modern security features
• **Maximum Version:** Typically null (allow latest) after testing

**Best Practice:**

• Monitor iOS security updates from Apple
• Allow 30-90 days for enterprise compatibility testing
• Mandate updates within 60 days of critical security patches
• Use Conditional Access to block outdated devices

---

## App Security Settings

### managedEmailProfileRequired

**Setting:** Require email to be accessed through managed (corporate) email profile

**Security Importance:**

• **Data Segregation:** Separates corporate and personal email
• **Policy Enforcement:** Corporate email policies applied consistently
• **Data Loss Prevention:** Prevents forwarding corporate email to personal accounts
• **Remote Wipe:** Enables selective wipe of corporate email without affecting personal data

**Why This Matters:**

• **BYOD Security:** Protects corporate data on personal devices
• **Compliance:** Required by many data protection frameworks
• **Conditional Access:** Can enforce additional authentication for corporate email
• **Data Leakage Prevention:** Controls copy/paste, forwarding, and sharing

**What Managed Email Profiles Provide:**

• Corporate email configuration (Exchange, Office 365)
• Certificate-based authentication
• S/MIME encryption
• Data loss prevention policies
• Remote wipe capability for corporate data only

**ASD Approach (false/not enforced):**

• Modern authentication (OAuth) may be preferred over profiles
• Outlook app provides similar protections without profile requirement
• Consider organizational workflow and user experience
• Evaluate based on data sensitivity and compliance requirements

---

## Additional Security Controls

### advancedThreatProtectionRequiredSecurityLevel

**Setting:** Microsoft Defender for Endpoint required security level (ASD recommends medium)

**Security Importance:**

• **Unified Threat Protection:** Same threat protection across mobile and desktop
• **EDR for Mobile:** Endpoint detection and response on iOS devices
• **Enterprise Visibility:** Centralized threat view across all endpoints
• **Automated Response:** Integration with Microsoft security ecosystem

**Capabilities:**

• Jailbreak detection
• Malicious app identification
• Network threat detection
• Phishing protection
• Vulnerability assessment
• Configuration assessment

**Integration Benefits:**

• Unified security portal (Microsoft 365 Defender)
• Correlation with desktop/cloud threats
• Automated investigation and remediation
• Threat intelligence sharing across organization

**Threat Levels (Same as deviceThreatProtectionRequiredSecurityLevel):**

• **Secured:** No threats detected
• **Low:** Minor issues
• **Medium:** Moderate threats
• **High:** Severe threats requiring immediate action

---

## Defense in Depth Strategy

### Why Multiple Controls Matter

**Layered Mobile Security Model:**

```
Physical Security (Device)
         ↓
Passcode/Biometric (Access Control)
         ↓
OS Security (iOS Sandboxing, Code Signing)
         ↓
Jailbreak Detection (Platform Integrity)
         ↓
Network Security (VPN, Threat Detection)
         ↓
App Security (Managed Apps, MAM)
         ↓
Threat Detection (MTD, Defender)
         ↓
Data Protection (Encryption, DLP)
```

**No Single Point of Failure:**

• If one control fails, others still provide protection
• Attackers must defeat multiple layers to succeed
• Increases cost and complexity for attackers
• Provides multiple detection opportunities

**Real-World Attack Chains Broken by These Controls:**

1. **Mobile Malware Attack:**
   - Blocked by: App Store review → Jailbreak block → MTD detection → Defender
2. **Network Eavesdropping:**
   - Blocked by: VPN → Threat detection → Conditional Access → App encryption
3. **Physical Theft:**
   - Blocked by: Passcode → Biometric → Data encryption → Remote wipe
4. **Phishing Attack:**
   - Blocked by: MTD → Defender → Conditional Access → Managed apps

---

## Compliance Frameworks Alignment

### ASD Essential Eight

These settings directly support Essential Eight mitigation strategies:

• **Application Control:** Jailbreak detection, managed apps
• **Patch Applications:** iOS app updates
• **Patch Operating Systems:** OS version controls
• **Multi-Factor Authentication:** Biometric + passcode
• **Regular Backups:** iCloud backup protection

### NIST Cybersecurity Framework

• **Identify:** Device inventory (MDM enrollment)
• **Protect:** Passcode policies, encryption, jailbreak detection
• **Detect:** MTD, Defender for Endpoint
• **Respond:** Conditional access, device wipe
• **Recover:** iCloud backup, device re-enrollment

### CIS Controls

• **CIS Control 1:** Inventory (MDM enrollment)
• **CIS Control 4:** Secure Configuration (compliance policies)
• **CIS Control 5:** Account Management (passcode policies)
• **CIS Control 8:** Malware Defenses (MTD, Defender)
• **CIS Control 10:** Data Recovery (backup protection)

### GDPR / Data Protection

• **Article 32:** Security of Processing (encryption, access control)
• **Article 5:** Data Security Principles (confidentiality via passcodes)
• **Breach Notification:** Encryption and remote wipe reduce breach scope

---

## Cost of Non-Compliance

### Security Incident Costs (2024 Average)

• **Mobile Data Breach:** $4.45 million average cost (IBM)
• **Lost/Stolen Device:** $100,000 - $500,000 (notification, credit monitoring)
• **Mobile Malware:** $500,000 - $2 million (remediation, downtime)
• **Insider Threat via Mobile:** $6.8 million average cost

### Specific Mobile Incident Examples

• **Unencrypted Mobile Device Loss:** $100,000 - $500,000 per incident
• **Jailbroken Device Compromise:** $1 million - $5 million
• **Mobile Phishing Success:** $200,000 - $1 million
• **BYOD Data Leakage:** $500,000 - $2 million

### Regulatory Fines

• **GDPR:** Up to €20 million or 4% of global revenue
• **HIPAA:** Up to $1.5 million per violation category per year
• **State Privacy Laws:** Variable by jurisdiction

### Indirect Costs

• Loss of customer trust and reputation
• Competitive disadvantage
• Insurance premium increases
• Legal fees and settlements
• Employee productivity loss

---

## Implementation Priority

### Critical (Deploy First)

1. **passcodeRequired:** Basic access control
2. **passcodeMinimumLength (15+):** Strong passcode enforcement
3. **securityBlockJailbrokenDevices:** Platform integrity
4. **osMinimumVersion:** Supported, patched OS
5. **passcodeBlockSimple:** Prevent weak passcodes

### High Priority (Deploy Soon)

6. **passcodeRequiredType (alphanumeric):** Maximum passcode complexity
7. **passcodeMinutesOfInactivityBeforeLock:** Unattended device protection
8. **deviceThreatProtectionEnabled:** Mobile threat defense
9. **passcodeExpirationDays (365):** Annual passcode refresh
10. **passcodePreviousPasscodeBlockCount (5):** Prevent passcode reuse

### Medium Priority (Plan for Deployment)

11. **deviceThreatProtectionRequiredSecurityLevel (medium):** Risk-based access
12. **osMinimumBuildVersion:** Granular patch enforcement
13. **managedEmailProfileRequired:** Email data segregation (if applicable)
14. **advancedThreatProtectionRequiredSecurityLevel:** Unified threat protection

### Ongoing Optimization

15. **Passcode Policies:** Balance security and usability with biometrics
16. **OS Version Control:** Stay current with iOS releases
17. **Monitoring & Refinement:** Adjust based on mobile threat landscape
18. **User Education:** Train on mobile security best practices

---

## Conclusion

Every setting tested by `asd-ioscomp-get.ps1` serves a specific security purpose backed by real-world mobile attack patterns and incident data. These controls work together to:

✅ **Prevent attacks before they succeed** (passcode, jailbreak detection, MTD)  
✅ **Detect threats quickly** (Defender, threat protection, OS checks)  
✅ **Contain compromised devices** (Conditional Access, threat levels)  
✅ **Protect data even when devices are lost** (passcode, encryption, remote wipe)  
✅ **Comply with industry standards and regulations**  
✅ **Reduce financial and reputational risk**

The ASD Blueprint for Secure Cloud represents cumulative knowledge from thousands of security incidents and decades of defensive experience. Implementing these controls significantly reduces mobile attack surface and improves overall security posture.

**Remember:** Mobile security is especially critical because:
- Devices are easily lost or stolen
- Used in untrusted networks (public WiFi)
- Contain both personal and corporate data
- Often used for multi-factor authentication
- Provide access to corporate email and cloud resources

**References:**

• ASD's Blueprint for Secure Cloud: https://blueprint.asd.gov.au/
• ASD Essential Eight: https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight
• Apple Platform Security: https://support.apple.com/guide/security/welcome/web
• NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
• Microsoft Intune Documentation: https://learn.microsoft.com/en-us/mem/intune/
• Verizon Data Breach Investigations Report: https://www.verizon.com/business/resources/reports/dbir/
• IBM Cost of a Data Breach Report: https://www.ibm.com/security/data-breach

---

**Last Updated:** November 25, 2025  
**Script:** asd-ioscomp-get.ps1  
**Policy:** ASD iOS/iPadOS Compliance Policy
