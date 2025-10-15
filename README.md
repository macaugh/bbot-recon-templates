# BBOT Recon Templates

Version-controlled reconnaissance methodology templates for BBOT's `recon_methodology` output module.

## Overview

This repository contains technology-specific penetration testing checklists that are automatically populated with scan data from BBOT. Each template provides a structured methodology for testing specific technologies, frameworks, and platforms.

## Features

- **Technology-Specific Checklists**: Detailed testing procedures for WordPress, Django, Apache, and more
- **Automated Variable Substitution**: Scan data (URLs, IPs, versions) automatically populated
- **Markdown Format**: Easy to read, version control, and integrate with note-taking tools
- **Extensible**: Add custom templates for your organization's needs
- **Integrated with BBOT**: Seamlessly generates checklists during security scans

## Repository Structure

```
bbot-recon-templates/
├── README.md                    # This file
├── LICENSE                      # MIT License
├── config.yml                   # Template configuration
├── CONTRIBUTING.md              # Template contribution guide
├── templates/
│   ├── web/                    # Web server templates
│   │   ├── default.md
│   │   ├── wordpress.md
│   │   ├── nginx.md
│   │   └── apache.md
│   ├── api/                    # API templates
│   │   ├── rest.md
│   │   ├── graphql.md
│   │   └── soap.md
│   ├── framework/              # Framework templates
│   │   ├── django.md
│   │   ├── flask.md
│   │   ├── rails.md
│   │   └── laravel.md
│   ├── database/               # Database templates
│   │   ├── mysql.md
│   │   ├── postgresql.md
│   │   └── mongodb.md
│   ├── cloud/                  # Cloud service templates
│   │   ├── aws-s3.md
│   │   └── azure-blob.md
│   └── misc/                   # Other templates
│       ├── docker.md
│       └── jenkins.md
└── .github/
    └── workflows/
        └── validate-templates.yml
```

## Usage

### With BBOT

1. **Configure BBOT** to use this repository:

```yaml
# ~/.config/bbot/bbot.yml
modules:
  recon_methodology:
    template_repo_url: https://github.com/yourusername/bbot-recon-templates.git
    template_repo_branch: main
```

2. **Run a scan** with the methodology module:

```bash
bbot -t example.com -p subdomain-enum -om recon_methodology
```

3. **Find generated checklists** in your scan output directory:

```
~/.bbot/scans/example_com_SCAN_ID/
└── methodology/
    ├── example.com_WordPress.md
    ├── example.com_Apache.md
    └── api.example.com_GraphQL.md
```

### Standalone

You can also use these templates manually:

1. Clone this repository
2. Copy a template
3. Fill in the variables manually

## Template Variables

Templates use Jinja2 syntax for variable substitution. Available variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `{{ host }}` | Target hostname | `example.com` |
| `{{ technology }}` | Detected technology | `WordPress` |
| `{{ version }}` | Technology version | `6.2` |
| `{{ url }}` | Full URL | `https://example.com` |
| `{{ ip_address }}` | Resolved IP | `192.0.2.1` |
| `{{ ports }}` | Open ports | `[80, 443, 8080]` |
| `{{ scan_date }}` | Scan timestamp | `2025-10-14 12:34:56` |
| `{{ bbot_version }}` | BBOT version | `4.2.0` |
| `{{ vulnerabilities }}` | Detected vulnerabilities | List of vulnerability dicts |
| `{{ findings }}` | Scan findings | List of finding dicts |
| `{{ headers }}` | HTTP headers | `{"Server": "nginx"}` |

### Conditional Variables

Use Jinja2 conditionals for optional data:

```markdown
**Version**: {{ version or "Unknown" }}

{% if vulnerabilities %}
### Detected Vulnerabilities
{% for vuln in vulnerabilities %}
- **{{ vuln.severity }}**: {{ vuln.description }}
{% endfor %}
{% else %}
- No vulnerabilities detected
{% endif %}
```

## Available Templates

### Web Servers
- `web/default.md` - Generic web server checklist
- `web/wordpress.md` - WordPress CMS testing
- `web/nginx.md` - Nginx web server
- `web/apache.md` - Apache HTTP Server
- `web/iis.md` - Microsoft IIS

### Frameworks
- `framework/django.md` - Django Python framework
- `framework/flask.md` - Flask Python framework
- `framework/rails.md` - Ruby on Rails
- `framework/laravel.md` - Laravel PHP framework
- `framework/spring.md` - Spring Boot Java framework

### APIs
- `api/rest.md` - RESTful API testing
- `api/graphql.md` - GraphQL API testing
- `api/soap.md` - SOAP API testing

### Databases
- `database/mysql.md` - MySQL/MariaDB
- `database/postgresql.md` - PostgreSQL
- `database/mongodb.md` - MongoDB
- `database/redis.md` - Redis

### Cloud Services
- `cloud/aws-s3.md` - AWS S3 bucket testing
- `cloud/azure-blob.md` - Azure Blob Storage
- `cloud/gcp-storage.md` - Google Cloud Storage

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Creating a New Template

1. Choose the appropriate category directory
2. Create a new `.md` file named after the technology (lowercase, hyphenated)
3. Use the template structure:

```markdown
# {{ technology }} Reconnaissance: {{ host }}

**Scan Date**: {{ scan_date }}
**Version**: {{ version or "Unknown" }}

## Automated Findings
[Include sections for vulnerabilities and findings]

## Manual Testing Checklist
[Organized testing procedures]

## Tools & Commands
[Relevant tools and example commands]

## References
[Links to documentation and resources]

## Notes
[Space for manual notes]
```

4. Update `config.yml` with the technology pattern mapping
5. Test the template with BBOT
6. Submit a pull request

## Configuration

The `config.yml` file defines:
- Technology name patterns to template file mappings (regex)
- Fallback templates for each category
- Required and optional variables
- Template validation rules

See [config.yml](config.yml) for the full configuration.

## Testing

Templates are automatically validated on pull requests:
- Syntax validation (valid Jinja2)
- Variable usage validation
- File size limits
- Required sections check

Run validation locally:

```bash
python scripts/validate_templates.py
```

## License

MIT License - see [LICENSE](LICENSE) for details.

## Credits

- Created for [BBOT](https://github.com/blacklanternsecurity/bbot) by the community
- Maintained by penetration testers, for penetration testers

## Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/bbot-recon-templates/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/bbot-recon-templates/discussions)
- **BBOT Discord**: [Join here](https://discord.com/invite/PZqkgxu5SA)

## Related Projects

- [BBOT](https://github.com/blacklanternsecurity/bbot) - The reconnaissance framework
- [BBOT Documentation](https://www.blacklanternsecurity.com/bbot/)
