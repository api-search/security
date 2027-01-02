---
api_specs:
- filename: shopgo-authentication-api-openapi.yml
  format: yaml
  label: ShopGo Authentication API
  slug: shopgo-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopgo/openapi/shopgo-authentication-api-openapi.yml
- filename: shopgo-orders-api-openapi.yml
  format: yaml
  label: ShopGo Orders API
  slug: shopgo-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopgo/openapi/shopgo-orders-api-openapi.yml
- filename: shopgo-store-api-openapi.yml
  format: yaml
  label: ShopGo Store API
  slug: shopgo-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopgo/openapi/shopgo-store-api-openapi.yml
- filename: shopgo-tenants-api-openapi.yml
  format: yaml
  label: ShopGo Tenants API
  slug: shopgo-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopgo/openapi/shopgo-tenants-api-openapi.yml
- filename: shopgo-users-api-openapi.yml
  format: yaml
  label: ShopGo Users API
  slug: shopgo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopgo/openapi/shopgo-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shopgo.me
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 08:51:15 2027 GMT
  host: shopgo.me
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 07:34:20 2027 GMT
  host: docs.shopgo.me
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
- cert_expires: Feb 16 12:52:47 2027 GMT
  host: api.shopgo.me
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
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ShopGo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShopGo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ShopGo
provider_slug: shopgo
slug: shopgo-domain-security
source_filename: shopgo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shopgo.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:51:15 2027 GMT\n  hsts: null\n- host: docs.shopgo.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 07:34:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.shopgo.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 16 12:52:47 2027 GMT\n  hsts: false\ndomains:\n- domain: shopgo.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shopgo/security/shopgo-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- E-Commerce
- Online Store
- Payments
- Shipping
- Software-as-a-Service
- MENA
- Order
---
