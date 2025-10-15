# GraphQL API Reconnaissance: {{ host }}

**Scan Date**: {{ scan_date }}
**API Endpoint**: {{ url }}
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

### 1. GraphQL Introspection
- [ ] Check if introspection is enabled
- [ ] Dump full schema using introspection query
- [ ] Identify all types, queries, mutations, and subscriptions
- [ ] Map relationships between types
- [ ] Document sensitive fields and their access requirements

### 2. Authentication & Authorization
- [ ] Test for missing authentication on queries/mutations
- [ ] Check for broken object-level authorization (BOLA)
- [ ] Test for horizontal privilege escalation
- [ ] Test for vertical privilege escalation
- [ ] Verify field-level authorization
- [ ] Test authentication bypass techniques

### 3. Information Disclosure
- [ ] Test for excessive data exposure in responses
- [ ] Check for sensitive data in error messages
- [ ] Look for stack traces in errors
- [ ] Test for information leakage through field suggestions
- [ ] Check for exposed internal fields

### 4. Injection Vulnerabilities
- [ ] Test for SQL injection in query arguments
- [ ] Test for NoSQL injection
- [ ] Test for OS command injection
- [ ] Test for LDAP injection
- [ ] Test for Server-Side Template Injection (SSTI)

### 5. Denial of Service
- [ ] Test for query depth-based DoS
- [ ] Test for query complexity-based DoS
- [ ] Test for recursive/circular query DoS
- [ ] Check for query batching DoS
- [ ] Test for resource exhaustion via aliases
- [ ] Verify query cost analysis is implemented
- [ ] Check for rate limiting

### 6. Business Logic
- [ ] Test for logic flaws in mutations
- [ ] Check for race conditions in operations
- [ ] Test for improper input validation
- [ ] Look for workflow bypasses
- [ ] Test edge cases and boundary values

### 7. Mass Assignment
- [ ] Test for unintended field updates in mutations
- [ ] Check if hidden/internal fields can be modified
- [ ] Test for privilege escalation via field manipulation

### 8. Batching & Caching
- [ ] Test query batching behavior
- [ ] Check for timing attacks via batching
- [ ] Test caching mechanisms
- [ ] Look for cache poisoning vulnerabilities

### 9. File Upload (if applicable)
- [ ] Test file upload mutations
- [ ] Check for unrestricted file types
- [ ] Test for path traversal in filenames
- [ ] Verify file size restrictions
- [ ] Test for code execution via uploads

### 10. Subscription Security
- [ ] Test subscription authentication
- [ ] Check for unauthorized subscription access
- [ ] Test for subscription DoS
- [ ] Verify subscription rate limiting

## Tools & Commands

### Schema Introspection
```bash
# Basic introspection query
curl -X POST {{ url }} \
  -H "Content-Type: application/json" \
  -d '{"query":"{__schema{types{name}}}"}'

# Full schema dump
curl -X POST {{ url }} \
  -H "Content-Type: application/json" \
  -d @introspection-query.json

# Using GraphQL Voyager (web tool)
# https://graphql-kit.com/graphql-voyager/
```

### GraphQL Specialized Tools
```bash
# InQL Scanner (Burp Extension)
# Install from BApp Store

# GraphQLmap
python3 graphqlmap.py -u {{ url }}

# CrackQL (GraphQL password brute-forcing)
python3 crackql.py -t {{ url }} -q login_query.txt

# graphql-cop (Security auditing)
python3 graphql-cop.py -u {{ url }}

# BatchQL (GraphQL batching attacks)
python3 batchql.py -u {{ url }} -q queries.txt
```

