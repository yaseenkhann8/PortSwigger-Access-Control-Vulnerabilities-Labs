# Lab 01: Unprotected Admin Functionality

**Category:** Broken Access Control  
**Type:** Vertical Access Control  
**Difficulty:** Apprentice  
**Status:** ✅ Solved

---

## Objective

The lab has an unprotected admin panel. The goal is to delete
the user `carlos` to solve the lab.

---

## Recon Steps
1. Checked `robots.txt` for disallowed paths (a common recon
habit, since `robots.txt` is meant for search engine
crawlers but often accidentally reveals hidden/sensitive
paths developers didn't want indexed):

### Step 1 — robots.txt revealing the hidden path
![robots.txt exposing /administrator-panel](../screenshots/lab01-robots.txt.png)

2. The disallowed path itself was the clue — navigated
   directly to it: /administrator-panel
   ### Step 2 — Accessed admin panel without authorization
![Unprotected admin panel showing users](../screenshots/lab01-admin-panel.png)

3.Lab Solved

### Step 3 — Lab solved confirmation
![Lab 01 solved after deleting carlos](../screenshots/lab01-solved.png)
---

## Exploitation

Clicked **Delete** next to the user `carlos` directly from
the exposed panel.

Response: `User deleted successfully!`

Lab marked as **Solved**.

---

## Root Cause

This is a textbook case of **"security through obscurity"**
as the sole protection mechanism. The developer assumed that
since the admin panel wasn't linked anywhere in the normal
site navigation, users would never find it — but:

- `robots.txt` is **not a security control**; it only asks
well-behaved search engine crawlers not to index a page.
- The server **never verified** whether the requesting user
actually had admin privileges before rendering the panel
or executing the delete action.
- Once the URL was known (via `robots.txt`), there was
**zero additional authorization check** blocking access.

---

## Why This Matters

Relying on a hidden/unlinked URL instead of an actual
server-side permission check means **anyone who discovers
the path** — through `robots.txt`, a leaked link, browser
history, or simple guessing — gets full admin functionality
with no verification at all.

---

## Remediation

- Enforce server-side role/permission checks on every
admin-only endpoint, independent of whether the URL is
publicly linked.
- Never rely on `robots.txt`, obscure paths, or hidden UI
elements as a security boundary.
- Return a `403 Forbidden` for any non-admin user attempting
to access admin-only functionality, regardless of whether
they reached it via a guessed or known URL.

