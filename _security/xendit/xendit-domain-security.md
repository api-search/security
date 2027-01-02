---
api_specs:
- filename: xendit-balance-api-openapi.yml
  format: yaml
  label: Xendit Balance API
  slug: xendit-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xendit/openapi/xendit-balance-api-openapi.yml
- filename: xendit-customers-api-openapi.yml
  format: yaml
  label: Xendit Customers API
  slug: xendit-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xendit/openapi/xendit-customers-api-openapi.yml
- filename: xendit-invoices-api-openapi.yml
  format: yaml
  label: Xendit Invoices API
  slug: xendit-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xendit/openapi/xendit-invoices-api-openapi.yml
- filename: xendit-payment-requests-api-openapi.yml
  format: yaml
  label: Xendit Payment Requests API
  slug: xendit-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xendit/openapi/xendit-payment-requests-api-openapi.yml
- filename: xendit-payment-tokens-api-openapi.yml
  format: yaml
  label: Xendit Payment Tokens API
  slug: xendit-payment-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xendit/openapi/xendit-payment-tokens-api-openapi.yml
- filename: xendit-payouts-api-openapi.yml
  format: yaml
  label: Xendit Payouts API
  slug: xendit-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xendit/openapi/xendit-payouts-api-openapi.yml
- filename: xendit-refunds-api-openapi.yml
  format: yaml
  label: Xendit Refunds API
  slug: xendit-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xendit/openapi/xendit-refunds-api-openapi.yml
- filename: xendit-transactions-api-openapi.yml
  format: yaml
  label: Xendit Transactions API
  slug: xendit-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xendit/openapi/xendit-transactions-api-openapi.yml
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
  domain: xendit.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Jan 21 15:57:57 2027 GMT
  host: www.xendit.co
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
- cert_expires: Mar 10 07:45:18 2027 GMT
  host: docs.xendit.co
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
- cert_expires: Jan 28 06:01:06 2027 GMT
  host: api.xendit.co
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
name: Xendit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xendit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Xendit
provider_slug: xendit
slug: xendit-domain-security
source_filename: xendit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xendit.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 15:57:57 2027 GMT\n  hsts: null\n- host: docs.xendit.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 07:45:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.xendit.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:01:06 2027 GMT\n  hsts: null\ndomains:\n- domain: xendit.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  -\
  \ globalsign\n  - google\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xendit/security/xendit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Payment Gateway
- Southeast Asia
- Indonesia
- Philippines
- Disbursements
- Digital Wallet
- Virtual Accounts
- Cards
- Financial Infrastructure
---
