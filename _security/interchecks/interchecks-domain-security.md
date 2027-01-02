---
api_specs:
- filename: interchecks-accounts-api-openapi.yml
  format: yaml
  label: Interchecks Accounts API
  slug: interchecks-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-accounts-api-openapi.yml
- filename: interchecks-authentication-api-openapi.yml
  format: yaml
  label: Interchecks Authentication API
  slug: interchecks-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-authentication-api-openapi.yml
- filename: interchecks-payers-api-openapi.yml
  format: yaml
  label: Interchecks Payers API
  slug: interchecks-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-payers-api-openapi.yml
- filename: interchecks-payload-api-openapi.yml
  format: yaml
  label: Interchecks Payload API
  slug: interchecks-payload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-payload-api-openapi.yml
- filename: interchecks-payment-accounts-bank-api-openapi.yml
  format: yaml
  label: Interchecks Payment Accounts - Bank API
  slug: interchecks-payment-accounts-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-payment-accounts-bank-api-openapi.yml
- filename: interchecks-payment-accounts-card-api-openapi.yml
  format: yaml
  label: Interchecks Payment Accounts - Card API
  slug: interchecks-payment-accounts-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-payment-accounts-card-api-openapi.yml
- filename: interchecks-payment-accounts-paypal-api-openapi.yml
  format: yaml
  label: Interchecks Payment Accounts - PayPal API
  slug: interchecks-payment-accounts-paypal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-payment-accounts-paypal-api-openapi.yml
- filename: interchecks-payments-api-openapi.yml
  format: yaml
  label: Interchecks Payments API
  slug: interchecks-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-payments-api-openapi.yml
- filename: interchecks-recipient-emails-api-openapi.yml
  format: yaml
  label: Interchecks Recipient Emails API
  slug: interchecks-recipient-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-recipient-emails-api-openapi.yml
- filename: interchecks-recipient-verification-api-openapi.yml
  format: yaml
  label: Interchecks Recipient Verification API
  slug: interchecks-recipient-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-recipient-verification-api-openapi.yml
- filename: interchecks-recipients-api-openapi.yml
  format: yaml
  label: Interchecks Recipients API
  slug: interchecks-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-recipients-api-openapi.yml
- filename: interchecks-reports-api-openapi.yml
  format: yaml
  label: Interchecks Reports API
  slug: interchecks-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-reports-api-openapi.yml
- filename: interchecks-test-harness-api-openapi.yml
  format: yaml
  label: Interchecks Test Harness API
  slug: interchecks-test-harness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-test-harness-api-openapi.yml
- filename: interchecks-transactions-api-openapi.yml
  format: yaml
  label: Interchecks Transactions API
  slug: interchecks-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-transactions-api-openapi.yml
- filename: interchecks-widgets-api-openapi.yml
  format: yaml
  label: Interchecks Widgets API
  slug: interchecks-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-widgets-api-openapi.yml
- filename: interchecks-oauth2-api-openapi.yml
  format: yaml
  label: Interchecks Oauth2 API
  slug: interchecks-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interchecks/openapi/interchecks-oauth2-api-openapi.yml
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
  domain: interchecks.com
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
  - microsoft
  - postman
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: interchecks.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 17:34:55 2027 GMT
  host: home.interchecks.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 13:18:36 2027 GMT
  host: docs-v2.interchecks.com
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
- cert_expires: Feb 13 15:55:21 2027 GMT
  host: prod.api.interchecks.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Interchecks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Interchecks, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Interchecks
provider_slug: interchecks
slug: interchecks-domain-security
source_filename: interchecks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: home.interchecks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:34:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs-v2.interchecks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:18:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: prod.api.interchecks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:55:21 2027 GMT\n  hsts: null\ndomains:\n- domain: interchecks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: interchecks.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/interchecks/security/interchecks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payouts
- ACH
- Real-Time Payments
- Instant Payments
- Disbursements
- Cards
- Financial Services
- Fintech
- Webhook
---
