---
api_specs:
- filename: coinlist-kyc-api-openapi.yml
  format: yaml
  label: CoinList KYC API
  slug: coinlist-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-kyc-api-openapi.yml
- filename: coinlist-offers-api-openapi.yml
  format: yaml
  label: CoinList Offers API
  slug: coinlist-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-offers-api-openapi.yml
- filename: coinlist-participations-api-openapi.yml
  format: yaml
  label: CoinList Participations API
  slug: coinlist-participations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-participations-api-openapi.yml
- filename: coinlist-pii-api-openapi.yml
  format: yaml
  label: CoinList Pii API
  slug: coinlist-pii-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-pii-api-openapi.yml
- filename: coinlist-requirements-api-openapi.yml
  format: yaml
  label: CoinList Requirements API
  slug: coinlist-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-requirements-api-openapi.yml
- filename: coinlist-swap-api-openapi.yml
  format: yaml
  label: CoinList Swap API
  slug: coinlist-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-swap-api-openapi.yml
- filename: coinlist-token-api-openapi.yml
  format: yaml
  label: CoinList Token API
  slug: coinlist-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-token-api-openapi.yml
- filename: coinlist-wallet-api-openapi.yml
  format: yaml
  label: CoinList Wallet API
  slug: coinlist-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-wallet-api-openapi.yml
- filename: coinlist-wallet-ownership-api-openapi.yml
  format: yaml
  label: CoinList Wallet Ownership API
  slug: coinlist-wallet-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-wallet-ownership-api-openapi.yml
- filename: coinlist-oauth-api-openapi.yml
  format: yaml
  label: CoinList O Auth API
  slug: coinlist-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-oauth-api-openapi.yml
- filename: coinlist-ondo-api-openapi.yml
  format: yaml
  label: CoinList Ondo API
  slug: coinlist-ondo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-ondo-api-openapi.yml
- filename: coinlist-document-submissions-api-openapi.yml
  format: yaml
  label: CoinList document submissions API
  slug: coinlist-document-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-document-submissions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: coinlist.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Mar 12 14:16:56 2027 GMT
  host: coinlist.co
  hsts: false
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
- cert_expires: Feb  3 00:35:54 2027 GMT
  host: docs.passage.coinlist.co
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 12 14:16:56 2027 GMT
  host: api.coinlist.co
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CoinList Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CoinList, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CoinList
provider_slug: coinlist
slug: coinlist-domain-security
source_filename: coinlist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coinlist.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 14:16:56 2027 GMT\n  hsts: false\n- host: docs.passage.coinlist.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 00:35:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.coinlist.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 14:16:56 2027 GMT\n  hsts: null\ndomains:\n- domain: coinlist.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n \
  \ - anthropic\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coinlist/security/coinlist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Cryptocurrency
- Token Sales
- Tokenized Equities
- KYC
- OAuth
- Blockchain
- Digital Assets
- Embedded Finance
- Authentication
---
