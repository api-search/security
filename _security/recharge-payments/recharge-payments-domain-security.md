---
api_specs:
- filename: recharge-payments-addresses-api-openapi.yml
  format: yaml
  label: Recharge Addresses API
  slug: recharge-payments-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recharge-payments/openapi/recharge-payments-addresses-api-openapi.yml
- filename: recharge-payments-charges-api-openapi.yml
  format: yaml
  label: Recharge Charges API
  slug: recharge-payments-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recharge-payments/openapi/recharge-payments-charges-api-openapi.yml
- filename: recharge-payments-customers-api-openapi.yml
  format: yaml
  label: Recharge Customers API
  slug: recharge-payments-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recharge-payments/openapi/recharge-payments-customers-api-openapi.yml
- filename: recharge-payments-discounts-api-openapi.yml
  format: yaml
  label: Recharge Discounts API
  slug: recharge-payments-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recharge-payments/openapi/recharge-payments-discounts-api-openapi.yml
- filename: recharge-payments-onetimes-api-openapi.yml
  format: yaml
  label: Recharge Onetimes API
  slug: recharge-payments-onetimes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recharge-payments/openapi/recharge-payments-onetimes-api-openapi.yml
- filename: recharge-payments-orders-api-openapi.yml
  format: yaml
  label: Recharge Orders API
  slug: recharge-payments-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recharge-payments/openapi/recharge-payments-orders-api-openapi.yml
- filename: recharge-payments-payment-methods-api-openapi.yml
  format: yaml
  label: Recharge Payment Methods API
  slug: recharge-payments-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recharge-payments/openapi/recharge-payments-payment-methods-api-openapi.yml
- filename: recharge-payments-products-api-openapi.yml
  format: yaml
  label: Recharge Products API
  slug: recharge-payments-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recharge-payments/openapi/recharge-payments-products-api-openapi.yml
- filename: recharge-payments-subscriptions-api-openapi.yml
  format: yaml
  label: Recharge Subscriptions API
  slug: recharge-payments-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recharge-payments/openapi/recharge-payments-subscriptions-api-openapi.yml
- filename: recharge-payments-webhooks-api-openapi.yml
  format: yaml
  label: Recharge Webhooks API
  slug: recharge-payments-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recharge-payments/openapi/recharge-payments-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getrecharge.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rechargepayments.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 12 17:14:02 2027 GMT
  host: getrecharge.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 20:30:03 2027 GMT
  host: developer.rechargepayments.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 09:49:18 2027 GMT
  host: api.rechargeapps.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Recharge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recharge, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Recharge
provider_slug: recharge-payments
slug: recharge-payments-domain-security
source_filename: recharge-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getrecharge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 17:14:02 2027 GMT\n  hsts: false\n- host: developer.rechargepayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:30:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.rechargeapps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:49:18 2027 GMT\n  hsts: null\ndomains:\n- domain: getrecharge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rechargepayments.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recharge-payments/security/recharge-payments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Subscription
- Recurring Billing
- E-Commerce
- Payments
- Shopify
- Retention
---
