# Django Framework Reconnaissance: {{ host }}

**Scan Date**: {{ scan_date }}
**Framework**: Django{{ ' ' + version if version else '' }}
**URL**: {{ url }}
{% if ip_address %}**IP Address**: {{ ip_address }}{% endif %}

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

### 1. Django-Specific Enumeration
- [ ] Identify Django version (via error pages, static files)
- [ ] Check for DEBUG=True (verbose error pages)
- [ ] Look for exposed /admin/ panel
- [ ] Check for /static/ and /media/ directory listing
- [ ] Test for exposed Django Debug Toolbar
- [ ] Check for .pyc files exposure
- [ ] Look for requirements.txt or Pipfile

### 2. Admin Panel Testing
- [ ] Locate admin panel (/admin/, /django-admin/, custom path)
- [ ] Test for weak/default credentials (admin/admin, admin/password)
- [ ] Check for user enumeration on login
- [ ] Test for brute force protection
- [ ] Check for 2FA implementation
- [ ] Test password reset functionality

### 3. Authentication & Session Management
- [ ] Test Django's authentication system
- [ ] Check session cookie security (HttpOnly, Secure, SameSite)
- [ ] Test CSRF token implementation
- [ ] Look for session fixation vulnerabilities
- [ ] Test "Remember Me" functionality
- [ ] Check password requirements and hashing (should use PBKDF2/Argon2)

### 4. Django ORM & SQL Injection
- [ ] Test for SQL injection in query parameters
- [ ] Test for NoSQL injection (if using MongoDB with Django)
- [ ] Check for ORM-based injection (.raw(), .extra())
- [ ] Test filter() and exclude() with user input
- [ ] Look for blind SQL injection vectors

### 5. Template Injection (SSTI)
- [ ] Test for Server-Side Template Injection
- [ ] Check user-controlled template rendering
- [ ] Test {{}} and {% %} in user inputs
- [ ] Look for unsafe use of mark_safe()
- [ ] Test custom template tags/filters

### 6. Django-Specific Vulnerabilities
- [ ] Test for Mass Assignment vulnerabilities
- [ ] Check for insecure deserialization (pickle, yaml)
- [ ] Test for XML External Entity (XXE) attacks
- [ ] Look for insecure direct object references (IDOR)
- [ ] Test for path traversal in file serving
- [ ] Check for command injection in management commands

### 7. File Upload
- [ ] Test file upload functionality
- [ ] Check for unrestricted file types
- [ ] Test for path traversal in filenames
- [ ] Verify upload size restrictions
- [ ] Test for code execution via uploads
- [ ] Check MEDIA_ROOT configuration

### 8. API Endpoints (Django REST Framework)
- [ ] Enumerate API endpoints
- [ ] Check for missing authentication on sensitive endpoints
- [ ] Test for broken object-level authorization
- [ ] Check for excessive data exposure
- [ ] Test for mass assignment
- [ ] Verify rate limiting implementation
- [ ] Check API versioning and deprecated endpoints

### 9. CORS & Security Headers
- [ ] Test CORS configuration
- [ ] Verify security headers (CSP, X-Frame-Options, etc.)
- [ ] Check for ALLOWED_HOSTS misconfiguration
- [ ] Test for Host header injection
- [ ] Verify SECURE_SSL_REDIRECT setting

### 10. Static & Media Files
- [ ] Check for sensitive files in /static/
- [ ] Look for backup files (.bak, ~, .swp)
- [ ] Test for directory traversal in media serving
- [ ] Check for exposed source maps
- [ ] Look for .git, .env in static directories

### 11. Middleware & Signals
- [ ] Test custom middleware security
- [ ] Check for signal handler vulnerabilities
- [ ] Look for insecure middleware order
- [ ] Test authentication middleware bypass

### 12. Caching
- [ ] Test for cache poisoning
- [ ] Check for sensitive data in cache
- [ ] Test cache key manipulation
- [ ] Verify cache invalidation

## Tools & Commands

### Django-Specific Enumeration
```bash
# Check for DEBUG mode
curl {{ url }}/nonexistent-page-12345 | grep -i "traceback"

# Check Django version
curl {{ url }}/static/admin/css/base.css | grep -i "django"

# Test admin panel
curl -I {{ url }}/admin/
curl -I {{ url }}/django-admin/

# Check for directory listing
curl {{ url }}/static/
curl {{ url }}/media/
```

### Vulnerability Scanning
```bash
# Nuclei Django templates
nuclei -u {{ url }} -t exposures/configs/django-* -t cves/2021/CVE-2021-35042.yaml

# Nikto
nikto -h {{ url }}
```

### SQL Injection Testing
```bash
# SQLMap with Django-specific tamper scripts
sqlmap -u "{{ url }}/search/?q=test" --batch --tamper=space2comment

# Manual testing
curl "{{ url }}/api/users/?id=1' OR '1'='1"
```

### Template Injection
```bash
# Test SSTI payloads
curl "{{ url }}/search/?q={{ '{{7*7}}' }}"
curl "{{ url }}/search/?q={{ '{% debug %}' }}"

# Django-specific SSTI
curl "{{ url }}/search/?q={{ '{{ request.user }}' }}"
```

### Directory Fuzzing
```bash
# Common Django paths
ffuf -u {{ url }}/FUZZ -w django-paths.txt -mc 200,301,302,403

# Django management commands (if exposed)
ffuf -u {{ url }}/management/commands/FUZZ -w /path/to/wordlist.txt
```

## Common Django Vulnerabilities

### DEBUG=True in Production
- **Impact**: Information disclosure (settings, environment, stack traces)
- **Test**: Trigger 404 or 500 error, check for detailed traceback
- **Mitigation**: Set DEBUG=False in production

### Insecure SECRET_KEY
- **Impact**: Session hijacking, CSRF bypass, data tampering
- **Test**: Look for hardcoded keys in exposed files
- **Mitigation**: Use strong, randomly generated SECRET_KEY from environment

### Mass Assignment
- **Impact**: Privilege escalation, data modification
- **Test**: Send unexpected fields in POST/PUT requests
- **Mitigation**: Use ModelForm or explicit field whitelisting

### SQL Injection via .raw()
- **Impact**: Database compromise
- **Test**: Test raw SQL query parameters
- **Mitigation**: Use parameterized queries, avoid .raw() with user input

### Template Injection
- **Impact**: Remote code execution
- **Test**: Inject {{ }} and {% %} in user inputs
- **Mitigation**: Never render user input as template, use autoescape

## Django Security Checklist

### settings.py Configuration
```python
# Production settings that should be verified
DEBUG = False
ALLOWED_HOSTS = ['{{ host }}']  # Not ['*']
SECRET_KEY = env('SECRET_KEY')  # From environment
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True
X_FRAME_OPTIONS = 'DENY'
```

## References

### Django Security Documentation
- [Django Security Overview](https://docs.djangoproject.com/en/stable/topics/security/)
- [Django Deployment Checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/)
- [Django Security Releases](https://www.djangoproject.com/weblog/)

### Testing Resources
- [OWASP Django Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Django_Security_Cheat_Sheet.html)
- [HackTricks Django](https://book.hacktricks.xyz/network-services-pentesting/pentesting-web/django)
- [Django Common Vulnerabilities](https://www.django-security.com/)

### Tools
- [Django Debug Toolbar Exploit](https://github.com/django-debug-toolbar/django-debug-toolbar)
- [Django Security Scanner](https://github.com/vintasoftware/django-security-check)

## Notes

```
[Add your testing notes here]


```

---
*Generated by BBOT Recon Methodology Module*
*Template: framework/django.md v1.0*
