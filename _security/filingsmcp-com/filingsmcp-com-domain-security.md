---
api_specs:
- filename: filingsmcp-com-api-openapi.json
  format: json
  label: Filings MCP Api API
  slug: filings-mcp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filingsmcp-com/openapi/_original/filingsmcp-com-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: filingsmcp.com
  spf: true
hosts:
- cert_expires: Mar  4 01:08:36 2027 GMT
  host: filingsmcp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Filings MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Filings MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Filings MCP
provider_slug: filingsmcp-com
slug: filingsmcp-com-domain-security
source_filename: filingsmcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: filingsmcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:08:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: filingsmcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/filingsmcp-com/security/filingsmcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- SEC
- Filings
- Artificial Intelligence
---
