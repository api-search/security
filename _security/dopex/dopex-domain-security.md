---
api_specs:
- filename: dopex-deposit-api-openapi.yml
  format: yaml
  label: Dopex Deposit API
  slug: dopex-deposit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopex/openapi/dopex-deposit-api-openapi.yml
- filename: dopex-exercise-api-openapi.yml
  format: yaml
  label: Dopex Exercise API
  slug: dopex-exercise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopex/openapi/dopex-exercise-api-openapi.yml
- filename: dopex-option-markets-api-openapi.yml
  format: yaml
  label: Dopex Option Markets API
  slug: dopex-option-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopex/openapi/dopex-option-markets-api-openapi.yml
- filename: dopex-purchase-api-openapi.yml
  format: yaml
  label: Dopex Purchase API
  slug: dopex-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopex/openapi/dopex-purchase-api-openapi.yml
- filename: dopex-stats-api-openapi.yml
  format: yaml
  label: Dopex Stats API
  slug: dopex-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopex/openapi/dopex-stats-api-openapi.yml
- filename: dopex-strikes-chain-api-openapi.yml
  format: yaml
  label: Dopex Strikes Chain API
  slug: dopex-strikes-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopex/openapi/dopex-strikes-chain-api-openapi.yml
- filename: dopex-withdraw-api-openapi.yml
  format: yaml
  label: Dopex Withdraw API
  slug: dopex-withdraw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopex/openapi/dopex-withdraw-api-openapi.yml
- filename: dopex-xsyk-api-openapi.yml
  format: yaml
  label: Dopex xSYK API
  slug: dopex-xsyk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopex/openapi/dopex-xsyk-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stryke.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 15:45:50 2027 GMT
  host: www.stryke.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 06:28:41 2027 GMT
  host: docs.stryke.xyz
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
- cert_expires: Jan 17 15:20:00 2027 GMT
  host: api.stryke.xyz
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dopex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dopex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dopex
provider_slug: dopex
slug: dopex-domain-security
source_filename: dopex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stryke.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 15:45:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.stryke.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 06:28:41 2027 GMT\n  hsts: false\n- host: api.stryke.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:20:00 2027 GMT\n  hsts: null\ndomains:\n- domain: stryke.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dopex/security/dopex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DeFi
- Decentralized Options
- SSOV
- Options Exchange
- Arbitrum
- DPX
- rDPX
- Staking
- Implied Volatility
- Black-Scholes
- Options Pricing
- CLAMM
- Cryptocurrency
- Web3
- EVM
---
