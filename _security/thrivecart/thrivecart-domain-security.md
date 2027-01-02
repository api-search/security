---
api_specs:
- filename: thrivecart-account-api-openapi.yml
  format: yaml
  label: ThriveCart Account API
  slug: thrivecart-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-account-api-openapi.yml
- filename: thrivecart-affiliates-api-openapi.yml
  format: yaml
  label: ThriveCart Affiliates API
  slug: thrivecart-affiliates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-affiliates-api-openapi.yml
- filename: thrivecart-bumps-api-openapi.yml
  format: yaml
  label: ThriveCart Bumps API
  slug: thrivecart-bumps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-bumps-api-openapi.yml
- filename: thrivecart-customers-api-openapi.yml
  format: yaml
  label: ThriveCart Customers API
  slug: thrivecart-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-customers-api-openapi.yml
- filename: thrivecart-downsells-api-openapi.yml
  format: yaml
  label: ThriveCart Downsells API
  slug: thrivecart-downsells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-downsells-api-openapi.yml
- filename: thrivecart-event-subscriptions-api-openapi.yml
  format: yaml
  label: ThriveCart Event subscriptions API
  slug: thrivecart-event-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-event-subscriptions-api-openapi.yml
- filename: thrivecart-learn-api-openapi.yml
  format: yaml
  label: ThriveCart Learn API
  slug: thrivecart-learn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-learn-api-openapi.yml
- filename: thrivecart-products-api-openapi.yml
  format: yaml
  label: ThriveCart Products API
  slug: thrivecart-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-products-api-openapi.yml
- filename: thrivecart-subscriptions-api-openapi.yml
  format: yaml
  label: ThriveCart Subscriptions API
  slug: thrivecart-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-subscriptions-api-openapi.yml
- filename: thrivecart-transactions-api-openapi.yml
  format: yaml
  label: ThriveCart Transactions API
  slug: thrivecart-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-transactions-api-openapi.yml
- filename: thrivecart-upsells-api-openapi.yml
  format: yaml
  label: ThriveCart Upsells API
  slug: thrivecart-upsells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivecart/openapi/thrivecart-upsells-api-openapi.yml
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
  domain: thrivecart.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - openai
  - postman
hosts:
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: thrivecart.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: developers.thrivecart.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ThriveCart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ThriveCart, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ThriveCart
provider_slug: thrivecart
slug: thrivecart-domain-security
source_filename: thrivecart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thrivecart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.thrivecart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thrivecart.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thrivecart/security/thrivecart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Checkout
- Shopping Cart
- Payments
- E-Commerce
- Subscription
- Affiliate Marketing
- LMS
- Creator Economy
- Webhook
---
