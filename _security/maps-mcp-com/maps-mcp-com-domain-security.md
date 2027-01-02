---
api_specs:
- filename: maps-mcp-com-openapi.yml
  format: yaml
  label: Maps MCP API
  slug: maps-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maps-mcp-com/openapi/maps-mcp-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: maps-mcp.com
  spf: true
hosts:
- cert_expires: Mar  4 02:59:26 2027 GMT
  host: maps-mcp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Maps MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maps MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Maps MCP
provider_slug: maps-mcp-com
slug: maps-mcp-com-domain-security
source_filename: maps-mcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: maps-mcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 02:59:26 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: maps-mcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maps-mcp-com/security/maps-mcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Maps
- Geocoding
- Places
- Public Transit
- MCP
- Open Data
- Geospatial
---
