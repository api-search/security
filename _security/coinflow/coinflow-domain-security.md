---
api_specs:
- filename: coinflow-authentication-api-openapi.yml
  format: yaml
  label: Coinflow Authentication API
  slug: coinflow-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-authentication-api-openapi.yml
- filename: coinflow-checkout-api-openapi.yml
  format: yaml
  label: Coinflow Checkout API
  slug: coinflow-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-checkout-api-openapi.yml
- filename: coinflow-customers-api-openapi.yml
  format: yaml
  label: Coinflow Customers API
  slug: coinflow-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-customers-api-openapi.yml
- filename: coinflow-events-api-openapi.yml
  format: yaml
  label: Coinflow Events API
  slug: coinflow-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-events-api-openapi.yml
- filename: coinflow-marketplace-api-openapi.yml
  format: yaml
  label: Coinflow Marketplace API
  slug: coinflow-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-marketplace-api-openapi.yml
- filename: coinflow-merchant-api-openapi.yml
  format: yaml
  label: Coinflow Merchant API
  slug: coinflow-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-merchant-api-openapi.yml
- filename: coinflow-merchantsubscription-api-openapi.yml
  format: yaml
  label: Coinflow Merchant Subscription API
  slug: coinflow-merchantsubscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-merchantsubscription-api-openapi.yml
- filename: coinflow-redeem-api-openapi.yml
  format: yaml
  label: Coinflow Redeem API
  slug: coinflow-redeem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-redeem-api-openapi.yml
- filename: coinflow-refund-api-openapi.yml
  format: yaml
  label: Coinflow Refund API
  slug: coinflow-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-refund-api-openapi.yml
- filename: coinflow-submerchant-api-openapi.yml
  format: yaml
  label: Coinflow Sub Merchant API
  slug: coinflow-submerchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-submerchant-api-openapi.yml
- filename: coinflow-subscription-api-openapi.yml
  format: yaml
  label: Coinflow Subscription API
  slug: coinflow-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-subscription-api-openapi.yml
- filename: coinflow-utilities-api-openapi.yml
  format: yaml
  label: Coinflow Utilities API
  slug: coinflow-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-utilities-api-openapi.yml
- filename: coinflow-withdraw-api-openapi.yml
  format: yaml
  label: Coinflow Withdraw API
  slug: coinflow-withdraw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-withdraw-api-openapi.yml
- filename: coinflow-merchantaccounts-api-openapi.yml
  format: yaml
  label: Coinflow Merchant Accounts API
  slug: coinflow-merchantaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-merchantaccounts-api-openapi.yml
- filename: coinflow-card-tokenization-api-openapi.yml
  format: yaml
  label: Coinflow Card Tokenization API
  slug: coinflow-card-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-card-tokenization-api-openapi.yml
- filename: coinflow-api-reference-api-openapi.yml
  format: yaml
  label: Coinflow API Reference API
  slug: coinflow-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinflow/openapi/coinflow-api-reference-api-openapi.yml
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
  domain: coinflow.cash
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 15:33:49 2027 GMT
  host: coinflow.cash
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 20:46:34 2027 GMT
  host: docs.coinflow.cash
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
- cert_expires: Feb  9 22:02:51 2027 GMT
  host: api.coinflow.cash
  hsts: true
  hsts_max_age: 31536000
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
name: Coinflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coinflow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Coinflow
provider_slug: coinflow
slug: coinflow-domain-security
source_filename: coinflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coinflow.cash\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:33:49 2027 GMT\n  hsts: false\n- host: docs.coinflow.cash\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:46:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.coinflow.cash\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:02:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: coinflow.cash\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coinflow/security/coinflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Payments
- Stablecoins
- USDC
- Checkout
- Payouts
- Marketplace
- Web3
- Fintech
---
