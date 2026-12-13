---
api_specs:
- filename: querybear-com-openapi-generated.yml
  format: yaml
  label: QueryBear API
  slug: querybear-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querybear-com/openapi/_ae-authored/querybear-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: querybear.com
  spf: true
hosts:
- cert_expires: Feb  1 14:16:29 2027 GMT
  host: querybear.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QueryBear Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QueryBear, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: QueryBear
provider_slug: querybear-com
slug: querybear-com-domain-security
source_filename: querybear-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: querybear.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:16:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: querybear.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/querybear-com/security/querybear-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Database Access
- AI Agents
- Audit Logging
- RBAC
- MCP
- PostgreSQL
- MySQL
- SQLite
---
