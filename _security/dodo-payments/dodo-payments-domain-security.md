---
api_specs:
- filename: dodo-payments-checkout-sessions-api-openapi.yml
  format: yaml
  label: Dodo Payments Checkout Sessions API
  slug: dodo-payments-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-checkout-sessions-api-openapi.yml
- filename: dodo-payments-customers-api-openapi.yml
  format: yaml
  label: Dodo Payments Customers API
  slug: dodo-payments-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-customers-api-openapi.yml
- filename: dodo-payments-discounts-api-openapi.yml
  format: yaml
  label: Dodo Payments Discounts API
  slug: dodo-payments-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-discounts-api-openapi.yml
- filename: dodo-payments-disputes-api-openapi.yml
  format: yaml
  label: Dodo Payments Disputes API
  slug: dodo-payments-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-disputes-api-openapi.yml
- filename: dodo-payments-license-keys-api-openapi.yml
  format: yaml
  label: Dodo Payments License Keys API
  slug: dodo-payments-license-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-license-keys-api-openapi.yml
- filename: dodo-payments-licenses-api-openapi.yml
  format: yaml
  label: Dodo Payments Licenses API
  slug: dodo-payments-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-licenses-api-openapi.yml
- filename: dodo-payments-payments-api-openapi.yml
  format: yaml
  label: Dodo Payments API
  slug: dodo-payments-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-payments-api-openapi.yml
- filename: dodo-payments-payouts-api-openapi.yml
  format: yaml
  label: Dodo Payments Payouts API
  slug: dodo-payments-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-payouts-api-openapi.yml
- filename: dodo-payments-products-api-openapi.yml
  format: yaml
  label: Dodo Payments Products API
  slug: dodo-payments-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-products-api-openapi.yml
- filename: dodo-payments-refunds-api-openapi.yml
  format: yaml
  label: Dodo Payments Refunds API
  slug: dodo-payments-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-refunds-api-openapi.yml
- filename: dodo-payments-subscriptions-api-openapi.yml
  format: yaml
  label: Dodo Payments Subscriptions API
  slug: dodo-payments-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-subscriptions-api-openapi.yml
- filename: dodo-payments-webhooks-api-openapi.yml
  format: yaml
  label: Dodo Payments Webhooks API
  slug: dodo-payments-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodo-payments/openapi/dodo-payments-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dodopayments.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - openai
  - stripe
hosts:
- cert_expires: Mar 16 04:00:09 2027 GMT
  host: dodopayments.com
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
- cert_expires: Jan 28 12:41:26 2027 GMT
  host: docs.dodopayments.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 02:26:05 2027 GMT
  host: live.dodopayments.com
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
name: Dodo Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dodo Payments, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dodo Payments
provider_slug: dodo-payments
slug: dodo-payments-domain-security
source_filename: dodo-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dodopayments.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 04:00:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.dodopayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:41:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: live.dodopayments.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 02:26:05 2027 GMT\n  hsts: null\ndomains:\n- domain: dodopayments.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue\
  \ \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dodo-payments/security/dodo-payments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Merchant of Record
- Subscription
- Billing
- Global Commerce
---
