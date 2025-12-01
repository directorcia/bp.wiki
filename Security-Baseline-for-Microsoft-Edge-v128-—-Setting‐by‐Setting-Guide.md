# Security Baseline for Microsoft Edge v128 — Setting-by-Setting Guide

This guide explains every individual control in the Edge Security Baseline (v128) used by `asd-edgebl-set.ps1`, including what is configured and why it strengthens security. Each entry includes the friendly name, the configured value, and the security rationale. Where applicable, additional operational notes are provided.

Baseline metadata:
- Template: Security Baseline for Microsoft Edge
- Version: 128
- Platform: Windows 10
- Total settings: 19

---

## 1) Extension Install Blocklist
- **Definition ID:** `extensions_extensioninstallblocklist`
- **Configured Value:** Enabled (`_1`) with list: `*`
- **Effect:** Blocks installation of all extensions.
- **Why it improves security:** Browser extensions frequently introduce excessive permissions, supply-chain risk, and exfiltration vectors. A global blocklist (`*`) eliminates unvetted extensions, preventing malware, adware, and credential-stealing add-ons from running. Organizations can later allow-list vetted extensions via separate policy.
- **Operational note:** Pair with an allow-list if specific extensions are required for business processes.

## 2) Basic Authentication Over HTTP
- **Definition ID:** `httpauthentication_basicauthoverhttpenabled`
- **Configured Value:** Disabled (`_0`)
- **Effect:** Blocks Basic Auth over non-HTTPS connections.
- **Why it improves security:** Basic Auth sends credentials in a simple, often base64-encoded format. Over HTTP, credentials can be intercepted. Disabling it enforces use of secure transport (HTTPS) and modern auth schemes.

## 3) HTTP Authentication Schemes
- **Definition ID:** `httpauthentication_authschemes`
- **Configured Value:** Enabled (`_1`) with schemes: `ntlm,negotiate`
- **Effect:** Limits accepted authentication schemes to NTLM and Negotiate (Kerberos).
- **Why it improves security:** Restricting to enterprise-grade schemes reduces exposure to weaker or deprecated mechanisms. Kerberos via Negotiate offers mutual authentication and strong encryption; NTLM is retained for compatibility.
- **Operational note:** Validate application compatibility; remove NTLM in highly restricted environments if feasible.

## 4) Native Messaging (User-Level Hosts)
- **Definition ID:** `nativemessaging_nativemessaginguserlevelhosts`
- **Configured Value:** Disabled (`_0`)
- **Effect:** Disallows user-level native messaging hosts.
- **Why it improves security:** Native messaging bridges the browser to local executables. Disabling user-level hosts mitigates privilege escalation and data exfiltration vectors introduced by unapproved apps.

## 5) Insecure Private Network Requests Allowed
- **Definition ID:** `privatenetworkrequestsettings_insecureprivatenetworkrequestsallowed`
- **Configured Value:** Disabled (`_0`)
- **Effect:** Blocks website requests to private network resources from insecure contexts.
- **Why it improves security:** Prevents public websites (or injected scripts) from reaching internal endpoints (CSRF-like scenarios), protecting intranet services from cross-origin abuse.

## 6) Microsoft Defender SmartScreen
- **Definition ID:** `smartscreen_smartscreenenabled`
- **Configured Value:** Enabled (`_1`)
- **Effect:** Enables SmartScreen protection.
- **Why it improves security:** SmartScreen checks sites and downloads against reputation and malicious indicators, reducing phishing, malware, and drive-by attacks.

## 7) SmartScreen — Potentially Unwanted Apps (PUA)
- **Definition ID:** `smartscreen_smartscreenpuaenabled`
- **Configured Value:** Enabled (`_1`)
- **Effect:** Blocks PUA (adware, bundlers, deceptive software).
- **Why it improves security:** Prevents low-quality, risky software from being installed silently or bundled, reducing attack surface and user confusion.

## 8) SmartScreen — Prevent Prompt Override (Web)
- **Definition ID:** `smartscreen_preventsmartscreenpromptoverride`
- **Configured Value:** Enabled (`_1`)
- **Effect:** Users cannot bypass SmartScreen warnings for unsafe sites.
- **Why it improves security:** Enforces policy decisions; prevents risky user behavior and social engineering bypasses.

## 9) SmartScreen — Prevent Prompt Override (Files)
- **Definition ID:** `smartscreen_preventsmartscreenpromptoverrideforfiles`
- **Configured Value:** Enabled (`_1`)
- **Effect:** Users cannot bypass SmartScreen warnings for unsafe downloads.
- **Why it improves security:** Stops users from ignoring file-based malware warnings, reducing initial infection vectors.

