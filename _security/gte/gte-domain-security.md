---
api_specs:
- filename: gte-exchange-api-openapi.yml
  format: yaml
  label: GTE Exchange API
  slug: gte-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gte/openapi/gte-exchange-api-openapi.yml
- filename: gte-health-api-openapi.yml
  format: yaml
  label: GTE Health API
  slug: gte-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gte/openapi/gte-health-api-openapi.yml
- filename: gte-info-api-openapi.yml
  format: yaml
  label: GTE Info API
  slug: gte-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gte/openapi/gte-info-api-openapi.yml
- filename: gte-markets-api-openapi.yml
  format: yaml
  label: GTE Markets API
  slug: gte-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gte/openapi/gte-markets-api-openapi.yml
- filename: gte-tokens-api-openapi.yml
  format: yaml
  label: GTE Tokens API
  slug: gte-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gte/openapi/gte-tokens-api-openapi.yml
- filename: gte-users-api-openapi.yml
  format: yaml
  label: GTE Users API
  slug: gte-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gte/openapi/gte-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gte.xyz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 09:57:29 2027 GMT
  host: www.gte.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 07:43:25 2027 GMT
  host: docs.gte.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api-testnet.gte.xyz
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GTE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GTE, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GTE
provider_slug: gte
slug: gte-domain-security
source_filename: gte-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gte.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 09:57:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.gte.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 07:43:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-testnet.gte.xyz\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: gte.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gte/security/gte-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Crypto Defi
- Decentralized Exchange
- Trading
- Market Data
- Order Book
- Perpetuals
- MegaETH
- Blockchain
---
