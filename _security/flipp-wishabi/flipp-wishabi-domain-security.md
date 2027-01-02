---
api_specs:
- filename: flipp-wishabi-copyright-api-openapi.yml
  format: yaml
  label: Flipp (Wishabi) Copyright API
  slug: flipp-wishabi-copyright-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipp-wishabi/openapi/flipp-wishabi-copyright-api-openapi.yml
- filename: flipp-wishabi-fsa-api-openapi.yml
  format: yaml
  label: Flipp (Wishabi) Fsa API
  slug: flipp-wishabi-fsa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipp-wishabi/openapi/flipp-wishabi-fsa-api-openapi.yml
- filename: flipp-wishabi-products-api-openapi.yml
  format: yaml
  label: Flipp (Wishabi) Products API
  slug: flipp-wishabi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipp-wishabi/openapi/flipp-wishabi-products-api-openapi.yml
- filename: flipp-wishabi-publications-api-openapi.yml
  format: yaml
  label: Flipp (Wishabi) Publications API
  slug: flipp-wishabi-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipp-wishabi/openapi/flipp-wishabi-publications-api-openapi.yml
- filename: flipp-wishabi-stores-api-openapi.yml
  format: yaml
  label: Flipp (Wishabi) Stores API
  slug: flipp-wishabi-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipp-wishabi/openapi/flipp-wishabi-stores-api-openapi.yml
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
  domain: flipp.com
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Jun  5 08:06:42 2027 GMT
  host: www.flipp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: api.flipp.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Flipp (Wishabi) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flipp (Wishabi), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Flipp (Wishabi)
provider_slug: flipp-wishabi
slug: flipp-wishabi-domain-security
source_filename: flipp-wishabi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flipp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 08:06:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.flipp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: flipp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flipp-wishabi/security/flipp-wishabi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Retail
- Retail Media
- Advertising
- Flyers
- Coupons
- E-Commerce
- Shopping
- Marketing
- Digital Circulars
- Publications
- Merchandising
- Product Data
- Store Locator
---
