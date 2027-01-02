---
api_specs:
- filename: moniepoint-authentication-api-openapi.yml
  format: yaml
  label: Moniepoint Authentication API
  slug: moniepoint-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-authentication-api-openapi.yml
- filename: moniepoint-banks-api-openapi.yml
  format: yaml
  label: Moniepoint Banks API
  slug: moniepoint-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-banks-api-openapi.yml
- filename: moniepoint-bills-payment-api-openapi.yml
  format: yaml
  label: Moniepoint Bills Payment API
  slug: moniepoint-bills-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-bills-payment-api-openapi.yml
- filename: moniepoint-bulk-transfers-api-openapi.yml
  format: yaml
  label: Moniepoint Bulk Transfers API
  slug: moniepoint-bulk-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-bulk-transfers-api-openapi.yml
- filename: moniepoint-debits-api-openapi.yml
  format: yaml
  label: Moniepoint Debits API
  slug: moniepoint-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-debits-api-openapi.yml
- filename: moniepoint-invoices-api-openapi.yml
  format: yaml
  label: Moniepoint Invoices API
  slug: moniepoint-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-invoices-api-openapi.yml
- filename: moniepoint-limit-profiles-api-openapi.yml
  format: yaml
  label: Moniepoint Limit Profiles API
  slug: moniepoint-limit-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-limit-profiles-api-openapi.yml
- filename: moniepoint-mandates-api-openapi.yml
  format: yaml
  label: Moniepoint Mandates API
  slug: moniepoint-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-mandates-api-openapi.yml
- filename: moniepoint-push-payments-api-openapi.yml
  format: yaml
  label: Moniepoint Push Payments API
  slug: moniepoint-push-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-push-payments-api-openapi.yml
- filename: moniepoint-refunds-api-openapi.yml
  format: yaml
  label: Moniepoint Refunds API
  slug: moniepoint-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-refunds-api-openapi.yml
- filename: moniepoint-reserved-accounts-api-openapi.yml
  format: yaml
  label: Moniepoint Reserved Accounts API
  slug: moniepoint-reserved-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-reserved-accounts-api-openapi.yml
- filename: moniepoint-settlements-api-openapi.yml
  format: yaml
  label: Moniepoint Settlements API
  slug: moniepoint-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-settlements-api-openapi.yml
- filename: moniepoint-single-transfers-api-openapi.yml
  format: yaml
  label: Moniepoint Single Transfers API
  slug: moniepoint-single-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-single-transfers-api-openapi.yml
- filename: moniepoint-transactions-api-openapi.yml
  format: yaml
  label: Moniepoint Transactions API
  slug: moniepoint-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-transactions-api-openapi.yml
- filename: moniepoint-verification-api-openapi.yml
  format: yaml
  label: Moniepoint Verification API
  slug: moniepoint-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-verification-api-openapi.yml
- filename: moniepoint-wallet-api-openapi.yml
  format: yaml
  label: Moniepoint Wallet API
  slug: moniepoint-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-wallet-api-openapi.yml
- filename: moniepoint-wallets-api-openapi.yml
  format: yaml
  label: Moniepoint Wallets API
  slug: moniepoint-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-wallets-api-openapi.yml
- filename: moniepoint-subaccounts-api-openapi.yml
  format: yaml
  label: Moniepoint Subaccounts API
  slug: moniepoint-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moniepoint/openapi/moniepoint-subaccounts-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: moniepoint.com
  mta_sts: false
  mx: 10
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: monnify.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 14:49:30 2027 GMT
  host: moniepoint.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 15:49:15 2027 GMT
  host: developers.monnify.com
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
- cert_expires: Feb 23 17:19:12 2027 GMT
  host: api.monnify.com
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
name: Moniepoint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moniepoint, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Moniepoint
provider_slug: moniepoint
slug: moniepoint-domain-security
source_filename: moniepoint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moniepoint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 14:49:30 2027 GMT\n  hsts: false\n- host: developers.monnify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:49:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.monnify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:19:12 2027 GMT\n  hsts: null\ndomains:\n- domain: moniepoint.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - postman\n\
  \  mx: 10\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: monnify.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moniepoint/security/moniepoint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Africa
- Nigeria
- Payments
- Banking
- Fintech
- Acquiring
- Point-of-Sale
- Collection
- Disbursements
- Virtual Accounts
- Direct Debit
- Bills Payment
- Small Business
- Working Capital
- Unicorn
---
