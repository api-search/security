---
api_specs:
- filename: moyasar-invoices-api-openapi.yml
  format: yaml
  label: Moyasar Invoices API
  slug: moyasar-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moyasar/openapi/moyasar-invoices-api-openapi.yml
- filename: moyasar-payments-api-openapi.yml
  format: yaml
  label: Moyasar Payments API
  slug: moyasar-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moyasar/openapi/moyasar-payments-api-openapi.yml
- filename: moyasar-payouts-api-openapi.yml
  format: yaml
  label: Moyasar Payouts API
  slug: moyasar-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moyasar/openapi/moyasar-payouts-api-openapi.yml
- filename: moyasar-tokens-api-openapi.yml
  format: yaml
  label: Moyasar Tokens API
  slug: moyasar-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moyasar/openapi/moyasar-tokens-api-openapi.yml
- filename: moyasar-webhooks-api-openapi.yml
  format: yaml
  label: Moyasar Webhooks API
  slug: moyasar-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moyasar/openapi/moyasar-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: moyasar.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jun  3 11:06:58 2027 GMT
  host: moyasar.com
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
- cert_expires: Mar  1 20:20:14 2027 GMT
  host: docs.moyasar.com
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
- cert_expires: Jun  3 11:06:58 2027 GMT
  host: api.moyasar.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Moyasar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moyasar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Moyasar
provider_slug: moyasar
slug: moyasar-domain-security
source_filename: moyasar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moyasar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 11:06:58 2027 GMT\n  hsts: false\n- host: docs.moyasar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 20:20:14 2027 GMT\n  hsts: false\n- host: api.moyasar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 11:06:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: moyasar.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n\
  \  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moyasar/security/moyasar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Payment Gateway
- Saudi Arabia
- MENA
- mada
- Cards
- Apple Pay
- STC Pay
- Invoices
- Fintech
---
