Welcome to the SecurityValidator wiki!

### Why Make This Tool?

Even though Macs are generally more secure than other computing platforms, that does not mean that there are zero security risks. Remember when the Sparkle framework was compromised? Even legitimate, well-intentioned apps were introducing vulnerabilities if they used Sparkle. As a result, more and more InfoSec departments want some sort of assurance that the software being installed on company devices is legitimate and won't introduce risk to the company.

At the same time, more and more Mac admins are looking to automate the process of finding new installer packages, repackaging them if necessary, and uploading them to their company's MDM/Munki server so they can spend their time on other things. The new release of software never ends, so automating this is key to an admin's sanity.

These two goals seem as though they are diametrically opposed to each other. Tools like AutoPkg or Installomator make it easy to keep software up to date, but by default only provide limited recipe-specific security validation. You can use tools like [Suspicious Package](https://mothersruin.com/software/SuspiciousPackage) and [Apparency](https://mothersruin.com/software/Apparency) to give InfoSec the peace of mind they crave, but they slow down or completely break your automation workflows.

Enter SecurityValidator.

SecurityValidator is an AutoPkg processor that replicates the functionality of Suspicious Package and Apparency using native macOS tools, all within your existing AutoPkg-based workflows. In short, it makes sure that the .pkg or the app within a .dmg is notarized and is signed by the correct Developer ID. For app bundles, it goes a step further and inspects all of the macOS-specific components as well, including third party frameworks such as Sparkle. When inserted into an existing AutoPkg workflow before the step where you upload the newly built package to your software repository, it will ensure that your entire recipe stops if anything out of the ordinary is detected.

## **Key Features**

* **Gatekeeper & Notarization Validation:** Leverages native `spctl` to ensure the installer has been notarized by Apple and hasn't been revoked.
* **Deep Component Scanning:** Recursively inspects every Mach-O binary and nested bundle (`.framework`, `.appex`, etc.) within an application to verify internal signing consistency. Interpreted scripts and non-native resource files are intentionally excluded, as macOS code signing does not apply to them and enforcing signatures would produce false positives.
* **Exploit Mitigation:**
  * **Symlink Escape Detection:** Prevents "Time-of-Check to Time-of-Use" (TOCTOU) attacks by ensuring symlinks don't point to sensitive system directories (e.g., `/etc` or `/private/var`).
  * **Permission Hardening:** Automatically flags dangerous file modes, such as `World-Writable` files or `Setuid/Setgid` bits that could lead to Local Privilege Escalation (LPE).
* **Performant by Design:** Uses magic-byte header analysis for Mach-O detection, ensuring that even massive applications like Google Chrome or Microsoft Teams are scanned in seconds.
* **Developer ID Allowlisting:** Matches all components against a curated `team_ids.txt` file, allowing for flexible support of third-party frameworks while blocking unknown actors.