---
api_specs:
- filename: bitpal-io-checkout-sessions-api-openapi.yml
  format: yaml
  label: BitPal Checkout sessions API
  slug: bitpal-io-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-checkout-sessions-api-openapi.yml
- filename: bitpal-io-customers-api-openapi.yml
  format: yaml
  label: BitPal Customers API
  slug: bitpal-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-customers-api-openapi.yml
- filename: bitpal-io-events-api-openapi.yml
  format: yaml
  label: BitPal Events API
  slug: bitpal-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-events-api-openapi.yml
- filename: bitpal-io-payment-links-api-openapi.yml
  format: yaml
  label: BitPal Payment links API
  slug: bitpal-io-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-payment-links-api-openapi.yml
- filename: bitpal-io-products-prices-api-openapi.yml
  format: yaml
  label: BitPal Products & prices API
  slug: bitpal-io-products-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-products-prices-api-openapi.yml
- filename: bitpal-io-reports-api-openapi.yml
  format: yaml
  label: BitPal Reports API
  slug: bitpal-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-reports-api-openapi.yml
- filename: bitpal-io-sandbox-api-openapi.yml
  format: yaml
  label: BitPal Sandbox API
  slug: bitpal-io-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-sandbox-api-openapi.yml
- filename: bitpal-io-webhook-endpoints-api-openapi.yml
  format: yaml
  label: BitPal Webhook endpoints API
  slug: bitpal-io-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-webhook-endpoints-api-openapi.yml
- filename: bitpal-io-webhook-events-api-openapi.yml
  format: yaml
  label: BitPal Webhook events API
  slug: bitpal-io-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-webhook-events-api-openapi.yml
- filename: bitpal-io-x402-api-openapi.yml
  format: yaml
  label: BitPal X402 API
  slug: bitpal-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bitpal.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: bitpal.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BitPal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BitPal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: BitPal
provider_slug: bitpal-io
slug: bitpal-io-domain-security
source_filename: bitpal-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitpal.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bitpal.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitpal-io/security/bitpal-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Cryptocurrency
- Stablecoins
- Checkout
- x402
- Webhook
- MCP
---
