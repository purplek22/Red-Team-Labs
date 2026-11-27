# Preignition — Writeup

> **Platform:** Hack The Box (Starting Point) **Difficulty:** Very Easy **OS:** Linux **Status:** Starting Point

---

## Summary

A web server was running an admin login page that was not linked anywhere on the site but was discoverable through directory brute forcing. The page accepted default credentials (`admin:admin`), and logging in revealed the flag.

---

## 1. Enumeration / Recon

Ran an Nmap scan to identify open ports and services:

```bash
nmap -sV -p80 10.129.228.37
```

**Findings:**

- Port 80 — HTTP — nginx (a web server)

With only a web server exposed, the next step was web enumeration.

---

## 2. Directory Brute Forcing

The main page had no obvious links, so I used Gobuster to brute force hidden pages/directories ("dir busting"):

```bash
gobuster dir -u http://10.129.228.37 -w /usr/share/wordlists/dirb/common.txt -x php
```

**Finding:** Gobuster discovered `admin.php`, returning an HTTP **200** status code (confirming the page exists and loads).

---

## 3. Exploitation

1. Visited the discovered page in the browser:

   ```
   http://10.129.228.37/admin.php
   ```

   This loaded an admin login form.
2. Tried **default credentials**:

   ```
   Username: admin
   Password: admin
   ```
3. The login succeeded, and the flag was displayed on the resulting admin page.

---

## 4. Impact

An unauthenticated attacker could locate a hidden admin panel through simple directory brute forcing and log in using default credentials. This grants administrative access to the application with no prior knowledge, which could expose sensitive data or functionality and serve as a foothold into the wider system.

---

## 5. Remediation

- **Change default credentials** — never leave `admin:admin` (or any vendor default) in place.
- **Enforce a strong password policy** on all admin accounts.
- **Restrict access** to admin pages (IP allowlisting, authentication before the page loads, or moving it off a predictable path).
- Consider rate limiting / lockout to slow credential guessing.

---

## 6. Lessons Learned / Tools Used

- **Tools:** nmap (recon), Gobuster (dir busting).
- **Dir busting = directory brute forcing** — throws a wordlist at the server to find unlinked pages.
- **Wordlists live in `/usr/share/wordlists/`** — browse to find them (`ls /usr/share/wordlists/`), don't memorize paths.
- **Key concept:** web targets are read by **URL** (browser or `curl`), NOT `cat` — `cat` only works on a machine you have shell access to. Shell = `cat`; web = URL.
- **Status codes:** a 200 confirmed the discovered page was real.
