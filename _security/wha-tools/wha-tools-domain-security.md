---
api_specs:
- filename: wha-tools-mcp-api-openapi.yml
  format: yaml
  label: WhaTools MCP API
  slug: wha-tools-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wha-tools/openapi/wha-tools-mcp-api-openapi.yml
- filename: wha-tools-open-data-api-openapi.yml
  format: yaml
  label: WhaTools Open Data API
  slug: wha-tools-open-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wha-tools/openapi/wha-tools-open-data-api-openapi.yml
- filename: wha-tools-status-api-openapi.yml
  format: yaml
  label: WhaTools Status API
  slug: wha-tools-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wha-tools/openapi/wha-tools-status-api-openapi.yml
- filename: wha-tools-tools-api-openapi.yml
  format: yaml
  label: WhaTools Tools API
  slug: wha-tools-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wha-tools/openapi/wha-tools-tools-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-28'
    index:
    - alpn:
      - h2
      - http/1.1
      target: wha.tools
    published: true
  dnssec: true
  domain: wha.tools
  spf: true
hosts:
- cert_expires: Feb  5 03:18:06 2027 GMT
  host: wha.tools
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WhaTools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WhaTools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: WhaTools
provider_slug: wha-tools
slug: wha-tools-domain-security
source_filename: wha-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wha.tools\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:18:06 2027 GMT\n  hsts: false\ndomains:\n- domain: wha.tools\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: true\n    index:\n    - target: wha.tools\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/wha-tools/security/wha-tools-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Tools
- WhatsApp
- Free
- Activism
---
