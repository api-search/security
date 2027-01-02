---
api_specs:
- filename: orca-protocol-api-openapi.yml
  format: yaml
  label: Orca Protocol API
  slug: orca-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orca/openapi/orca-protocol-api-openapi.yml
- filename: orca-tokens-api-openapi.yml
  format: yaml
  label: Orca Tokens API
  slug: orca-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orca/openapi/orca-tokens-api-openapi.yml
- filename: orca-whirlpools-api-openapi.yml
  format: yaml
  label: Orca Whirlpools API
  slug: orca-whirlpools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orca/openapi/orca-whirlpools-api-openapi.yml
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
  domain: orca.so
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - openai
hosts:
- cert_expires: Feb  9 00:15:28 2027 GMT
  host: orca.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 15:47:55 2027 GMT
  host: docs.orca.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:52:23 2027 GMT
  host: api.orca.so
  hsts: false
  https: true
  https_record:
    alpn:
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
name: Orca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orca, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Orca
provider_slug: orca
slug: orca-domain-security
source_filename: orca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orca.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:15:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.orca.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:47:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.orca.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:52:23 2027 GMT\n  hsts: false\ndomains:\n- domain: orca.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - openai\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orca/security/orca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Defi Dex
- DeFi
- Decentralized Exchange
- Solana
- AMM
- Liquidity
- Concentrated Liquidity
- Blockchain
- Cryptocurrency
---
