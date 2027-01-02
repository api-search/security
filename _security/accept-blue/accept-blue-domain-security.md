---
api_specs:
- filename: accept-blue-apple-session-api-openapi.yml
  format: yaml
  label: accept.blue Apple Session API
  slug: accept-blue-apple-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-apple-session-api-openapi.yml
- filename: accept-blue-batches-api-openapi.yml
  format: yaml
  label: accept.blue Batches API
  slug: accept-blue-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-batches-api-openapi.yml
- filename: accept-blue-categories-api-openapi.yml
  format: yaml
  label: accept.blue Categories API
  slug: accept-blue-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-categories-api-openapi.yml
- filename: accept-blue-customers-api-openapi.yml
  format: yaml
  label: accept.blue Customers API
  slug: accept-blue-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-customers-api-openapi.yml
- filename: accept-blue-invoice-products-api-openapi.yml
  format: yaml
  label: accept.blue Invoice Products API
  slug: accept-blue-invoice-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-invoice-products-api-openapi.yml
- filename: accept-blue-invoices-api-openapi.yml
  format: yaml
  label: accept.blue Invoices API
  slug: accept-blue-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-invoices-api-openapi.yml
- filename: accept-blue-merchant-source-keys-api-openapi.yml
  format: yaml
  label: accept.blue Merchant Source Keys API
  slug: accept-blue-merchant-source-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-merchant-source-keys-api-openapi.yml
- filename: accept-blue-merchants-api-openapi.yml
  format: yaml
  label: accept.blue Merchants API
  slug: accept-blue-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-merchants-api-openapi.yml
- filename: accept-blue-payment-methods-api-openapi.yml
  format: yaml
  label: accept.blue Payment Methods API
  slug: accept-blue-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-payment-methods-api-openapi.yml
- filename: accept-blue-payment-pages-api-openapi.yml
  format: yaml
  label: accept.blue Payment Pages API
  slug: accept-blue-payment-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-payment-pages-api-openapi.yml
- filename: accept-blue-processing-charges-api-openapi.yml
  format: yaml
  label: accept.blue Processing Charges API
  slug: accept-blue-processing-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-processing-charges-api-openapi.yml
- filename: accept-blue-processing-credit-api-openapi.yml
  format: yaml
  label: accept.blue Processing Credit API
  slug: accept-blue-processing-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-processing-credit-api-openapi.yml
- filename: accept-blue-products-api-openapi.yml
  format: yaml
  label: accept.blue Products API
  slug: accept-blue-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-products-api-openapi.yml
- filename: accept-blue-recurring-schedules-api-openapi.yml
  format: yaml
  label: accept.blue Recurring Schedules API
  slug: accept-blue-recurring-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-recurring-schedules-api-openapi.yml
- filename: accept-blue-saved-cards-api-openapi.yml
  format: yaml
  label: accept.blue Saved Cards API
  slug: accept-blue-saved-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-saved-cards-api-openapi.yml
- filename: accept-blue-surcharge-api-openapi.yml
  format: yaml
  label: accept.blue Surcharge API
  slug: accept-blue-surcharge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-surcharge-api-openapi.yml
- filename: accept-blue-transactions-api-openapi.yml
  format: yaml
  label: accept.blue Transactions API
  slug: accept-blue-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-transactions-api-openapi.yml
- filename: accept-blue-webhooks-api-openapi.yml
  format: yaml
  label: accept.blue Webhooks API
  slug: accept-blue-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: accept.blue
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 02:19:02 2027 GMT
  host: accept.blue
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: accept.blue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for accept.blue, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: accept.blue
provider_slug: accept-blue
slug: accept-blue-domain-security
source_filename: accept-blue-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: accept.blue\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 02:19:02 2027 GMT\n  hsts: null\ndomains:\n- domain: accept.blue\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/accept-blue/security/accept-blue-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- Payment Gateway
- Credit Cards
- ACH
- Tokenization
- Recurring Billing
- Invoicing
- Webhooks
---
