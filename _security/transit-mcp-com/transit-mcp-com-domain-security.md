---
api_specs:
- filename: transit-mcp-com-feedback-api-openapi.yml
  format: yaml
  label: Transit MCP Feedback API
  slug: transit-mcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit-mcp-com/openapi/transit-mcp-com-feedback-api-openapi.yml
- filename: transit-mcp-com-maps-api-openapi.yml
  format: yaml
  label: Transit MCP Maps API
  slug: transit-mcp-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit-mcp-com/openapi/transit-mcp-com-maps-api-openapi.yml
- filename: transit-mcp-com-transit-api-openapi.yml
  format: yaml
  label: Transit MCP Transit API
  slug: transit-mcp-com-transit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit-mcp-com/openapi/transit-mcp-com-transit-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: transit-mcp.com
  spf: true
hosts:
- cert_expires: Mar  4 02:59:26 2027 GMT
  host: transit-mcp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Transit MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transit MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Transit MCP
provider_slug: transit-mcp-com
slug: transit-mcp-com-domain-security
source_filename: transit-mcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transit-mcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 02:59:26 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: transit-mcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transit-mcp-com/security/transit-mcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Public Transport
- AI Integration
- Real-Time Data
---
