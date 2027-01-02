---
api_specs:
- filename: dinari-accounts-api-openapi.yml
  format: yaml
  label: Dinari Accounts API
  slug: dinari-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinari/openapi/dinari-accounts-api-openapi.yml
- filename: dinari-corporate-actions-api-openapi.yml
  format: yaml
  label: Dinari Corporate Actions API
  slug: dinari-corporate-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinari/openapi/dinari-corporate-actions-api-openapi.yml
- filename: dinari-entities-api-openapi.yml
  format: yaml
  label: Dinari Entities API
  slug: dinari-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinari/openapi/dinari-entities-api-openapi.yml
- filename: dinari-kyc-api-openapi.yml
  format: yaml
  label: Dinari KYC API
  slug: dinari-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinari/openapi/dinari-kyc-api-openapi.yml
- filename: dinari-managed-orders-api-openapi.yml
  format: yaml
  label: Dinari Managed Orders API
  slug: dinari-managed-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinari/openapi/dinari-managed-orders-api-openapi.yml
- filename: dinari-market-data-api-openapi.yml
  format: yaml
  label: Dinari Market Data API
  slug: dinari-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinari/openapi/dinari-market-data-api-openapi.yml
- filename: dinari-order-requests-api-openapi.yml
  format: yaml
  label: Dinari Order Requests API
  slug: dinari-order-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinari/openapi/dinari-order-requests-api-openapi.yml
- filename: dinari-orders-api-openapi.yml
  format: yaml
  label: Dinari Orders API
  slug: dinari-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinari/openapi/dinari-orders-api-openapi.yml
- filename: dinari-wallets-api-openapi.yml
  format: yaml
  label: Dinari Wallets API
  slug: dinari-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinari/openapi/dinari-wallets-api-openapi.yml
- filename: dinari-withdrawals-api-openapi.yml
  format: yaml
  label: Dinari Withdrawals API
  slug: dinari-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinari/openapi/dinari-withdrawals-api-openapi.yml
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
  domain: dinari.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar 15 22:23:08 2027 GMT
  host: dinari.com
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
- cert_expires: Feb  1 10:48:17 2027 GMT
  host: docs.dinari.com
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
- cert_expires: Jan 19 19:08:57 2027 GMT
  host: api-enterprise.sbt.dinari.com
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
name: Dinari Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dinari, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dinari
provider_slug: dinari
slug: dinari-domain-security
source_filename: dinari-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dinari.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 22:23:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.dinari.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 10:48:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-enterprise.sbt.dinari.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:08:57 2027 GMT\n  hsts: null\ndomains:\n- domain: dinari.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dinari/security/dinari-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tokenized Securities
- Stocks
- ETFs
- Brokerage
- Market Data
- Blockchain
- Stablecoins
- Fintech
- KYC
- Order
- Wallets
- Real-Time
- Financial Services
---
