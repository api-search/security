---
api_specs:
- filename: weather-mcp-com-openapi.yml
  format: yaml
  label: Weather MCP REST API
  slug: weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-mcp-com/openapi/weather-mcp-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: weather-mcp.com
  spf: true
hosts:
- cert_expires: Mar  1 15:51:57 2027 GMT
  host: weather-mcp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Weather MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weather MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Weather MCP
provider_slug: weather-mcp-com
slug: weather-mcp-com-domain-security
source_filename: weather-mcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weather-mcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:51:57 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: weather-mcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weather-mcp-com/security/weather-mcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Weather
- Forecast
- Air Quality
- MCP
- Climate Data
- AI Agents
- Geospatial
---
