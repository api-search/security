---
api_specs:
- filename: dlocal-accounts-api-openapi.yml
  format: yaml
  label: dLocal Accounts API
  slug: dlocal-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-accounts-api-openapi.yml
- filename: dlocal-balance-api-openapi.yml
  format: yaml
  label: dLocal Balance API
  slug: dlocal-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-balance-api-openapi.yml
- filename: dlocal-bank-accounts-api-openapi.yml
  format: yaml
  label: dLocal Bank Accounts API
  slug: dlocal-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-bank-accounts-api-openapi.yml
- filename: dlocal-chargebacks-api-openapi.yml
  format: yaml
  label: dLocal Chargebacks API
  slug: dlocal-chargebacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-chargebacks-api-openapi.yml
- filename: dlocal-documents-api-openapi.yml
  format: yaml
  label: dLocal Documents API
  slug: dlocal-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-documents-api-openapi.yml
- filename: dlocal-kyc-api-openapi.yml
  format: yaml
  label: dLocal KYC API
  slug: dlocal-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-kyc-api-openapi.yml
- filename: dlocal-payment-methods-api-openapi.yml
  format: yaml
  label: dLocal Payment Methods API
  slug: dlocal-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-payment-methods-api-openapi.yml
- filename: dlocal-payments-api-openapi.yml
  format: yaml
  label: dLocal Payments API
  slug: dlocal-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-payments-api-openapi.yml
- filename: dlocal-payouts-api-openapi.yml
  format: yaml
  label: dLocal Payouts API
  slug: dlocal-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-payouts-api-openapi.yml
- filename: dlocal-refunds-api-openapi.yml
  format: yaml
  label: dLocal Refunds API
  slug: dlocal-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-refunds-api-openapi.yml
- filename: dlocal-tokens-api-openapi.yml
  format: yaml
  label: dLocal Tokens API
  slug: dlocal-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-tokens-api-openapi.yml
- filename: dlocal-transfers-api-openapi.yml
  format: yaml
  label: dLocal Transfers API
  slug: dlocal-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-transfers-api-openapi.yml
- filename: dlocal-verifications-api-openapi.yml
  format: yaml
  label: dLocal Verifications API
  slug: dlocal-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-verifications-api-openapi.yml
- filename: dlocal-currency-api-openapi.yml
  format: yaml
  label: dLocal Currency API
  slug: dlocal-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlocal/openapi/dlocal-currency-api-openapi.yml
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
  domain: dlocal.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: dlocal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: www.dlocal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 09:49:51 2027 GMT
  host: docs.dlocal.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: dLocal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dLocal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: dLocal
provider_slug: dlocal
slug: dlocal-domain-security
source_filename: dlocal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dlocal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: false\n- host: www.dlocal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: false\n- host: docs.dlocal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:49:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dlocal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dlocal/security/dlocal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Emerging Markets
- Pay-In
- Payouts
- Fintech
- Latin America
- Africa
- Asia
- Local Payment Methods
- Payment Processing
- Cross-Border Payments
---
