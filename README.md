# PortSwigger Web Security Academy — Access Control Vulnerabilities Labs

Hands-on write-ups, recon methodologies, exploitation steps, and remediation notes for Access Control Vulnerabilities on PortSwigger Web Security Academy, tested using Burp Suite.


**Author:** [Yaseen Khan](https://www.linkedin.com/in/yaseenkhann8) | **Focus:** Web Application Penetration Testing & VAPT

---

## Completed Labs ( `1 / 13` )

| # | Lab Title | Difficulty | Technique / Vulnerability Type | Write-Up |
| :--- | :--- | :--- | :--- | :--- |
| 01 | Unprotected admin functionality | Apprentice | Vertical Access Control (`robots.txt`) | [View Write-Up](./access-control-vulnerabilities/Lab-01-Unprotected-Admin-Functionality.md) |
| 02 | Unprotected admin functionality with unpredictable URL | Apprentice | Vertical Access Control (JS Analysis) | [View Write-Up](./access-control-vulnerabilities/Lab-02-Unprotected-Admin-Unpredictable-URL.md) |
| 03 | User role controlled by request parameter | Apprentice | Vertical Access Control (Cookie Manipulation) | *Pending* |
| 04 | User role can be modified in user profile | Apprentice | Vertical Access Control (JSON Parameter) | *Pending* |
| 05 | User ID controlled by request parameter | Apprentice | Horizontal Access Control (IDOR) | *Pending* |
| 06 | User ID controlled by request parameter, with unpredictable user IDs | Apprentice | Horizontal Access Control (GUID Leak) | *Pending* |
| 07 | User ID controlled by request parameter with data leakage in redirect | Apprentice | Horizontal Access Control (Redirect Leak) | *Pending* |
| 08 | User ID controlled by request parameter with password disclosure | Apprentice | Horizontal Access Control (Password Leak) | *Pending* |
| 09 | Insecure direct object references | Apprentice | Horizontal Access Control (Static File IDOR) | *Pending* |
| 10 | URL-based access control can be circumvented | Practitioner | Vertical Access Control (`X-Original-URL`) | *Pending* |
| 11 | Method-based access control can be circumvented | Practitioner | Vertical Access Control (`POST` to `GET`) | *Pending* |
| 12 | Multi-step process with no access control on one step | Practitioner | Context-Dependent Access Control | *Pending* |
| 13 | Referer-based access control | Practitioner | Vertical Access Control (`Referer` Header) | *Pending* |

## Tools & Methodology
- **Burp Suite** (Proxy, Repeater, Built-in Browser)
- **Browser DevTools** (Source Code & JavaScript Inspection)
