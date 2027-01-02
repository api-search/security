---
api_specs:
- filename: parafi-avalanche-api-openapi.yml
  format: yaml
  label: Parafi Avalanche API
  slug: parafi-avalanche-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parafi/openapi/parafi-avalanche-api-openapi.yml
- filename: parafi-ethereum-api-openapi.yml
  format: yaml
  label: Parafi Ethereum API
  slug: parafi-ethereum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parafi/openapi/parafi-ethereum-api-openapi.yml
- filename: parafi-market-api-openapi.yml
  format: yaml
  label: Parafi Market API
  slug: parafi-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parafi/openapi/parafi-market-api-openapi.yml
- filename: parafi-solana-api-openapi.yml
  format: yaml
  label: Parafi Solana API
  slug: parafi-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parafi/openapi/parafi-solana-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: parafi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - dropbox
  - google
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: parafi.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 21 21:55:37 2027 GMT
  host: parafi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 07:26:41 2027 GMT
  host: parafi.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Parafi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parafi, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Parafi
provider_slug: parafi
slug: parafi-domain-security
source_filename: parafi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parafi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:55:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: parafi.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:26:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: parafi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - dropbox\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: parafi.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n\
  \  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parafi/security/parafi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Blockchain
- Digital Assets
- Staking
- Validator
- Solana
- Ethereum
- Avalanche
- DeFi
- Market Data
---
