---
api_specs:
- filename: receivify-io-api-keys-api-openapi.yml
  format: yaml
  label: Receivify API keys API
  slug: receivify-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-api-keys-api-openapi.yml
- filename: receivify-io-catalogue-api-openapi.yml
  format: yaml
  label: Receivify Catalogue API
  slug: receivify-io-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-catalogue-api-openapi.yml
- filename: receivify-io-forwarding-api-openapi.yml
  format: yaml
  label: Receivify Forwarding API
  slug: receivify-io-forwarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-forwarding-api-openapi.yml
- filename: receivify-io-invoices-api-openapi.yml
  format: yaml
  label: Receivify Invoices API
  slug: receivify-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-invoices-api-openapi.yml
- filename: receivify-io-payment-links-api-openapi.yml
  format: yaml
  label: Receivify Payment links API
  slug: receivify-io-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-payment-links-api-openapi.yml
- filename: receivify-io-payouts-api-openapi.yml
  format: yaml
  label: Receivify Payouts API
  slug: receivify-io-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-payouts-api-openapi.yml
- filename: receivify-io-public-api-openapi.yml
  format: yaml
  label: Receivify Public API
  slug: receivify-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-public-api-openapi.yml
- filename: receivify-io-recurring-api-openapi.yml
  format: yaml
  label: Receivify Recurring API
  slug: receivify-io-recurring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-recurring-api-openapi.yml
- filename: receivify-io-security-api-openapi.yml
  format: yaml
  label: Receivify Security API
  slug: receivify-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-security-api-openapi.yml
- filename: receivify-io-settings-api-openapi.yml
  format: yaml
  label: Receivify Settings API
  slug: receivify-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-settings-api-openapi.yml
- filename: receivify-io-storefront-api-openapi.yml
  format: yaml
  label: Receivify Storefront API
  slug: receivify-io-storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-storefront-api-openapi.yml
- filename: receivify-io-system-api-openapi.yml
  format: yaml
  label: Receivify System API
  slug: receivify-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-system-api-openapi.yml
- filename: receivify-io-telegram-api-openapi.yml
  format: yaml
  label: Receivify Telegram API
  slug: receivify-io-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-telegram-api-openapi.yml
- filename: receivify-io-tickers-api-openapi.yml
  format: yaml
  label: Receivify Tickers API
  slug: receivify-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-tickers-api-openapi.yml
- filename: receivify-io-two-factor-api-openapi.yml
  format: yaml
  label: Receivify Two Factor API
  slug: receivify-io-two-factor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-two-factor-api-openapi.yml
- filename: receivify-io-webhooks-api-openapi.yml
  format: yaml
  label: Receivify Webhooks API
  slug: receivify-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: receivify.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 19:28:05 2027 GMT
  host: receivify.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Receivify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Receivify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Receivify
provider_slug: receivify-io
slug: receivify-io-domain-security
source_filename: receivify-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: receivify.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:28:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: receivify.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/receivify-io/security/receivify-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Crypto
- API
- Non‑custodial
- E‑commerce
- Developers
---
