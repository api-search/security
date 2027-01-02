---
api_specs:
- filename: ftkai-io-bundle-api-openapi.yml
  format: yaml
  label: FTK Bundle API
  slug: ftkai-io-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-bundle-api-openapi.yml
- filename: ftkai-io-funding-api-openapi.yml
  format: yaml
  label: FTK Funding API
  slug: ftkai-io-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-funding-api-openapi.yml
- filename: ftkai-io-payguard-api-openapi.yml
  format: yaml
  label: FTK Payguard API
  slug: ftkai-io-payguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-payguard-api-openapi.yml
- filename: ftkai-io-polymarket-api-openapi.yml
  format: yaml
  label: FTK Polymarket API
  slug: ftkai-io-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-polymarket-api-openapi.yml
- filename: ftkai-io-spreads-api-openapi.yml
  format: yaml
  label: FTK Spreads API
  slug: ftkai-io-spreads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-spreads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ftkai.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 15:01:37 2027 GMT
  host: ftkai.io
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
name: FTK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FTK, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FTK
provider_slug: ftkai-io
slug: ftkai-io-domain-security
source_filename: ftkai-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ftkai.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 15:01:37 2027 GMT\n  hsts: false\ndomains:\n- domain: ftkai.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ftkai-io/security/ftkai-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cryptocurrency
- Market Data
- Prediction Markets
- x402
- MCP
- AI Agents
- DeFi
- Quantitative Trading
- AI Trading
- Derivatives
- Non-Custodial Vaults
- Ethereum
- Institutional LPs
---
