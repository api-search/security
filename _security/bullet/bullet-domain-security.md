---
api_specs:
- filename: bullet-account-api-openapi.yml
  format: yaml
  label: Bullet Account API
  slug: bullet-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullet/openapi/bullet-account-api-openapi.yml
- filename: bullet-address-api-openapi.yml
  format: yaml
  label: Bullet Address API
  slug: bullet-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullet/openapi/bullet-address-api-openapi.yml
- filename: bullet-health-api-openapi.yml
  format: yaml
  label: Bullet Health API
  slug: bullet-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullet/openapi/bullet-health-api-openapi.yml
- filename: bullet-market-data-api-openapi.yml
  format: yaml
  label: Bullet Market-Data API
  slug: bullet-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullet/openapi/bullet-market-data-api-openapi.yml
- filename: bullet-rollup-api-openapi.yml
  format: yaml
  label: Bullet Rollup API
  slug: bullet-rollup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullet/openapi/bullet-rollup-api-openapi.yml
- filename: bullet-solanaoffchaintx-api-openapi.yml
  format: yaml
  label: Bullet SolanaOffchainTx API
  slug: bullet-solanaoffchaintx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullet/openapi/bullet-solanaoffchaintx-api-openapi.yml
- filename: bullet-trading-api-openapi.yml
  format: yaml
  label: Bullet Trading API
  slug: bullet-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullet/openapi/bullet-trading-api-openapi.yml
- filename: bullet-tx-api-openapi.yml
  format: yaml
  label: Bullet Tx API
  slug: bullet-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullet/openapi/bullet-tx-api-openapi.yml
- filename: bullet-user-data-beta-api-openapi.yml
  format: yaml
  label: Bullet User Data (Beta) API
  slug: bullet-user-data-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullet/openapi/bullet-user-data-beta-api-openapi.yml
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
  domain: bullet.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 20:18:58 2027 GMT
  host: www.bullet.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 07:47:42 2027 GMT
  host: tradingapi.bullet.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 05:42:31 2027 GMT
  host: tradingapi.mainnet.bullet.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bullet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bullet, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Bullet
provider_slug: bullet
slug: bullet-domain-security
source_filename: bullet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bullet.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:18:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: tradingapi.bullet.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 07:47:42 2027 GMT\n  hsts: false\n- host: tradingapi.mainnet.bullet.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:42:31 2027 GMT\n  hsts: false\ndomains:\n- domain: bullet.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bullet/security/bullet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- DeFi
- Solana
- Cryptocurrency
- Derivatives
- Exchange
- Trading
- Perpetuals
- Lending
- Blockchain
---
