---
api_specs:
- filename: wickfunded-com-account-api-openapi.yml
  format: yaml
  label: WICK FUNDED — The AI-Native Simulated Prop Firm Account API
  slug: wickfunded-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickfunded-com/openapi/wickfunded-com-account-api-openapi.yml
- filename: wickfunded-com-journal-api-openapi.yml
  format: yaml
  label: WICK FUNDED — The AI-Native Simulated Prop Firm Journal API
  slug: wickfunded-com-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickfunded-com/openapi/wickfunded-com-journal-api-openapi.yml
- filename: wickfunded-com-market-data-api-openapi.yml
  format: yaml
  label: WICK FUNDED — The AI-Native Simulated Prop Firm Market data API
  slug: wickfunded-com-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickfunded-com/openapi/wickfunded-com-market-data-api-openapi.yml
- filename: wickfunded-com-trades-api-openapi.yml
  format: yaml
  label: WICK FUNDED — The AI-Native Simulated Prop Firm Trades API
  slug: wickfunded-com-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickfunded-com/openapi/wickfunded-com-trades-api-openapi.yml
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
  domain: wickfunded.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 08:47:21 2027 GMT
  host: wickfunded.com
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
name: WICK FUNDED — The AI-Native Simulated Prop Firm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WICK FUNDED — The AI-Native Simulated Prop Firm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WICK FUNDED — The AI-Native Simulated Prop Firm
provider_slug: wickfunded-com
slug: wickfunded-com-domain-security
source_filename: wickfunded-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wickfunded.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:47:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wickfunded.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wickfunded-com/security/wickfunded-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Simulated Trading
- Prop Firm Simulator
- Trading API
- Fintech
- Trading Platform
---
