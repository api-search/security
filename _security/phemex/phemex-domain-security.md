---
api_specs:
- filename: phemex-account-api-openapi.yml
  format: yaml
  label: Phemex Account API
  slug: phemex-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phemex/openapi/phemex-account-api-openapi.yml
- filename: phemex-conversion-api-openapi.yml
  format: yaml
  label: Phemex Conversion API
  slug: phemex-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phemex/openapi/phemex-conversion-api-openapi.yml
- filename: phemex-market-data-api-openapi.yml
  format: yaml
  label: Phemex Market Data API
  slug: phemex-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phemex/openapi/phemex-market-data-api-openapi.yml
- filename: phemex-orders-api-openapi.yml
  format: yaml
  label: Phemex Orders API
  slug: phemex-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phemex/openapi/phemex-orders-api-openapi.yml
- filename: phemex-positions-api-openapi.yml
  format: yaml
  label: Phemex Positions API
  slug: phemex-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phemex/openapi/phemex-positions-api-openapi.yml
- filename: phemex-sub-account-transfers-api-openapi.yml
  format: yaml
  label: Phemex Sub-Account Transfers API
  slug: phemex-sub-account-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phemex/openapi/phemex-sub-account-transfers-api-openapi.yml
- filename: phemex-trades-api-openapi.yml
  format: yaml
  label: Phemex Trades API
  slug: phemex-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phemex/openapi/phemex-trades-api-openapi.yml
- filename: phemex-transfers-api-openapi.yml
  format: yaml
  label: Phemex Transfers API
  slug: phemex-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phemex/openapi/phemex-transfers-api-openapi.yml
- filename: phemex-wallets-api-openapi.yml
  format: yaml
  label: Phemex Wallets API
  slug: phemex-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phemex/openapi/phemex-wallets-api-openapi.yml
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
  domain: phemex.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Jun 27 15:19:43 2027 GMT
  host: phemex.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 27 15:19:43 2027 GMT
  host: api.phemex.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 27 15:19:43 2027 GMT
  host: testnet-api.phemex.com
  hsts: null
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
name: Phemex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phemex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Phemex
provider_slug: phemex
slug: phemex-domain-security
source_filename: phemex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phemex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 15:19:43 2027 GMT\n  hsts: false\n- host: api.phemex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 15:19:43 2027 GMT\n  hsts: null\n- host: testnet-api.phemex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 15:19:43 2027 GMT\n  hsts: null\ndomains:\n- domain: phemex.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phemex/security/phemex-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Cryptocurrency
- Derivatives
- Spot Trading
- Perpetual Contracts
- Futures
- WebSocket
- Market Data
---
