# WordPress Reconnaissance: {{ host }}

**Scan Date**: {{ scan_date }}
**WordPress Version**: {{ version or "Unknown" }}
**URL**: {{ url }}
**IP Address**: {{ ip_address }}

## Automated Findings

### Detected Vulnerabilities
{% if vulnerabilities %}
{% for vuln in vulnerabilities %}
- **{{ vuln.severity }}**: {{ vuln.description }}
  {% if vuln.cve %}CVE: {{ vuln.cve }}{% endif %}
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

### 1. WordPress Core Enumeration
- [ ] Identify WordPress version (check readme.html, feeds, CSS/JS versions)
- [ ] Check for xmlrpc.php (XML-RPC enabled?)
- [ ] Test wp-cron.php accessibility
- [ ] Enumerate users via `/?author=1` or REST API `/wp-json/wp/v2/users`
- [ ] Check for exposed wp-config.php backups (wp-config.bak, wp-config.old, etc.)
- [ ] Review robots.txt and sitemap.xml
- [ ] Check for debug.log exposure

### 2. Plugin Enumeration & Testing
- [ ] Enumerate installed plugins (wp-content/plugins/)
- [ ] Check each plugin for known vulnerabilities
- [ ] Test for plugin upload/file inclusion vulnerabilities
- [ ] Look for unauthenticated plugin endpoints
- [ ] Check for exposed plugin config files

### 3. Theme Enumeration & Testing
- [ ] Identify active theme (wp-content/themes/)
- [ ] Check theme for known vulnerabilities
- [ ] Test theme for arbitrary file upload
- [ ] Look for theme-specific SQL injection points
- [ ] Check for exposed theme config/backup files

### 4. Authentication & Authorization
- [ ] Test for weak admin credentials (admin/admin, admin/password, etc.)
- [ ] Check for user enumeration vulnerabilities
- [ ] Test password reset functionality
- [ ] Check for broken authentication (session fixation, etc.)
- [ ] Test for privilege escalation (subscriber → admin)
- [ ] Test for authentication bypass vulnerabilities

### 5. WordPress REST API
- [ ] Enumerate REST API endpoints (/wp-json/)
- [ ] Test for unauthorized data exposure
- [ ] Check for IDOR in REST endpoints
- [ ] Test for unauthenticated content modification
- [ ] Look for API rate limiting

### 6. File Upload & Inclusion
- [ ] Test media upload functionality
- [ ] Check for unrestricted file upload
- [ ] Test for local file inclusion (LFI)
- [ ] Test for remote file inclusion (RFI)
- [ ] Check for zip upload → path traversal

### 7. SQL Injection
- [ ] Test search functionality for SQLi
- [ ] Test custom plugin/theme parameters
- [ ] Check REST API for SQLi
- [ ] Test wp-admin POST parameters
- [ ] Look for time-based blind SQLi

### 8. Cross-Site Scripting (XSS)
- [ ] Test comments for stored XSS
- [ ] Test search functionality for reflected XSS
- [ ] Test custom fields for XSS
- [ ] Check admin panel for XSS
- [ ] Test theme/plugin settings for XSS

### 9. Cross-Site Request Forgery (CSRF)
- [ ] Check for CSRF protection on sensitive actions
- [ ] Test plugin settings changes via CSRF
- [ ] Test user creation/deletion via CSRF
- [ ] Check nonce implementation

### 10. Information Disclosure
- [ ] Check for exposed backup files
- [ ] Look for .git, .svn, .env files
- [ ] Test for directory listing
- [ ] Check for error message disclosure
- [ ] Look for sensitive data in HTML comments

### 11. Advanced WordPress Attacks
- [ ] Test for Server-Side Request Forgery (SSRF)
- [ ] Check for XXE in XML processing
- [ ] Test for deserialization vulnerabilities
- [ ] Look for race conditions in critical operations
- [ ] Test for cache poisoning

## Tools & Commands

### WPScan
```bash
# Comprehensive scan with API token
wpscan --url {{ url }} --enumerate u,p,t --api-token YOUR_TOKEN

# Password brute force
wpscan --url {{ url }} --passwords /path/to/wordlist.txt --usernames admin

# Aggressive detection
wpscan --url {{ url }} --enumerate ap,at,cb,dbe --plugins-detection aggressive
```

