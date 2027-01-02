---
api_specs:
- filename: payments-ai-api-keys-api-openapi.yml
  format: yaml
  label: payments-ai API Keys API
  slug: payments-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-api-keys-api-openapi.yml
- filename: payments-ai-buyer-checkout-api-openapi.yml
  format: yaml
  label: payments-ai Buyer checkout API
  slug: payments-ai-buyer-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-buyer-checkout-api-openapi.yml
- filename: payments-ai-checkout-api-openapi.yml
  format: yaml
  label: payments-ai Checkout API
  slug: payments-ai-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-checkout-api-openapi.yml
- filename: payments-ai-customers-api-openapi.yml
  format: yaml
  label: payments-ai Customers API
  slug: payments-ai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-customers-api-openapi.yml
- filename: payments-ai-invoices-api-openapi.yml
  format: yaml
  label: payments-ai Invoices API
  slug: payments-ai-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-invoices-api-openapi.yml
- filename: payments-ai-json-api-openapi.yml
  format: yaml
  label: payments-ai JSON API
  slug: payments-ai-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-json-api-openapi.yml
- filename: payments-ai-markdown-api-openapi.yml
  format: yaml
  label: payments-ai Markdown API
  slug: payments-ai-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-markdown-api-openapi.yml
- filename: payments-ai-merchant-api-openapi.yml
  format: yaml
  label: payments-ai Merchant API
  slug: payments-ai-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-merchant-api-openapi.yml
- filename: payments-ai-orders-api-openapi.yml
  format: yaml
  label: payments-ai Orders API
  slug: payments-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-orders-api-openapi.yml
- filename: payments-ai-pages-api-openapi.yml
  format: yaml
  label: payments-ai Pages API
  slug: payments-ai-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-pages-api-openapi.yml
- filename: payments-ai-products-api-openapi.yml
  format: yaml
  label: payments-ai Products API
  slug: payments-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-products-api-openapi.yml
- filename: payments-ai-public-api-api-openapi.yml
  format: yaml
  label: payments-ai Public API
  slug: payments-ai-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-public-api-api-openapi.yml
- filename: payments-ai-subscriptions-api-openapi.yml
  format: yaml
  label: payments-ai Subscriptions API
  slug: payments-ai-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-subscriptions-api-openapi.yml
- filename: payments-ai-transactions-api-openapi.yml
  format: yaml
  label: payments-ai Transactions API
  slug: payments-ai-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payments-ai/openapi/payments-ai-transactions-api-openapi.yml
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
  domain: payments.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 25 11:01:08 2027 GMT
  host: payments.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: sandbox.mor.payments.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 25 11:01:08 2027 GMT
  host: www.payments.ai
  hsts: false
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
name: payments-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for payments-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: payments-ai
provider_slug: payments-ai
slug: payments-ai-domain-security
source_filename: payments-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payments.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 11:01:08 2027 GMT\n  hsts: false\n- host: sandbox.mor.payments.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: null\n- host: www.payments.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 11:01:08 2027 GMT\n  hsts: false\ndomains:\n- domain: payments.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payments-ai/security/payments-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- Artificial Intelligence
- Fintech
- Merchant of Record
- Payment Orchestration
---
