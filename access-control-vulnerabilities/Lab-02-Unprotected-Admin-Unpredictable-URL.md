# Lab 02: Unprotected Admin Functionality with Unpredictable URL

**Category:** Access Control Vulnerabilities  
**Type:** Vertical Access Control  
**Difficulty:** Apprentice  
**Status:** ✅ Solved

---

## Objective

The lab has an unprotected admin panel located at an unpredictable URL. The goal is to discover the hidden endpoint and delete the user `carlos`.

---

## Recon Steps

1. Checked common admin paths (`/admin`) and `/robots.txt` — neither revealed any administrative endpoints.
2. Inspected the homepage source code (`Ctrl + U` / `view-source:`) to analyze client-side HTML and JavaScript.
3. Found an inline `<script>` block conditionally rendering the admin navigation link based on a client-side `isAdmin` boolean flag, hardcoding the hidden path `/admin-jee01e`:
 
   ```javascript
   var isAdmin = false;
   if (isAdmin) {
       var topLinksTag = document.getElementsByClassName("top-links")[0];
       var adminPanelTag = document.createElement('a');
       adminPanelTag.setAttribute('href', '/admin-jee01e');
       adminPanelTag.innerText = 'Admin panel';
       topLinksTag.append(adminPanelTag);
   }
   
Exploitation
1. Navigated directly to the discovered endpoint:
```
/admin-jee01e
```
![Client-side JavaScript revealing /admin-jee01e](../screenshots/lab02-source-code.png)

2. The admin panel loaded without requiring authentication or administrative privileges.

3. Clicked Delete next to carlos to solve the lab.
![Lab 02 solved after deleting carlos](../screenshots/lab02-solved.png)


## Root Cause
Client-Side Authorization Logic: The application relied on a client-side JavaScript variable (isAdmin = false) to hide the UI link rather than enforcing access control on the server.

Hardcoded Sensitive Routes: Exposing privileged routes in front-end JavaScript makes "unpredictable" URLs trivial to discover via source code review.

Missing Server-Side Verification: The /admin-jee01e endpoint performed no server-side session or role validation before serving the panel or processing user deletion.

## Remediation
Never hardcode sensitive or administrative routes inside client-side HTML or JavaScript sent to unauthenticated or low-privilege users.

Enforce strict server-side role-based access control (RBAC) checks on every administrative endpoint and action, returning 403 Forbidden for unauthorized requests.
