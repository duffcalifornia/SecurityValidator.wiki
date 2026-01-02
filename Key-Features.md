## **Key Features**

* **Gatekeeper & Notarization Validation:** Leverages native `spctl` to ensure the installer has been notarized by Apple and hasn't been revoked.
* **Deep Component Scanning:** Recursively inspects every Mach-O binary and nested bundle (`.framework`, `.appex`, etc.) within an application to verify internal signing consistency. Interpreted scripts and non-native resource files are intentionally excluded, as macOS code signing does not apply to them and enforcing signatures would produce false positives.
* **Exploit Mitigation:**
  * **Symlink Escape Detection:** Prevents "Time-of-Check to Time-of-Use" (TOCTOU) attacks by ensuring symlinks don't point to sensitive system directories (e.g., `/etc` or `/private/var`).
  * **Permission Hardening:** Automatically flags dangerous file modes, such as `World-Writable` files or `Setuid/Setgid` bits that could lead to Local Privilege Escalation (LPE).
* **Performant by Design:** Uses magic-byte header analysis for Mach-O detection, ensuring that even massive applications like Google Chrome or Microsoft Teams are scanned in seconds.
* **Developer ID Allowlisting:** Matches all components against a curated `team_ids.txt` file, allowing for flexible support of third-party frameworks while blocking unknown actors.