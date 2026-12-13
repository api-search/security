---
api_specs:
- filename: usenodi-com-a2a-api-openapi.yml
  format: yaml
  label: Nodi AI A2a API
  slug: usenodi-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenodi-com/openapi/usenodi-com-a2a-api-openapi.yml
- filename: usenodi-com-mcp-api-openapi.yml
  format: yaml
  label: Nodi AI MCP API
  slug: usenodi-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenodi-com/openapi/usenodi-com-mcp-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - h3
      - h2
      target: www.usenodi.com
    published: true
  dnssec: true
  domain: usenodi.com
  spf: true
hosts:
- cert_expires: Jan 21 20:34:58 2027 GMT
  host: www.usenodi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nodi AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nodi AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Nodi AI
provider_slug: usenodi-com
slug: usenodi-com-domain-security
source_filename: usenodi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usenodi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:34:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usenodi.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: www.usenodi.com\n      alpn:\n      - h3\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/usenodi-com/security/usenodi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- E-Commerce
- Automation
- Chatbots
---
