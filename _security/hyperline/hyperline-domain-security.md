---
api_specs:
- filename: hyperline-billable-events-api-openapi.yml
  format: yaml
  label: Hyperline Billable Events API
  slug: hyperline-billable-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperline/openapi/hyperline-billable-events-api-openapi.yml
- filename: hyperline-customers-api-openapi.yml
  format: yaml
  label: Hyperline Customers API
  slug: hyperline-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperline/openapi/hyperline-customers-api-openapi.yml
- filename: hyperline-invoices-api-openapi.yml
  format: yaml
  label: Hyperline Invoices API
  slug: hyperline-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperline/openapi/hyperline-invoices-api-openapi.yml
- filename: hyperline-payments-api-openapi.yml
  format: yaml
  label: Hyperline Payments API
  slug: hyperline-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperline/openapi/hyperline-payments-api-openapi.yml
- filename: hyperline-products-api-openapi.yml
  format: yaml
  label: Hyperline Products API
  slug: hyperline-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperline/openapi/hyperline-products-api-openapi.yml
- filename: hyperline-subscriptions-api-openapi.yml
  format: yaml
  label: Hyperline Subscriptions API
  slug: hyperline-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperline/openapi/hyperline-subscriptions-api-openapi.yml
- filename: hyperline-webhooks-api-openapi.yml
  format: yaml
  label: Hyperline Webhooks API
  slug: hyperline-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperline/openapi/hyperline-webhooks-api-openapi.yml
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
  domain: hyperline.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - openai
  - slack
hosts:
- cert_expires: Feb  3 11:11:45 2027 GMT
  host: www.hyperline.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 20:18:45 2027 GMT
  host: docs.hyperline.co
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 10 09:47:41 2027 GMT
  host: api.hyperline.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hyperline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hyperline, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hyperline
provider_slug: hyperline
slug: hyperline-domain-security
source_filename: hyperline-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hyperline.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:11:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.hyperline.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:18:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hyperline.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:47:41 2027 GMT\n  hsts: null\ndomains:\n- domain: hyperline.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperline/security/hyperline-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Billing
- Subscription
- Usage-Based
- Metering
- Payments
- Invoicing
- FinOps
---
