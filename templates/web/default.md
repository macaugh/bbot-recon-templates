# Web Application Reconnaissance: {{ host }}

**Scan Date**: {{ scan_date }}
**Technology**: {{ technology }}
**URL**: {{ url }}
{% if ip_address %}**IP Address**: {{ ip_address }}{% endif %}
{% if ports %}**Open Ports**: {{ ports | join(', ') }}{% endif %}

## Automated Findings

### Detected Vulnerabilities
{% if vulnerabilities %}
{% for vuln in vulnerabilities %}
- **{{ vuln.severity }}**: {{ vuln.description }}
{% endfor %}
{% else %}
- No vulnerabilities detected by automated scan
{% endif %}

### Findings
{% if findings %}
{% for finding in findings %}
- {{ finding.description }}
{% endfor %}
{% else %}
- No significant findings from automated scan
{% endif %}

## Manual Testing Checklist

### 1. Information Gathering
- [ ] Review robots.txt and sitemap.xml
- [ ] Check security.txt (/.well-known/security.txt)
- [ ] Enumerate subdomains and virtual hosts
- [ ] Identify web server and technology stack
- [ ] Review HTTP headers for security misconfigurations
- [ ] Check for .git, .svn, .env exposed files
- [ ] Look for backup files (.bak, ~, .old)

### 2. Authentication & Session Management
- [ ] Test for weak/default credentials
- [ ] Check password policy enforcement
- [ ] Test password reset functionality
- [ ] Look for session fixation vulnerabilities
- [ ] Test session timeout configuration
- [ ] Check for insecure session tokens
- [ ] Test logout functionality
- [ ] Look for authentication bypass

### 3. Authorization & Access Control
- [ ] Test for horizontal privilege escalation (IDOR)
- [ ] Test for vertical privilege escalation
- [ ] Check for missing function-level access control
- [ ] Test direct object references
- [ ] Verify authorization checks on all endpoints

### 4. Input Validation
- [ ] Test for SQL injection (GET/POST parameters)
- [ ] Test for NoSQL injection
- [ ] Test for LDAP injection
- [ ] Test for command injection
- [ ] Test for XML injection
- [ ] Test for template injection (SSTI)
- [ ] Test path traversal vulnerabilities

### 5. Cross-Site Scripting (XSS)
- [ ] Test for reflected XSS (GET/POST parameters)
- [ ] Test for stored XSS (user inputs, file uploads)
- [ ] Test for DOM-based XSS
- [ ] Check for XSS in error messages
- [ ] Test file upload XSS (SVG, HTML uploads)

### 6. Cross-Site Request Forgery (CSRF)
- [ ] Check for CSRF tokens on state-changing operations
- [ ] Test CSRF token validation
- [ ] Test CSRF protection on sensitive endpoints
- [ ] Check for SameSite cookie attributes

### 7. File Upload
- [ ] Test for unrestricted file upload
- [ ] Check file type validation (client and server-side)
- [ ] Test for path traversal in filenames
- [ ] Check for file size restrictions
- [ ] Test for code execution via file upload
- [ ] Verify uploaded files are not directly accessible

### 8. Business Logic
- [ ] Test for race conditions
- [ ] Check for price/quantity manipulation
- [ ] Test workflow bypass
- [ ] Look for logic flaws in multi-step processes
- [ ] Test edge cases and boundary values

### 9. API Security
- [ ] Enumerate API endpoints
- [ ] Test for broken object level authorization
- [ ] Test for mass assignment
- [ ] Check for API rate limiting
- [ ] Test for sensitive data exposure
- [ ] Check API authentication mechanisms

### 10. Security Headers
- [ ] Verify Content-Security-Policy
- [ ] Check X-Frame-Options
- [ ] Verify X-Content-Type-Options
- [ ] Check Strict-Transport-Security (HSTS)
- [ ] Verify X-XSS-Protection
- [ ] Check Referrer-Policy
- [ ] Verify Permissions-Policy

### 11. SSL/TLS Configuration
- [ ] Test SSL/TLS version support
- [ ] Check cipher suite configuration
- [ ] Verify certificate validity
- [ ] Test for SSL stripping
- [ ] Check for mixed content issues

### 12. Information Disclosure
- [ ] Check for verbose error messages
- [ ] Look for comments in source code
- [ ] Test for directory listing
- [ ] Check for exposed admin panels
- [ ] Look for sensitive data in URLs
- [ ] Check for information leakage in HTTP headers

## Tools & Commands

### Reconnaissance
```bash
# Directory enumeration
ffuf -u {{ url }}/FUZZ -w /path/to/wordlist.txt -mc 200,301,302,401,403

# Technology detection
whatweb {{ url }}

# SSL/TLS testing
testssl {{ host }}

# Header analysis
curl -I {{ url }}
```

### Vulnerability Scanning
```bash
# Nuclei scan
nuclei -u {{ url }} -t cves/ -t exposures/ -t vulnerabilities/

# Nikto scan
nikto -h {{ url }}
```

### Fuzzing
```bash
# Parameter fuzzing
ffuf -u "{{ url }}?FUZZ=test" -w /path/to/parameters.txt

# POST parameter fuzzing
ffuf -u {{ url }} -X POST -d "FUZZ=test" -w /path/to/parameters.txt
```

### Manual Testing
```bash
# Check for exposed files
curl {{ url }}/.git/config
curl {{ url }}/.env
curl {{ url }}/backup.sql

# Test HTTP methods
curl -X OPTIONS {{ url }}
curl -X PUT {{ url }}/test.txt -d "test"
curl -X DELETE {{ url }}/test.txt
```

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [HackTricks Web Pentesting](https://book.hacktricks.xyz/pentesting-web/web-vulnerabilities-methodology)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

## Notes

```
[Add your testing notes here]


```

---
*Generated by BBOT Recon Methodology Module*
*Template: web/default.md v1.0*
