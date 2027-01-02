---
api_specs:
- filename: rho-protocol-market-data-api-openapi.yml
  format: yaml
  label: Rho Protocol Market Data API
  slug: rho-protocol-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rho-protocol/openapi/rho-protocol-market-data-api-openapi.yml
- filename: rho-protocol-stats-api-openapi.yml
  format: yaml
  label: Rho Protocol Stats API
  slug: rho-protocol-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rho-protocol/openapi/rho-protocol-stats-api-openapi.yml
- filename: rho-protocol-trading-api-openapi.yml
  format: yaml
  label: Rho Protocol Trading API
  slug: rho-protocol-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rho-protocol/openapi/rho-protocol-trading-api-openapi.yml
- filename: rho-protocol-user-data-api-openapi.yml
  format: yaml
  label: Rho Protocol User Data API
  slug: rho-protocol-user-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rho-protocol/openapi/rho-protocol-user-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rho.trading
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 12:55:25 2027 GMT
  host: x.rho.trading
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 02:36:44 2027 GMT
  host: docs.rho.trading
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rho Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rho Protocol, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rho Protocol
provider_slug: rho-protocol
slug: rho-protocol-domain-security
source_filename: rho-protocol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: x.rho.trading\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:55:25 2027 GMT\n  hsts: null\n- host: docs.rho.trading\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 02:36:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rho.trading\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rho-protocol/security/rho-protocol-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Trading
- DeFi
- Derivatives
- Capital Markets
- Blockchain
- Market Data
- WebSocket
- MCP
- Real-Time
---
