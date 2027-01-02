---
api_specs:
- filename: blackroad-io-agents-api-openapi.yml
  format: yaml
  label: BlackRoad Agents API
  slug: blackroad-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackroad-io/openapi/blackroad-io-agents-api-openapi.yml
- filename: blackroad-io-mcp-api-openapi.yml
  format: yaml
  label: BlackRoad MCP API
  slug: blackroad-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackroad-io/openapi/blackroad-io-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: blackroad.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 06:03:06 2027 GMT
  host: blackroad.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BlackRoad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlackRoad, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: BlackRoad
provider_slug: blackroad-io
slug: blackroad-io-domain-security
source_filename: blackroad-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blackroad.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:03:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blackroad.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blackroad-io/security/blackroad-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Memory
- MCP
- Self-Hosted
- Infrastructure
- Inference
---
