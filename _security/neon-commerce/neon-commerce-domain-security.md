---
api_specs:
- filename: neon-commerce-account-api-openapi.yml
  format: yaml
  label: Neon Commerce Account API
  slug: neon-commerce-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-account-api-openapi.yml
- filename: neon-commerce-assets-api-openapi.yml
  format: yaml
  label: Neon Commerce Assets API
  slug: neon-commerce-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-assets-api-openapi.yml
- filename: neon-commerce-auth-api-openapi.yml
  format: yaml
  label: Neon Commerce Auth API
  slug: neon-commerce-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-auth-api-openapi.yml
- filename: neon-commerce-checkout-api-openapi.yml
  format: yaml
  label: Neon Commerce Checkout API
  slug: neon-commerce-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-checkout-api-openapi.yml
- filename: neon-commerce-client-api-openapi.yml
  format: yaml
  label: Neon Commerce Client API
  slug: neon-commerce-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-client-api-openapi.yml
- filename: neon-commerce-payouts-api-openapi.yml
  format: yaml
  label: Neon Commerce Payouts API
  slug: neon-commerce-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-payouts-api-openapi.yml
- filename: neon-commerce-prices-api-openapi.yml
  format: yaml
  label: Neon Commerce Prices API
  slug: neon-commerce-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-prices-api-openapi.yml
- filename: neon-commerce-pricing-sheet-api-openapi.yml
  format: yaml
  label: Neon Commerce Pricing Sheet API
  slug: neon-commerce-pricing-sheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-pricing-sheet-api-openapi.yml
- filename: neon-commerce-purchases-api-openapi.yml
  format: yaml
  label: Neon Commerce Purchases API
  slug: neon-commerce-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-purchases-api-openapi.yml
- filename: neon-commerce-reports-api-openapi.yml
  format: yaml
  label: Neon Commerce Reports API
  slug: neon-commerce-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-reports-api-openapi.yml
- filename: neon-commerce-status-api-openapi.yml
  format: yaml
  label: Neon Commerce Status API
  slug: neon-commerce-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-status-api-openapi.yml
- filename: neon-commerce-storefront-api-openapi.yml
  format: yaml
  label: Neon Commerce Storefront API
  slug: neon-commerce-storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-storefront-api-openapi.yml
- filename: neon-commerce-subscriptions-api-openapi.yml
  format: yaml
  label: Neon Commerce Subscriptions API
  slug: neon-commerce-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neon-commerce/openapi/neon-commerce-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: neonpay.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - slack
  - twilio
hosts:
- cert_expires: Feb  1 23:41:31 2027 GMT
  host: www.neonpay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 05:29:32 2027 GMT
  host: docs.neonpay.com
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
- cert_expires: May 30 00:19:17 2027 GMT
  host: api.neonpay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Neon Commerce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neon Commerce, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Neon Commerce
provider_slug: neon-commerce
slug: neon-commerce-domain-security
source_filename: neon-commerce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.neonpay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:41:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.neonpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:29:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.neonpay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 00:19:17 2027 GMT\n  hsts: null\ndomains:\n- domain: neonpay.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - slack\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neon-commerce/security/neon-commerce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Commerce
- Payments
- Gaming
- Checkout
- Storefront
- Direct to Consumer
- Subscription
- Merchant of Record
- Game Monetization
- Company
---
