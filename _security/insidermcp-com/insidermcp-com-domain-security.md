---
api_specs:
- filename: insidermcp-com-api-openapi.json
  format: json
  label: Insider MCP Api API
  slug: insider-mcp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insidermcp-com/openapi/_original/insidermcp-com-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: insidermcp.com
  spf: true
hosts:
- cert_expires: Mar  4 01:07:30 2027 GMT
  host: insidermcp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Insider MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Insider MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Insider MCP
provider_slug: insidermcp-com
slug: insidermcp-com-domain-security
source_filename: insidermcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: insidermcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:07:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: insidermcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/insidermcp-com/security/insidermcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Insider Trading
- MCP
- AI Agents
---
