---
api_specs:
- filename: livedatamcp-com-api-openapi.json
  format: json
  label: Live Data MCP Api API
  slug: live-data-mcp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livedatamcp-com/openapi/_original/livedatamcp-com-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: true
  domain: livedatamcp.com
  spf: true
hosts:
- cert_expires: Mar  4 01:07:30 2027 GMT
  host: livedatamcp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Live Data MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Live Data MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Live Data MCP
provider_slug: livedatamcp-com
slug: livedatamcp-com-domain-security
source_filename: livedatamcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: livedatamcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:07:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: livedatamcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/livedatamcp-com/security/livedatamcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Live Data
- Real-Time
- Artificial Intelligence
---
