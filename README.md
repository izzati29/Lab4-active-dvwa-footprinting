# Lab 4: Active Activity — Individual

**Name:** [Noor Izzati Nadzirah Binti Suratman]
---

## 1. Target setup (Victim)

- **Target:** DVWA, an intentionally vulnerable training application (not a real app).
- **Target URL:** `http://localhost/DVWA/`
- **Setup:** DVWA running locally in XAMPP on Windows.
- **Observed components:** Apache 2.4.58, PHP 8.0.30, MariaDB 10.4.32. DVWA reported its version as unknown.
- **Scope:** Testing was limited to this local DVWA instance. No external target was tested.

### Environment evidence

![PHP details](screenshots/environment-php.png)

![Apache details](screenshots/environment-apache-php.png)

![MariaDB details](screenshots/environment-database.png)

## 2. Own host (Attacker)

- The same Windows computer, using Chrome to access `localhost`.
- Method: DVWA browser interface, SQL Injection and Reflected XSS modules.
- Security level set to **Low** for the main findings, plus a basic SQL Injection observation at **Medium**.

![DVWA security level set to Low](screenshots/security-level-low.png)

## 3. Findings, Evidence, Limitations

### F1 — SQL Injection at Low

**Baseline:** Entering `1` returned one seeded user record (admin).
**Test input:** `1' OR '1'='1`
**Observed result:** The response displayed five seeded user records instead of only the record for ID 1.

**Interpretation:** The input changed the query condition and caused it to return multiple records. This confirms SQL injection behavior in this DVWA module at Low.

**Potential impact:** In a real application, a similar flaw could expose additional records available to the query. This test used only DVWA sample data.

**Recommendation:** Use parameterized queries or prepared statements for database operations.

![SQL Injection baseline](screenshots/sqli-baseline.png)

![SQL Injection result at Low](screenshots/sqli-low.png)

### F2 — Reflected XSS at Low

**Test input:** `<script>alert('DVWA local test')</script>` in the name field.
**Observed result:** A browser alert displaying "DVWA local test" appeared from `localhost`.

**Interpretation:** The submitted input was reflected into the DVWA page and executed as JavaScript in the browser.

**Potential impact:** In a real application, a crafted link could cause script to run in a visitor's browser. I did not test against other users or access anyone's data.

**Recommendation:** Encode untrusted output for its HTML context. A Content Security Policy can provide additional defense in depth.

![Reflected XSS input form](screenshots/reflected-xss-form.png)

![Reflected XSS alert](screenshots/reflected-xss-alert.png)

![Reflected XSS page after the alert](screenshots/reflected-xss-result.png)

### Medium-level observation

At Medium, the SQL Injection form offered a dropdown with IDs 1–5. Selecting ID 1 returned one seeded record. I did not test a crafted request at Medium, so this observation does not prove that the server-side code is secure.

![DVWA security level set to Medium](screenshots/security-level-medium.png)

![SQL Injection Medium baseline](screenshots/sqli-medium-baseline.png)

### Limitations

- Testing was limited to a local DVWA installation and its seeded data.
- The two confirmed findings were tested at Low.
- The Medium observation used the normal dropdown form; I did not test a modified request at that level.
- DVWA reported its version as unknown. These results do not establish vulnerabilities in any real application.

## References

- [DVWA SQL Injection Low source](https://github.com/digininja/DVWA/blob/master/vulnerabilities/sqli/source/low.php)
- [DVWA Reflected XSS Low source](https://github.com/digininja/DVWA/blob/master/vulnerabilities/xss_r/source/low.php)
