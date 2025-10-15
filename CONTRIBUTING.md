# Contributing to BBOT Recon Templates

Thank you for your interest in contributing! This guide will help you create high-quality reconnaissance templates for the BBOT community.

## How to Contribute

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b template/new-technology`)
3. **Create your template** following the guidelines below
4. **Test your template** with BBOT
5. **Submit a pull request**

## Template Guidelines

### File Naming
- Use lowercase with hyphens: `wordpress.md`, `aws-s3.md`
- Place in appropriate category directory: `web/`, `api/`, `framework/`, etc.
- One technology per template

### Template Structure

Every template should include these sections:

```markdown
# [Technology] Reconnaissance: {{ host }}

**Required front matter with scan data**

## Automated Findings
- Vulnerabilities from BBOT scan
- Findings from BBOT scan

## Manual Testing Checklist
- Organized, actionable test cases
- Checkbox format for tracking progress

## Tools & Commands
- Specific commands for this technology
- Use {{ url }}, {{ host }} variables

## References
- Official documentation
- Security resources
- Known vulnerabilities

## Notes
- Space for pentester notes
```

### Required Sections

1. **Title with Template Variables**
   ```markdown
   # WordPress Reconnaissance: {{ host }}
   ```

2. **Scan Metadata**
   ```markdown
   **Scan Date**: {{ scan_date }}
   **Technology**: {{ technology }}
   **URL**: {{ url }}
   ```

3. **Automated Findings**
   - Must include `vulnerabilities` and `findings` with Jinja2 conditionals
   - Example:
   ```markdown
   {% if vulnerabilities %}
   {% for vuln in vulnerabilities %}
   - **{{ vuln.severity }}**: {{ vuln.description }}
   {% endfor %}
   {% else %}
   - No vulnerabilities detected
   {% endif %}
   ```

4. **Manual Testing Checklist**
   - Use checkbox format: `- [ ] Test item`
   - Organize into logical sections
   - Be specific and actionable
   - Include both common and advanced tests

5. **Tools & Commands**
   - Provide actual commands, not just tool names
   - Use template variables in commands
   - Include explanations for complex commands

6. **References**
   - Link to official documentation
   - Include vulnerability databases
   - Add relevant security resources

7. **Notes Section**
   - Provide space for manual notes
   - Include triple backticks for code blocks

### Template Variables

Use these Jinja2 variables in your templates:

| Variable | Type | Description |
|----------|------|-------------|
| `{{ host }}` | string | Hostname |
| `{{ technology }}` | string | Technology name |
| `{{ version }}` | string | Version (optional) |
| `{{ url }}` | string | Full URL |
| `{{ ip_address }}` | string | IP address (optional) |
| `{{ ports }}` | list | Open ports (optional) |
| `{{ scan_date }}` | string | Scan timestamp |
| `{{ bbot_version }}` | string | BBOT version |
| `{{ vulnerabilities }}` | list | Vulnerabilities |
| `{{ findings }}` | list | Findings |
| `{{ headers }}` | dict | HTTP headers (optional) |

### Conditional Variables

Use Jinja2 conditionals for optional data:

```markdown
{% if version %}
**Version**: {{ version }}
{% endif %}

{% if ports %}
**Open Ports**: {{ ports | join(', ') }}
{% endif %}
```

### Fallback Values

Use `or` for default values:

```markdown
**Version**: {{ version or "Unknown" }}
```

## Checklist Quality Guidelines

### Good Checklist Items ✅
- [ ] Test for weak admin credentials (admin/admin, admin/password)
- [ ] Enumerate users via REST API `/wp-json/wp/v2/users`
- [ ] Check for exposed wp-config.php backups (wp-config.bak, wp-config.old)
- [ ] Test file upload for unrestricted file types (PHP, executable files)

### Poor Checklist Items ❌
- [ ] Check security (too vague)
- [ ] Test authentication (not specific enough)
- [ ] Look for vulnerabilities (no actionable steps)

## Testing Your Template

1. **Add to config.yml**
   ```yaml
   templates:
     mapping:
       - pattern: "(?i)your-technology"
         template: "category/your-template.md"
         category: "category"
   ```

2. **Test with BBOT**
   ```bash
   # Set template repo to your fork
   bbot -t example.com -om recon_methodology \
     -c modules.recon_methodology.template_repo_url=file:///path/to/your/fork
   ```

3. **Verify Output**
   - Check that all variables render correctly
   - Ensure no Jinja2 syntax errors
   - Verify conditional sections work
   - Test with and without optional variables

## Style Guide

### Markdown Formatting
- Use `**bold**` for emphasis
- Use ``` code blocks ``` for commands
- Use `- [ ]` for checklist items
- Use proper heading hierarchy (h1 → h2 → h3)

### Command Examples
```bash
# ✅ Good: Specific, uses variables, includes options
wpscan --url {{ url }} --enumerate u,p,t --api-token YOUR_TOKEN

# ❌ Bad: Too generic, no variables
wpscan --url example.com
```

### Tone & Language
- Use clear, professional language
- Be concise but thorough
- Assume reader has basic security knowledge
- Define advanced concepts when necessary

## Adding Technology Patterns

When adding a new template, update `config.yml`:

```yaml
templates:
  mapping:
    - pattern: "(?i)technology-name|alternate-name"
      template: "category/your-template.md"
      category: "category"
      description: "Brief description"
```

### Pattern Matching Tips
- Use `(?i)` for case-insensitive matching
- Use `|` for alternate names (WordPress|WP)
- Test regex at [regex101.com](https://regex101.com/)
- Be specific to avoid false positives

## Categories

Choose the appropriate category for your template:

- `web/` - Web servers, CMS platforms
- `api/` - API technologies (REST, GraphQL, SOAP)
- `framework/` - Application frameworks (Django, Rails, Spring)
- `database/` - Database systems
- `cloud/` - Cloud services (S3, Azure Blob, etc.)
- `misc/` - DevOps tools, CI/CD, containers

## Template Examples

Browse existing templates for inspiration:
- `web/wordpress.md` - Comprehensive CMS testing
- `web/default.md` - Generic web application
- `api/graphql.md` - API-specific testing
- `framework/django.md` - Framework-specific vulnerabilities

## Pull Request Guidelines

### PR Title Format
```
feat(category): Add [Technology] template
fix(web): Update WordPress SQL injection tests
docs: Improve template contribution guide
```

### PR Description
Include:
1. **Technology Overview**: Brief description
2. **Testing Performed**: How you tested the template
3. **References**: Sources used for test cases
4. **Screenshots**: (optional) Example output

### PR Checklist
- [ ] Template follows required structure
- [ ] All required sections present
- [ ] Variables used correctly
- [ ] Commands tested and work
- [ ] Added to config.yml
- [ ] Tested with BBOT
- [ ] References verified
- [ ] No spelling/grammar errors

## Code of Conduct

- Be respectful and constructive
- Credit sources and original authors
- Focus on defensive security testing only
- No exploitation techniques without mitigation guidance

## Questions?

- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For questions and ideas
- **BBOT Discord**: [Join here](https://discord.com/invite/PZqkgxu5SA)

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to BBOT Recon Templates! Your work helps security professionals worldwide perform more thorough and consistent reconnaissance.
