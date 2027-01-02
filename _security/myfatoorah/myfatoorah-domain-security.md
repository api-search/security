---
api_specs:
- filename: myfatoorah-invoicing-api-openapi.yml
  format: yaml
  label: MyFatoorah Invoicing API
  slug: myfatoorah-invoicing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfatoorah/openapi/myfatoorah-invoicing-api-openapi.yml
- filename: myfatoorah-payment-status-api-openapi.yml
  format: yaml
  label: MyFatoorah Payment Status API
  slug: myfatoorah-payment-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfatoorah/openapi/myfatoorah-payment-status-api-openapi.yml
- filename: myfatoorah-payments-api-openapi.yml
  format: yaml
  label: MyFatoorah Payments API
  slug: myfatoorah-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfatoorah/openapi/myfatoorah-payments-api-openapi.yml
- filename: myfatoorah-recurring-api-openapi.yml
  format: yaml
  label: MyFatoorah Recurring API
  slug: myfatoorah-recurring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfatoorah/openapi/myfatoorah-recurring-api-openapi.yml
- filename: myfatoorah-refunds-api-openapi.yml
  format: yaml
  label: MyFatoorah Refunds API
  slug: myfatoorah-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfatoorah/openapi/myfatoorah-refunds-api-openapi.yml
- filename: myfatoorah-sessions-api-openapi.yml
  format: yaml
  label: MyFatoorah Sessions API
  slug: myfatoorah-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfatoorah/openapi/myfatoorah-sessions-api-openapi.yml
- filename: myfatoorah-shipping-api-openapi.yml
  format: yaml
  label: MyFatoorah Shipping API
  slug: myfatoorah-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfatoorah/openapi/myfatoorah-shipping-api-openapi.yml
- filename: myfatoorah-suppliers-api-openapi.yml
  format: yaml
  label: MyFatoorah Suppliers API
  slug: myfatoorah-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfatoorah/openapi/myfatoorah-suppliers-api-openapi.yml
- filename: myfatoorah-webhooks-api-openapi.yml
  format: yaml
  label: MyFatoorah Webhooks API
  slug: myfatoorah-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfatoorah/openapi/myfatoorah-webhooks-api-openapi.yml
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
  domain: myfatoorah.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: myfatoorah.com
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
- cert_expires: Mar  5 10:47:27 2027 GMT
  host: docs.myfatoorah.com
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
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: api.myfatoorah.com
  hsts: true
  hsts_max_age: 31536000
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
name: MyFatoorah Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyFatoorah, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MyFatoorah
provider_slug: myfatoorah
slug: myfatoorah-domain-security
source_filename: myfatoorah-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: myfatoorah.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.myfatoorah.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 10:47:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.myfatoorah.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: myfatoorah.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myfatoorah/security/myfatoorah-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Gateway
- Kuwait
- GCC
- MENA
- KNET
- mada
- Invoices
- Cards
- Fintech
---
