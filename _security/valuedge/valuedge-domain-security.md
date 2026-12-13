---
api_specs:
- filename: valuedge-mcp-api-openapi.yml
  format: yaml
  label: ValuEdge MCP API
  slug: valuedge-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valuedge/openapi/valuedge-mcp-api-openapi.yml
- filename: valuedge-well-known-api-openapi.yml
  format: yaml
  label: ValuEdge .well Known API
  slug: valuedge-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valuedge/openapi/valuedge-well-known-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: valuedge.app
  spf: true
hosts:
- cert_expires: Feb 20 10:08:33 2027 GMT
  host: valuedge.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ValuEdge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ValuEdge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ValuEdge
provider_slug: valuedge
slug: valuedge-domain-security
source_filename: valuedge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: valuedge.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 10:08:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: valuedge.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/valuedge/security/valuedge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Valuation
- Portfolio Tracking
- Stock Screener
---
