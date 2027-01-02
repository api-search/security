---
api_specs:
- filename: xpay-argus-api-openapi.yml
  format: yaml
  label: xPay Argus API
  slug: xpay-argus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-argus-api-openapi.yml
- filename: xpay-balance-api-openapi.yml
  format: yaml
  label: xPay Balance API
  slug: xpay-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-balance-api-openapi.yml
- filename: xpay-customer-api-openapi.yml
  format: yaml
  label: xPay Customer API
  slug: xpay-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-customer-api-openapi.yml
- filename: xpay-link-api-openapi.yml
  format: yaml
  label: xPay Link API
  slug: xpay-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-link-api-openapi.yml
- filename: xpay-payment-method-token-api-openapi.yml
  format: yaml
  label: xPay Payment Method Token API
  slug: xpay-payment-method-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-payment-method-token-api-openapi.yml
- filename: xpay-payments-api-openapi.yml
  format: yaml
  label: xPay Payments API
  slug: xpay-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-payments-api-openapi.yml
- filename: xpay-setup-method-api-openapi.yml
  format: yaml
  label: xPay Setup Method API
  slug: xpay-setup-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-setup-method-api-openapi.yml
- filename: xpay-subscription-api-openapi.yml
  format: yaml
  label: xPay Subscription API
  slug: xpay-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-subscription-api-openapi.yml
- filename: xpay-webhook-api-openapi.yml
  format: yaml
  label: xPay Webhook API
  slug: xpay-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-webhook-api-openapi.yml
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
  domain: xpaycheckout.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 14:21:07 2027 GMT
  host: www.xpaycheckout.com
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
name: xPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xPay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: xPay
provider_slug: xpay
slug: xpay-domain-security
source_filename: xpay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xpaycheckout.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:21:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xpaycheckout.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xpay/security/xpay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Gateway
- International Payments
- Cross-Border Payments
- Subscription
- Payment Links
- PCI DSS
- Fintech
---