## 10) Typosquatting Checker
- **Definition ID:** `typosquattingchecker_typosquattingcheckerenabled`
- **Configured Value:** Enabled (`_1`)
- **Effect:** Warns users about domains resembling popular sites.
- **Why it improves security:** Detects lookalike domains used in phishing and credential theft.

## 11) IE Mode — Reload in IE Mode Button
- **Definition ID:** `internetexplorerintegrationreloadiniemodeallowed`
- **Configured Value:** Disabled (`_0`)
- **Effect:** Hides/blocks UI to reload pages in IE mode.
- **Why it improves security:** Reduces accidental exposure to legacy rendering paths with weaker security. Limits IE mode to explicit, controlled scenarios.

## 12) SSL Error Override Allowed
- **Definition ID:** `sslerroroverrideallowed`
- **Configured Value:** Disabled (`_0`)
- **Effect:** Prevents bypassing SSL/TLS certificate errors.
- **Why it improves security:** Enforces proper certificate validation, protecting against MITM, spoofing, and misconfiguration exploitation.

## 13) IE Mode — Zone Identifier for MHT Files
- **Definition ID:** `internetexplorerintegrationzoneidentifiermhtfileallowed`
- **Configured Value:** Disabled (`_0`)
- **Effect:** Blocks IE zone identifier processing for MHT files.
- **Why it improves security:** MHT (MHTML) can embed active content; disabling related legacy handling reduces risk from archival/legacy formats.

## 14) Dynamic Code Settings (Parent)
- **Definition ID:** `dynamiccodesettings`
- **Configured Value:** Enabled (`_1`)
- **Effect:** Applies dynamic code policy; see child setting for behavior.
- **Why it improves security:** Central control point for dynamic code execution policies.

### 14a) Dynamic Code Settings — Behavior
- **Definition ID:** `dynamiccodesettings_dynamiccodesettings`
- **Configured Value:** Disabled (`_0`) within the enabled parent context
- **Effect:** Disables dynamic code settings behavior that would otherwise allow unsafe dynamic code.
- **Why it improves security:** Restricts dynamically generated code (e.g., eval/JIT pathways) that can be abused for runtime injection and exploitation.

## 15) Application-Bound Encryption
- **Definition ID:** `applicationboundencryptionenabled`
- **Configured Value:** Enabled (`_1`)
- **Effect:** Binds encryption to the Edge application context.
- **Why it improves security:** Protects sensitive data at rest by coupling decryption ability to the trusted browser/app, limiting data theft via process hijack.

## 16) Block Legacy Extension Points
- **Definition ID:** `browserlegacyextensionpointsblockingenabled`
- **Configured Value:** Enabled (`_1`)
- **Effect:** Blocks legacy hooks used by toolbars/add-ons.
- **Why it improves security:** Prevents older, vulnerable injection points used by malware to hook browser processes.

## 17) Site Per Process (Site Isolation)
- **Definition ID:** `siteperprocess`
- **Configured Value:** Enabled (`_1`)
- **Effect:** Isolates each site into its own process.
- **Why it improves security:** Limits cross-site data leakage, mitigates Spectre-like side-channel risks, and confines compromise impact.

## 18) IE Mode — Toolbar Button
- **Definition ID:** `internetexplorermodetoolbarbuttonenabled`
- **Configured Value:** Disabled (`_0`)
- **Effect:** Hides the IE mode toolbar button.
- **Why it improves security:** Reduces casual or accidental use of IE mode and legacy flows; keeps legacy use controlled by policy.

## 19) SharedArrayBuffer Unrestricted Access
- **Definition ID:** `sharedarraybufferunrestrictedaccessallowed`
- **Configured Value:** Disabled (`_0`)
- **Effect:** Blocks unrestricted `SharedArrayBuffer` access.
- **Why it improves security:** SAB can be exploited in high-resolution timers and side-channel attacks; restricting access mitigates Spectre-class vulnerabilities.

---

## Operational Guidance
- Assign policies to test groups first; monitor compatibility.
- Where business requires specific extensions, use allow-listing and keep the global blocklist.
- Validate legacy app needs before enabling any IE mode features.
- Monitor Intune compliance and user feedback post-deployment.

## References
- ASD Blueprint: Security Baseline for Microsoft Edge
- Microsoft Learn: Intune Security Baselines
- Microsoft Edge Enterprise Security Guidance
