---
api_specs:
- filename: mamo-business-details-api-openapi.yml
  format: yaml
  label: Mamo Business Details API
  slug: mamo-business-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-business-details-api-openapi.yml
- filename: mamo-cards-api-openapi.yml
  format: yaml
  label: Mamo Cards API
  slug: mamo-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-cards-api-openapi.yml
- filename: mamo-expenses-api-openapi.yml
  format: yaml
  label: Mamo Expenses API
  slug: mamo-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-expenses-api-openapi.yml
- filename: mamo-getting-started-api-openapi.yml
  format: yaml
  label: Mamo Getting Started API
  slug: mamo-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-getting-started-api-openapi.yml
- filename: mamo-invoices-api-openapi.yml
  format: yaml
  label: Mamo Invoices API
  slug: mamo-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-invoices-api-openapi.yml
- filename: mamo-payment-links-api-openapi.yml
  format: yaml
  label: Mamo Payment Links API
  slug: mamo-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-payment-links-api-openapi.yml
- filename: mamo-payouts-api-openapi.yml
  format: yaml
  label: Mamo Payouts API
  slug: mamo-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-payouts-api-openapi.yml
- filename: mamo-receipts-api-openapi.yml
  format: yaml
  label: Mamo Receipts API
  slug: mamo-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-receipts-api-openapi.yml
- filename: mamo-recipients-api-openapi.yml
  format: yaml
  label: Mamo Recipients API
  slug: mamo-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-recipients-api-openapi.yml
- filename: mamo-subscriptions-api-openapi.yml
  format: yaml
  label: Mamo Subscriptions API
  slug: mamo-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-subscriptions-api-openapi.yml
- filename: mamo-transactions-api-openapi.yml
  format: yaml
  label: Mamo Transactions API
  slug: mamo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-transactions-api-openapi.yml
- filename: mamo-webhooks-api-openapi.yml
  format: yaml
  label: Mamo Webhooks API
  slug: mamo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:caa-violations@mamopay.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mamopay.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  6 23:14:47 2027 GMT
  host: mamopay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: mamopay.readme.io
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
- cert_expires: Mar  9 07:05:14 2027 GMT
  host: business.mamopay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mamo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mamo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mamo
provider_slug: mamo
slug: mamo-domain-security
source_filename: mamo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mamopay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:14:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mamopay.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: business.mamopay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 07:05:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mamopay.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:caa-violations@mamopay.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mamo/security/mamo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Fintech
- Payment Links
- Subscription
- Corporate Cards
- Payouts
- Expense Management
- United Arab Emirates
- Middle East
- MENA
---