### Manual Testing
```bash
# Test introspection
curl -X POST {{ url }} \
  -H "Content-Type: application/json" \
  -d '{"query":"query IntrospectionQuery { __schema { queryType { name } mutationType { name } subscriptionType { name } types { ...FullType } directives { name description locations args { ...InputValue } } } } fragment FullType on __Type { kind name description fields(includeDeprecated: true) { name description args { ...InputValue } type { ...TypeRef } isDeprecated deprecationReason } inputFields { ...InputValue } interfaces { ...TypeRef } enumValues(includeDeprecated: true) { name description isDeprecated deprecationReason } possibleTypes { ...TypeRef } } fragment InputValue on __InputValue { name description type { ...TypeRef } defaultValue } fragment TypeRef on __Type { kind name ofType { kind name ofType { kind name ofType { kind name ofType { kind name ofType { kind name ofType { kind name ofType { kind name } } } } } } } }"}'

# Test query depth DoS
curl -X POST {{ url }} \
  -H "Content-Type: application/json" \
  -d '{"query":"query { user { friends { friends { friends { friends { friends { name } } } } } } }"}'

# Test query complexity via aliases
curl -X POST {{ url }} \
  -H "Content-Type: application/json" \
  -d '{"query":"query { alias1: users { name } alias2: users { name } alias3: users { name } ... alias100: users { name } }"}'

# Test batching
curl -X POST {{ url }} \
  -H "Content-Type: application/json" \
  -d '[{"query":"query { user(id: 1) { name } }"},{"query":"query { user(id: 2) { name } }"}]'
```

### Burp Suite Extensions
```
- InQL Scanner: GraphQL introspection and scanning
- GraphQL Raider: Advanced GraphQL testing
- AutoGraphQL: Automated GraphQL testing
```

## Common GraphQL Vulnerabilities

### Introspection Enabled in Production
- **Impact**: Full API schema disclosure
- **Test**: Send introspection query
- **Mitigation**: Disable introspection in production

### No Query Depth Limiting
- **Impact**: Denial of service via deeply nested queries
- **Test**: Send queries with 10+ levels of nesting
- **Mitigation**: Implement query depth limiting

### No Query Complexity Analysis
- **Impact**: Resource exhaustion via complex queries
- **Test**: Use aliases to request same field 1000+ times
- **Mitigation**: Implement query cost analysis

### Broken Object-Level Authorization
- **Impact**: Access to unauthorized data
- **Test**: Query objects belonging to other users
- **Mitigation**: Implement field-level authorization

### Excessive Data Exposure
- **Impact**: Information disclosure
- **Test**: Check if responses contain sensitive fields
- **Mitigation**: Implement field-level filtering

## Example Queries

### Introspection Query
```graphql
query IntrospectionQuery {
  __schema {
    queryType { name }
    mutationType { name }
    subscriptionType { name }
    types { ...FullType }
  }
}

fragment FullType on __Type {
  kind
  name
  description
  fields(includeDeprecated: true) {
    name
    description
    args { ...InputValue }
    type { ...TypeRef }
  }
}

fragment InputValue on __InputValue {
  name
  description
  type { ...TypeRef }
  defaultValue
}

fragment TypeRef on __Type {
  kind
  name
  ofType {
    kind
    name
    ofType {
      kind
      name
    }
  }
}
```

### DoS via Query Depth
```graphql
query {
  user(id: "1") {
    friends {
      friends {
        friends {
          friends {
            friends {
              name
            }
          }
        }
      }
    }
  }
}
```

### DoS via Aliases
```graphql
query {
  a1: users { id name }
  a2: users { id name }
  a3: users { id name }
  # ... repeat 1000 times
  a1000: users { id name }
}
```

## References

### Documentation
- [GraphQL Security Best Practices](https://graphql.org/learn/best-practices/#security)
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html)
- [HackTricks GraphQL](https://book.hacktricks.xyz/network-services-pentesting/pentesting-web/graphql)

### Tools
- [InQL Scanner](https://github.com/doyensec/inql)
- [GraphQLmap](https://github.com/swisskyrepo/GraphQLmap)
- [graphql-cop](https://github.com/dolevf/graphql-cop)
- [CrackQL](https://github.com/nicholasaleks/CrackQL)

### Research & Articles
- [Exploiting GraphQL](https://blog.yeswehack.com/yeswerhackers/how-exploit-graphql-endpoint-bug-bounty/)
- [GraphQL Security Overview](https://leapgraph.com/graphql-api-security)

## Notes

```
[Add your testing notes here]


```

---
*Generated by BBOT Recon Methodology Module*
*Template: api/graphql.md v1.0*
