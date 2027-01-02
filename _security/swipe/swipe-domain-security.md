---
api_specs:
- filename: swipe-customer-api-openapi.yml
  format: yaml
  label: Swipe Customer API
  slug: swipe-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-customer-api-openapi.yml
- filename: swipe-customer-v2-api-openapi.yml
  format: yaml
  label: Swipe Customer V2 API
  slug: swipe-customer-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-customer-v2-api-openapi.yml
- filename: swipe-document-api-openapi.yml
  format: yaml
  label: Swipe Document API
  slug: swipe-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-document-api-openapi.yml
- filename: swipe-document-v2-api-openapi.yml
  format: yaml
  label: Swipe Document V2 API
  slug: swipe-document-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-document-v2-api-openapi.yml
- filename: swipe-ewaybill-api-openapi.yml
  format: yaml
  label: Swipe Eway Bill API
  slug: swipe-ewaybill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-ewaybill-api-openapi.yml
- filename: swipe-expense-v2-api-openapi.yml
  format: yaml
  label: Swipe Expense V2 API
  slug: swipe-expense-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-expense-v2-api-openapi.yml
- filename: swipe-inventory-v2-api-openapi.yml
  format: yaml
  label: Swipe Inventory V2 API
  slug: swipe-inventory-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-inventory-v2-api-openapi.yml
- filename: swipe-payment-api-openapi.yml
  format: yaml
  label: Swipe Payment API
  slug: swipe-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-payment-api-openapi.yml
- filename: swipe-payment-v2-api-openapi.yml
  format: yaml
  label: Swipe Payment V2 API
  slug: swipe-payment-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-payment-v2-api-openapi.yml
- filename: swipe-product-api-openapi.yml
  format: yaml
  label: Swipe Product API
  slug: swipe-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-product-api-openapi.yml
- filename: swipe-product-v2-api-openapi.yml
  format: yaml
  label: Swipe Product V2 API
  slug: swipe-product-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-product-v2-api-openapi.yml
- filename: swipe-subscriptions-api-openapi.yml
  format: yaml
  label: Swipe Subscriptions API
  slug: swipe-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-subscriptions-api-openapi.yml
- filename: swipe-subscriptions-v2-api-openapi.yml
  format: yaml
  label: Swipe Subscriptions V2 API
  slug: swipe-subscriptions-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-subscriptions-v2-api-openapi.yml
- filename: swipe-utility-api-openapi.yml
  format: yaml
  label: Swipe Utility API
  slug: swipe-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-utility-api-openapi.yml
- filename: swipe-utility-v2-api-openapi.yml
  format: yaml
  label: Swipe Utility V2 API
  slug: swipe-utility-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-utility-v2-api-openapi.yml
- filename: swipe-vendor-v2-api-openapi.yml
  format: yaml
  label: Swipe Vendor V2 API
  slug: swipe-vendor-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-vendor-v2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: getswipe.in
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - atlassian
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Mar  5 07:57:26 2027 GMT
  host: getswipe.in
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Swipe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swipe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Swipe
provider_slug: swipe
slug: swipe-domain-security
source_filename: swipe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getswipe.in\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 07:57:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getswipe.in\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swipe/security/swipe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Billing
- Invoicing
- Inventory
- Point-of-Sale
- GST
- E-Invoicing
- Payments
- Accounting
- Small Business
- India
- MCP
---
