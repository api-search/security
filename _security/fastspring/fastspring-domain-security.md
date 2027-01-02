---
api_specs:
- filename: fastspring-accounts-api-openapi.yml
  format: yaml
  label: FastSpring Accounts API
  slug: fastspring-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-accounts-api-openapi.yml
- filename: fastspring-coupons-api-openapi.yml
  format: yaml
  label: FastSpring Coupons API
  slug: fastspring-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-coupons-api-openapi.yml
- filename: fastspring-data-api-openapi.yml
  format: yaml
  label: FastSpring Data API
  slug: fastspring-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-data-api-openapi.yml
- filename: fastspring-events-api-openapi.yml
  format: yaml
  label: FastSpring Events API
  slug: fastspring-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-events-api-openapi.yml
- filename: fastspring-invoices-api-openapi.yml
  format: yaml
  label: FastSpring Invoices API
  slug: fastspring-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-invoices-api-openapi.yml
- filename: fastspring-orders-api-openapi.yml
  format: yaml
  label: FastSpring Orders API
  slug: fastspring-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-orders-api-openapi.yml
- filename: fastspring-products-api-openapi.yml
  format: yaml
  label: FastSpring Products API
  slug: fastspring-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-products-api-openapi.yml
- filename: fastspring-quotes-api-openapi.yml
  format: yaml
  label: FastSpring Quotes API
  slug: fastspring-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-quotes-api-openapi.yml
- filename: fastspring-returns-api-openapi.yml
  format: yaml
  label: FastSpring Returns API
  slug: fastspring-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-returns-api-openapi.yml
- filename: fastspring-sessions-api-openapi.yml
  format: yaml
  label: FastSpring Sessions API
  slug: fastspring-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-sessions-api-openapi.yml
- filename: fastspring-subscriptions-api-openapi.yml
  format: yaml
  label: FastSpring Subscriptions API
  slug: fastspring-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-subscriptions-api-openapi.yml
- filename: fastspring-webhooks-api-openapi.yml
  format: yaml
  label: FastSpring Webhooks API
  slug: fastspring-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastspring/openapi/fastspring-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fastspring.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 13 22:33:14 2027 GMT
  host: fastspring.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 10:47:31 2027 GMT
  host: developer.fastspring.com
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
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: api.fastspring.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FastSpring Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FastSpring, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FastSpring
provider_slug: fastspring
slug: fastspring-domain-security
source_filename: fastspring-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fastspring.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:33:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.fastspring.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 10:47:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fastspring.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fastspring.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastspring/security/fastspring-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Merchant of Record
- Subscription Billing
- Payments
- SaaS Billing
- Checkout
- Tax Compliance
---
