---
api_specs:
- filename: plug-3ds2-malga-api-openapi.yml
  format: yaml
  label: Malga 3DS2 Malga API
  slug: plug-3ds2-malga-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-3ds2-malga-api-openapi.yml
- filename: plug-cards-api-openapi.yml
  format: yaml
  label: Malga Cards API
  slug: plug-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-cards-api-openapi.yml
- filename: plug-charges-api-openapi.yml
  format: yaml
  label: Malga Charges API
  slug: plug-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-charges-api-openapi.yml
- filename: plug-client-token-api-openapi.yml
  format: yaml
  label: Malga Client-token API
  slug: plug-client-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-client-token-api-openapi.yml
- filename: plug-customers-api-openapi.yml
  format: yaml
  label: Malga Customers API
  slug: plug-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-customers-api-openapi.yml
- filename: plug-flows-api-openapi.yml
  format: yaml
  label: Malga Flows API
  slug: plug-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-flows-api-openapi.yml
- filename: plug-merchants-api-openapi.yml
  format: yaml
  label: Malga Merchants API
  slug: plug-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-merchants-api-openapi.yml
- filename: plug-payouts-api-openapi.yml
  format: yaml
  label: Malga Payouts API
  slug: plug-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-payouts-api-openapi.yml
- filename: plug-prepayment-api-openapi.yml
  format: yaml
  label: Malga Prepayment API
  slug: plug-prepayment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-prepayment-api-openapi.yml
- filename: plug-providers-api-openapi.yml
  format: yaml
  label: Malga Providers API
  slug: plug-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-providers-api-openapi.yml
- filename: plug-seller-documents-api-openapi.yml
  format: yaml
  label: Malga Seller Documents API
  slug: plug-seller-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-seller-documents-api-openapi.yml
- filename: plug-sellers-api-openapi.yml
  format: yaml
  label: Malga Sellers API
  slug: plug-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-sellers-api-openapi.yml
- filename: plug-sessions-api-openapi.yml
  format: yaml
  label: Malga Sessions API
  slug: plug-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-sessions-api-openapi.yml
- filename: plug-settings-api-openapi.yml
  format: yaml
  label: Malga Settings API
  slug: plug-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-settings-api-openapi.yml
- filename: plug-subscriptions-api-openapi.yml
  format: yaml
  label: Malga Subscriptions API
  slug: plug-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-subscriptions-api-openapi.yml
- filename: plug-tokens-api-openapi.yml
  format: yaml
  label: Malga Tokens API
  slug: plug-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-tokens-api-openapi.yml
- filename: plug-vendors-api-openapi.yml
  format: yaml
  label: Malga Vendors API
  slug: plug-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-vendors-api-openapi.yml
- filename: plug-webhooks-api-openapi.yml
  format: yaml
  label: Malga Webhooks API
  slug: plug-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plug/openapi/plug-webhooks-api-openapi.yml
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
  domain: malga.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 24 15:03:19 2027 GMT
  host: malga.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 17:36:24 2027 GMT
  host: docs.malga.io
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
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: api.malga.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Malga Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Malga, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Malga
provider_slug: plug
slug: plug-domain-security
source_filename: plug-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: malga.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 15:03:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.malga.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:36:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.malga.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: malga.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plug/security/plug-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Payment Orchestration
- Payment Gateway
- Fintech
- Pix
- Tokenization
- Subscription
- Brazil
---
