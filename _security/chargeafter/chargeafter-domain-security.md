---
api_specs:
- filename: chargeafter-accounts-api-openapi.yml
  format: yaml
  label: ChargeAfter Accounts API
  slug: chargeafter-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-accounts-api-openapi.yml
- filename: chargeafter-applicationsv3-api-openapi.yml
  format: yaml
  label: ChargeAfter Applications V3 API
  slug: chargeafter-applicationsv3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-applicationsv3-api-openapi.yml
- filename: chargeafter-charges-api-openapi.yml
  format: yaml
  label: ChargeAfter Charges API
  slug: chargeafter-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-charges-api-openapi.yml
- filename: chargeafter-checkout-api-openapi.yml
  format: yaml
  label: ChargeAfter Checkout API
  slug: chargeafter-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-checkout-api-openapi.yml
- filename: chargeafter-consumer-management-api-openapi.yml
  format: yaml
  label: ChargeAfter Consumer Management API
  slug: chargeafter-consumer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-consumer-management-api-openapi.yml
- filename: chargeafter-consumersv2-api-openapi.yml
  format: yaml
  label: ChargeAfter Consumers V2 API
  slug: chargeafter-consumersv2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-consumersv2-api-openapi.yml
- filename: chargeafter-fundings-api-openapi.yml
  format: yaml
  label: ChargeAfter Fundings API
  slug: chargeafter-fundings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-fundings-api-openapi.yml
- filename: chargeafter-lenders-api-openapi.yml
  format: yaml
  label: ChargeAfter Lenders API
  slug: chargeafter-lenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-lenders-api-openapi.yml
- filename: chargeafter-links-api-openapi.yml
  format: yaml
  label: ChargeAfter Links API
  slug: chargeafter-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-links-api-openapi.yml
- filename: chargeafter-orders-api-openapi.yml
  format: yaml
  label: ChargeAfter Orders API
  slug: chargeafter-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-orders-api-openapi.yml
- filename: chargeafter-sessionsv3-api-openapi.yml
  format: yaml
  label: ChargeAfter Sessions V3 API
  slug: chargeafter-sessionsv3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-sessionsv3-api-openapi.yml
- filename: chargeafter-transactions-api-openapi.yml
  format: yaml
  label: ChargeAfter Transactions API
  slug: chargeafter-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargeafter/openapi/chargeafter-transactions-api-openapi.yml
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
  domain: chargeafter.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Mar  4 18:18:48 2027 GMT
  host: chargeafter.com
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
- cert_expires: Feb 10 18:47:58 2027 GMT
  host: docs.chargeafter.com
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
- cert_expires: Mar  4 18:18:48 2027 GMT
  host: api.chargeafter.com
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
name: ChargeAfter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChargeAfter, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChargeAfter
provider_slug: chargeafter
slug: chargeafter-domain-security
source_filename: chargeafter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chargeafter.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:18:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.chargeafter.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:47:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.chargeafter.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:18:48 2027 GMT\n  hsts: null\ndomains:\n- domain: chargeafter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chargeafter/security/chargeafter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Services
- Payments
- Lending
- Buy Now Pay Later
- Embedded Finance
- Point-of-Sale
- E-Commerce
- Checkout
- Consumer Credit
- Retail
---