### Manual Enumeration
```bash
# Enumerate users via REST API
curl {{ url }}/wp-json/wp/v2/users

# Check xmlrpc methods
curl -X POST {{ url }}/xmlrpc.php -d '<methodCall><methodName>system.listMethods</methodName></methodCall>'

# Check WordPress version
curl {{ url }}/readme.html
curl {{ url }}/wp-includes/js/jquery/jquery.js | grep -i "version"

# Enumerate plugins
curl {{ url }}/wp-content/plugins/ 2>/dev/null | grep "Index of"

# Check for exposed config backups
curl -I {{ url }}/wp-config.php.bak
curl -I {{ url }}/wp-config.php~
curl -I {{ url }}/wp-config.php.old
```

### Nuclei Templates
```bash
# WordPress-specific templates
nuclei -u {{ url }} -t wordpress/ -severity medium,high,critical

# Exposed files
nuclei -u {{ url }} -t exposures/files/wordpress-*
```

### ffuf - Directory/File Fuzzing
```bash
# Plugin enumeration
ffuf -u {{ url }}/wp-content/plugins/FUZZ/readme.txt -w /path/to/wordpress-plugins.txt -mc 200

# Theme enumeration
ffuf -u {{ url }}/wp-content/themes/FUZZ/style.css -w /path/to/wordpress-themes.txt -mc 200
```

### SQLMap
```bash
# Test search parameter
sqlmap -u "{{ url }}/?s=test" --batch --random-agent

# Test with authenticated session
sqlmap -u "{{ url }}/wp-admin/admin-ajax.php" --cookie="wordpress_logged_in_xxx=..." --batch
```

## Common Vulnerabilities

### XML-RPC Enabled
- **Impact**: Brute force attacks, SSRF, DDoS amplification
- **Test**: `curl -X POST {{ url }}/xmlrpc.php -d '<methodCall><methodName>system.listMethods</methodName></methodCall>'`
- **Mitigation**: Disable XML-RPC or restrict access

### User Enumeration
- **Impact**: Username disclosure for brute force attacks
- **Test**: `curl {{ url }}/?author=1` or `curl {{ url }}/wp-json/wp/v2/users`
- **Mitigation**: Disable user enumeration, use security plugins

### Debug Mode Enabled
- **Impact**: Information disclosure, stack traces
- **Test**: Check for `define('WP_DEBUG', true)` exposure
- **Mitigation**: Disable debug mode in production

### Outdated Core/Plugins/Themes
- **Impact**: Known vulnerability exploitation
- **Test**: Compare versions against CVE databases
- **Mitigation**: Keep everything updated

## References

### Documentation
- [WordPress Security Whitepaper](https://wordpress.org/about/security/)
- [WordPress Codex - Hardening WordPress](https://wordpress.org/documentation/article/hardening-wordpress/)
- [WordPress REST API Handbook](https://developer.wordpress.org/rest-api/)

### Vulnerability Databases
- [WPScan Vulnerability Database](https://wpscan.com/vulnerabilities)
- [WordPress CVEs (CVE Details)](https://www.cvedetails.com/product/4096/Wordpress-Wordpress.html)
- [HackerOne WordPress Reports](https://hackerone.com/wordpress)

### Security Resources
- [OWASP WordPress Security](https://owasp.org/www-project-wordpress-security/)
- [Sucuri WordPress Security](https://sucuri.net/guides/wordpress-security/)
- [Wordfence Security Center](https://www.wordfence.com/learn/)

### Testing Tools
- [WPScan](https://github.com/wpscanteam/wpscan)
- [Nuclei WordPress Templates](https://github.com/projectdiscovery/nuclei-templates/tree/main/http/technologies/wordpress)
- [wp-scan.com](https://wordpress.org/plugins/search/security/)

## Notes

### Discovered Credentials
```
[Add any discovered credentials here - handle securely!]


```

### Custom Findings
```
[Add notes about custom findings, misconfigurations, etc.]


```

### Follow-up Actions
```
[Track items that need further investigation]


```

---
*Generated by BBOT Recon Methodology Module v1.0*
*Template Version: 1.0.0*
*Scan ID: {{ scan.id if scan else "N/A" }}*
