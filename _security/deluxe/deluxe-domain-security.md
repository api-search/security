---
api_specs:
- filename: deluxe-american-api-openapi.yml
  format: yaml
  label: Deluxe Corporation American API
  slug: deluxe-american-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-american-api-openapi.yml
- filename: deluxe-batches-api-openapi.yml
  format: yaml
  label: Deluxe Corporation Batches API
  slug: deluxe-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-batches-api-openapi.yml
- filename: deluxe-customers-api-openapi.yml
  format: yaml
  label: Deluxe Corporation Customers API
  slug: deluxe-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-customers-api-openapi.yml
- filename: deluxe-emv-api-openapi.yml
  format: yaml
  label: Deluxe Corporation Emv API
  slug: deluxe-emv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-emv-api-openapi.yml
- filename: deluxe-events-api-openapi.yml
  format: yaml
  label: Deluxe Corporation Events API
  slug: deluxe-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-events-api-openapi.yml
- filename: deluxe-invoices-api-openapi.yml
  format: yaml
  label: Deluxe Corporation Invoices API
  slug: deluxe-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-invoices-api-openapi.yml
- filename: deluxe-payments-api-openapi.yml
  format: yaml
  label: Deluxe Corporation Payments API
  slug: deluxe-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-payments-api-openapi.yml
- filename: deluxe-refunds-api-openapi.yml
  format: yaml
  label: Deluxe Corporation Refunds API
  slug: deluxe-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-refunds-api-openapi.yml
- filename: deluxe-reports-api-openapi.yml
  format: yaml
  label: Deluxe Corporation Reports API
  slug: deluxe-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-reports-api-openapi.yml
- filename: deluxe-secservices-api-openapi.yml
  format: yaml
  label: Deluxe Corporation Secservices API
  slug: deluxe-secservices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-secservices-api-openapi.yml
- filename: deluxe-subscriptions-api-openapi.yml
  format: yaml
  label: Deluxe Corporation Subscriptions API
  slug: deluxe-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-subscriptions-api-openapi.yml
- filename: deluxe-payment-links-api-openapi.yml
  format: yaml
  label: Deluxe Payment Links API
  slug: deluxe-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-payment-links-api-openapi.yml
- filename: deluxe-payment-methods-api-openapi.yml
  format: yaml
  label: Deluxe Payment Methods API
  slug: deluxe-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deluxe/openapi/deluxe-payment-methods-api-openapi.yml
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
  domain: deluxe.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - openai
  - postman
  - webex
hosts:
- cert_expires: Apr  4 22:26:29 2027 GMT
  host: www.deluxe.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 19:46:35 2027 GMT
  host: developer.deluxe.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 20:26:25 2027 GMT
  host: api.deluxe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Deluxe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deluxe, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Deluxe
provider_slug: deluxe
slug: deluxe-domain-security
source_filename: deluxe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deluxe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 22:26:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.deluxe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 19:46:35 2027 GMT\n  hsts: false\n- host: api.deluxe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:26:25 2027 GMT\n  hsts: null\ndomains:\n- domain: deluxe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - postman\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deluxe/security/deluxe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Merchant Services
- Card Processing
- ACH
- Invoicing
- Subscription
- Tokenization
- Webhook
- Reporting
- Data Analytics
- Marketing
- Small Business
---
