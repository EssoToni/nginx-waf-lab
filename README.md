# Web Application Firewall Lab: Nginx + ModSecurity + OWASP CRS

*Nginx with ModSecurity v3 and OWASP Core Rule Set blocking malicious requests.*

## Overview

This project builds a fully functional **Web Application Firewall (WAF)** lab using **Nginx 1.25.4** compiled from source, **ModSecurity v3** (libmodsecurity) as the WAF engine, and the **OWASP Core Rule Set (CRS)** for attack detection. The setup demonstrates how to protect web applications against common threats such as SQL injection, cross‑site scripting (XSS), and path traversal by inspecting HTTP traffic and blocking malicious requests. The lab is designed to be reproducible on an Ubuntu VM and serves as a foundation for understanding WAF deployment, tuning, and logging.

## Objectives

- Compile and install **Nginx** with dynamic ModSecurity module support.
- Build and install **ModSecurity v3** from source.
- Integrate the **OWASP CRS** to provide comprehensive attack detection rules.
- Configure Nginx to enforce **blocking** when anomaly threshold is exceeded.
- Enable and verify **audit logging** for security events.
- Perform functional tests to confirm that malicious requests are blocked (HTTP 403).
- Document the entire process, including encountered pitfalls and solutions.

## Technologies Used

| Component               | Purpose                                                       |
|-------------------------|---------------------------------------------------------------|
| **Nginx 1.25.4**        | High‑performance web server (compiled from source)           |
| **ModSecurity v3**      | Open‑source WAF engine (libmodsecurity)                      |
| **OWASP Core Rule Set** | Community‑driven rules for detecting web attacks             |
| **Ubuntu 22.04/24.04**  | Host operating system for the lab                            |
| **Build tools**         | `gcc`, `make`, `autoconf`, etc. for compilation              |
| **curl**                | Command‑line HTTP client for testing                         |

## Architecture
```text
[Internet / Client] ─── HTTP Request ───> [Nginx + ModSecurity]
│
┌────────────┴────────────┐
│ OWASP CRS Rules │
│ (anomaly scoring) │
└────────────┬────────────┘
│
┌────────────▼────────────┐
│ Request analysis │
│ – Block if score ≥ 2 │
└────────────┬────────────┘
│
┌────────────▼────────────┐
│ Backend web server │
│ (or static content) │
└─────────────────────────┘
```


The WAF sits in front of the web application, inspects every request, assigns an anomaly score based on matching rules, and either forwards the request (if score below threshold) or returns a `403 Forbidden` response.

## Setup & Installation (Summary)

The full step‑by‑step guide is available in the repository. Key stages:

1. **Prepare the system**: install build tools and dependencies.
2. **Build ModSecurity v3** from source (`/opt/ModSecurity`).
3. **Clone the ModSecurity‑Nginx connector**.
4. **Download and compile Nginx 1.25.4** with the dynamic module.
5. **Configure Nginx** to load the module and enable ModSecurity.
6. **Create ModSecurity configuration tree**, copy recommended config and unicode mapping.
7. **Deploy OWASP CRS** and adjust anomaly threshold for lab testing.
8. **Start Nginx** and validate with functional tests.

## Testing & Validation

After completing the installation, run the following tests to confirm the WAF is functioning:

| Test Payload (URL‑encoded)                | Expected Result       |
|--------------------------------------------|-----------------------|
| `/?id=1%27%20OR%201%3D1--` (SQLi)          | HTTP 403 Forbidden    |
| `/?q=%3Cscript%3Ealert(1)%3C/script%3E` (XSS) | HTTP 403 Forbidden |
| `/?file=../../../../etc/passwd` (path traversal) | HTTP 403 Forbidden |

```bash
curl -i "http://localhost/?id=1%27%20OR%201%3D1--"
curl -i "http://localhost/?q=%3Cscript%3Ealert(1)%3C/script%3E"
curl -i "http://localhost/?file=../../../../etc/passwd"
```

All should return 403 Forbidden. Check the audit log:
```bash

tail -f /usr/local/nginx/logs/modsec_audit.log
```

Audit entries show the rule ID, matched data, anomaly score, and request details.

## Results

  Nginx + ModSecurity compiled and running with dynamic module.

  OWASP CRS successfully loaded and triggered on malicious payloads.

  Anomaly threshold lowered to 2 for immediate blocking in lab mode.

  Audit logging operational, capturing detailed event information.

  All test requests correctly blocked with 403 responses.

## Lessons Learned

  Compilation from source gives full control but requires careful dependency management.

  Dynamic module loading (--add-dynamic-module) is essential to avoid static linking issues.

  Configuration path mismatches can waste time; always verify with nginx -T.

  unicode.mapping must be copied into the ModSecurity configuration tree to avoid startup errors.

  Audit logs are indispensable for tuning and understanding why a request was blocked.

  Anomaly threshold tuning is critical in production; a low threshold may cause false positives.

  Systemd integration is not provided by default; for production, create a service file or use a supervisor.

## Future Improvements

  Tune CRS rules to reduce false positives and adjust paranoia levels.

  Integrate with a SIEM (e.g., ELK stack) by forwarding audit logs.

  Add TLS/SSL encryption to protect traffic in transit.

  Automate the entire build process with Ansible or a shell script.

  Containerize the WAF using Docker for easier deployment.

  Implement rate limiting and IP reputation features.

---
Author: Esso Maléki TONINZIBA
