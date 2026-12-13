---
api_specs:
- filename: thewheelatlas-com-mcp-api-openapi.yml
  format: yaml
  label: The Wheel Atlas MCP API
  slug: thewheelatlas-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thewheelatlas-com/openapi/thewheelatlas-com-mcp-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thewheelatlas.com
  spf: true
hosts:
- cert_expires: Feb  4 21:46:30 2027 GMT
  host: thewheelatlas.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Wheel Atlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Wheel Atlas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Wheel Atlas
provider_slug: thewheelatlas-com
slug: thewheelatlas-com-domain-security
source_filename: thewheelatlas-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thewheelatlas.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:46:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: thewheelatlas.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thewheelatlas-com/security/thewheelatlas-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Bicycle Wheels
- Database
- Retail
- UCI Approval
---
