---
api_specs:
- filename: perly-io-buyer-portal-api-openapi.yml
  format: yaml
  label: Perly Buyer portal API
  slug: perly-io-buyer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-buyer-portal-api-openapi.yml
- filename: perly-io-checkout-sessions-api-openapi.yml
  format: yaml
  label: Perly Checkout sessions API
  slug: perly-io-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-checkout-sessions-api-openapi.yml
- filename: perly-io-coupons-api-openapi.yml
  format: yaml
  label: Perly Coupons API
  slug: perly-io-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-coupons-api-openapi.yml
- filename: perly-io-credits-api-openapi.yml
  format: yaml
  label: Perly Credits API
  slug: perly-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-credits-api-openapi.yml
- filename: perly-io-customers-api-openapi.yml
  format: yaml
  label: Perly Customers API
  slug: perly-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-customers-api-openapi.yml
- filename: perly-io-entitlements-api-openapi.yml
  format: yaml
  label: Perly Entitlements API
  slug: perly-io-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-entitlements-api-openapi.yml
- filename: perly-io-events-api-openapi.yml
  format: yaml
  label: Perly Events API
  slug: perly-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-events-api-openapi.yml
- filename: perly-io-invoices-api-openapi.yml
  format: yaml
  label: Perly Invoices API
  slug: perly-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-invoices-api-openapi.yml
- filename: perly-io-license-keys-api-openapi.yml
  format: yaml
  label: Perly License keys API
  slug: perly-io-license-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-license-keys-api-openapi.yml
- filename: perly-io-payment-links-api-openapi.yml
  format: yaml
  label: Perly Payment links API
  slug: perly-io-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-payment-links-api-openapi.yml
- filename: perly-io-payments-api-openapi.yml
  format: yaml
  label: Perly Payments API
  slug: perly-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-payments-api-openapi.yml
- filename: perly-io-prices-api-openapi.yml
  format: yaml
  label: Perly Prices API
  slug: perly-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-prices-api-openapi.yml
- filename: perly-io-products-api-openapi.yml
  format: yaml
  label: Perly Products API
  slug: perly-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-products-api-openapi.yml
- filename: perly-io-receipts-api-openapi.yml
  format: yaml
  label: Perly Receipts API
  slug: perly-io-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-receipts-api-openapi.yml
- filename: perly-io-refunds-api-openapi.yml
  format: yaml
  label: Perly Refunds API
  slug: perly-io-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-refunds-api-openapi.yml
- filename: perly-io-subscriptions-api-openapi.yml
  format: yaml
  label: Perly Subscriptions API
  slug: perly-io-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-subscriptions-api-openapi.yml
- filename: perly-io-test-mode-api-openapi.yml
  format: yaml
  label: Perly Test mode API
  slug: perly-io-test-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-test-mode-api-openapi.yml
- filename: perly-io-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Perly Webhook endpoints API
  slug: perly-io-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-webhook-endpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: perly.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 24 18:10:56 2027 GMT
  host: perly.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Perly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Perly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Perly
provider_slug: perly-io
slug: perly-io-domain-security
source_filename: perly-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 18:10:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: perly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perly-io/security/perly-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Cryptocurrency
- Bitcoin
- Stablecoins
- Crypto Payments
- Payment Gateway
- Webhook
- MCP
- AI Agents
- Subscription
---
