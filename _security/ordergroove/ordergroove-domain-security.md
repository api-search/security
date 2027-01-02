---
api_specs:
- filename: ordergroove-customers-api-openapi.yml
  format: yaml
  label: Ordergroove Customers API
  slug: ordergroove-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordergroove/openapi/ordergroove-customers-api-openapi.yml
- filename: ordergroove-items-api-openapi.yml
  format: yaml
  label: Ordergroove Items API
  slug: ordergroove-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordergroove/openapi/ordergroove-items-api-openapi.yml
- filename: ordergroove-offers-api-openapi.yml
  format: yaml
  label: Ordergroove Offers API
  slug: ordergroove-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordergroove/openapi/ordergroove-offers-api-openapi.yml
- filename: ordergroove-orders-api-openapi.yml
  format: yaml
  label: Ordergroove Orders API
  slug: ordergroove-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordergroove/openapi/ordergroove-orders-api-openapi.yml
- filename: ordergroove-products-api-openapi.yml
  format: yaml
  label: Ordergroove Products API
  slug: ordergroove-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordergroove/openapi/ordergroove-products-api-openapi.yml
- filename: ordergroove-subscriptions-api-openapi.yml
  format: yaml
  label: Ordergroove Subscriptions API
  slug: ordergroove-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordergroove/openapi/ordergroove-subscriptions-api-openapi.yml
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
  domain: ordergroove.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 18 12:29:37 2027 GMT
  host: www.ordergroove.com
  hsts: false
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
- cert_expires: Mar  9 13:22:17 2027 GMT
  host: restapi.ordergroove.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 04:02:31 2027 GMT
  host: developer.ordergroove.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ordergroove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ordergroove, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ordergroove
provider_slug: ordergroove
slug: ordergroove-domain-security
source_filename: ordergroove-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ordergroove.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 12:29:37 2027 GMT\n  hsts: false\n- host: restapi.ordergroove.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:22:17 2027 GMT\n  hsts: null\n- host: developer.ordergroove.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 04:02:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ordergroove.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - google\n  - microsoft\n\
  \  - openai\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ordergroove/security/ordergroove-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Subscription
- Recurring Commerce
- Relationship Commerce
- E-Commerce
- Autoship
- Direct to Consumer
- Retail
- Subscription Management
---
