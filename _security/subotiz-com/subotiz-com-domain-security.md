---
api_specs:
- filename: subotiz-com-checkout-session-api-openapi.yml
  format: yaml
  label: subotiz-com Checkout Session API
  slug: subotiz-com-checkout-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-checkout-session-api-openapi.yml
- filename: subotiz-com-customer-api-openapi.yml
  format: yaml
  label: subotiz-com Customer API
  slug: subotiz-com-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-customer-api-openapi.yml
- filename: subotiz-com-customer-portal-api-openapi.yml
  format: yaml
  label: subotiz-com Customer Portal API
  slug: subotiz-com-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-customer-portal-api-openapi.yml
- filename: subotiz-com-default-api-openapi.yml
  format: yaml
  label: subotiz-com 争议 API
  slug: subotiz-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-default-api-openapi.yml
- filename: subotiz-com-discount-api-openapi.yml
  format: yaml
  label: subotiz-com Discount API
  slug: subotiz-com-discount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-discount-api-openapi.yml
- filename: subotiz-com-invoice-api-openapi.yml
  format: yaml
  label: subotiz-com Invoice API
  slug: subotiz-com-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-invoice-api-openapi.yml
- filename: subotiz-com-payment-api-openapi.yml
  format: yaml
  label: subotiz-com Payment API
  slug: subotiz-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-payment-api-openapi.yml
- filename: subotiz-com-price-api-openapi.yml
  format: yaml
  label: subotiz-com Price API
  slug: subotiz-com-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-price-api-openapi.yml
- filename: subotiz-com-product-api-openapi.yml
  format: yaml
  label: subotiz-com Product API
  slug: subotiz-com-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-product-api-openapi.yml
- filename: subotiz-com-refund-api-openapi.yml
  format: yaml
  label: subotiz-com Refund API
  slug: subotiz-com-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-refund-api-openapi.yml
- filename: subotiz-com-subscription-api-openapi.yml
  format: yaml
  label: subotiz-com Subscription API
  slug: subotiz-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-subscription-api-openapi.yml
- filename: subotiz-com-trade-api-openapi.yml
  format: yaml
  label: subotiz-com Trade API
  slug: subotiz-com-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-trade-api-openapi.yml
- filename: subotiz-com-webhook-api-openapi.yml
  format: yaml
  label: subotiz-com Webhook API
  slug: subotiz-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-webhook-api-openapi.yml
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
  domain: subotiz.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 14:50:55 2027 GMT
  host: subotiz.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 06:55:07 2027 GMT
  host: docs.subotiz.com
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
- cert_expires: Feb 26 12:44:50 2027 GMT
  host: api.subotiz.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: subotiz-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for subotiz-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: subotiz-com
provider_slug: subotiz-com
slug: subotiz-com-domain-security
source_filename: subotiz-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: subotiz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:50:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.subotiz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:55:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.subotiz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:44:50 2027 GMT\n  hsts: null\ndomains:\n- domain: subotiz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/subotiz-com/security/subotiz-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Artificial Intelligence
- Billing
- Software-as-a-Service
- Fintech
- Company
---
