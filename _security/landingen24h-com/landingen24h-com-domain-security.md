---
api_specs:
- filename: landingen24h-com-x402-api-openapi.yml
  format: yaml
  label: Landing en 24h X402 API
  slug: landingen24h-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingen24h-com/openapi/landingen24h-com-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: landingen24h.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 18:03:30 2027 GMT
  host: landingen24h.com
  hsts: false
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
name: Landing en 24h Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Landing en 24h, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Landing en 24h
provider_slug: landingen24h-com
slug: landingen24h-com-domain-security
source_filename: landingen24h-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: landingen24h.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:03:30 2027 GMT\n  hsts: false\ndomains:\n- domain: landingen24h.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/landingen24h-com/security/landingen24h-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Landing Pages
- Website Builder
- x402
- MCP
- Argentina
- Payments
- Cryptocurrency
- Exchange Rates
- Agent-Native
---
