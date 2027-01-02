---
api_specs:
- filename: aipaygen-com-openapi.yml
  format: yaml
  label: AIPayGen API
  slug: aipaygen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aipaygen-com/openapi/aipaygen-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: aipaygen.com
  spf: true
hosts:
- cert_expires: Jan 26 14:12:12 2027 GMT
  host: aipaygen.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AIPayGen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIPayGen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AIPayGen
provider_slug: aipaygen-com
slug: aipaygen-com-domain-security
source_filename: aipaygen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aipaygen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 14:12:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aipaygen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aipaygen-com/security/aipaygen-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- MCP
- Pay-per-call
- x402
- Web Intelligence
- Marketplace
---
