---
api_specs:
- filename: zerosettle-cancel-flow-api-openapi.yml
  format: yaml
  label: ZeroSettle Cancel Flow API
  slug: zerosettle-cancel-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-cancel-flow-api-openapi.yml
- filename: zerosettle-checkout-api-openapi.yml
  format: yaml
  label: ZeroSettle Checkout API
  slug: zerosettle-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-checkout-api-openapi.yml
- filename: zerosettle-entitlements-api-openapi.yml
  format: yaml
  label: ZeroSettle Entitlements API
  slug: zerosettle-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-entitlements-api-openapi.yml
- filename: zerosettle-events-api-openapi.yml
  format: yaml
  label: ZeroSettle Events API
  slug: zerosettle-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-events-api-openapi.yml
- filename: zerosettle-migration-api-openapi.yml
  format: yaml
  label: ZeroSettle Migration API
  slug: zerosettle-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-migration-api-openapi.yml
- filename: zerosettle-products-api-openapi.yml
  format: yaml
  label: ZeroSettle Products API
  slug: zerosettle-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-products-api-openapi.yml
- filename: zerosettle-restore-api-openapi.yml
  format: yaml
  label: ZeroSettle Restore API
  slug: zerosettle-restore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-restore-api-openapi.yml
- filename: zerosettle-storekit-api-openapi.yml
  format: yaml
  label: ZeroSettle StoreKit API
  slug: zerosettle-storekit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-storekit-api-openapi.yml
- filename: zerosettle-subscriptions-api-openapi.yml
  format: yaml
  label: ZeroSettle Subscriptions API
  slug: zerosettle-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-subscriptions-api-openapi.yml
- filename: zerosettle-transactions-api-openapi.yml
  format: yaml
  label: ZeroSettle Transactions API
  slug: zerosettle-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-transactions-api-openapi.yml
- filename: zerosettle-upgrade-offers-api-openapi.yml
  format: yaml
  label: ZeroSettle Upgrade Offers API
  slug: zerosettle-upgrade-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-upgrade-offers-api-openapi.yml
- filename: zerosettle-user-offer-api-openapi.yml
  format: yaml
  label: ZeroSettle User Offer API
  slug: zerosettle-user-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerosettle/openapi/zerosettle-user-offer-api-openapi.yml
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
  domain: zerosettle.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 01:23:44 2027 GMT
  host: www.zerosettle.io
  hsts: true
  hsts_max_age: 315360000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 01:23:44 2027 GMT
  host: docs.zerosettle.io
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
- cert_expires: Feb 12 06:21:36 2027 GMT
  host: api.zerosettle.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ZeroSettle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZeroSettle, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ZeroSettle
provider_slug: zerosettle
slug: zerosettle-domain-security
source_filename: zerosettle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zerosettle.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 01:23:44 2027 GMT\n  hsts: true\n  hsts_max_age: 315360000\n- host: docs.zerosettle.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 01:23:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.zerosettle.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:21:36 2027 GMT\n  hsts: null\ndomains:\n- domain: zerosettle.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zerosettle/security/zerosettle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- In-App Purchase
- Subscription
- Merchant of Record
- Billing
- Mobile
- Developer Tools
---
