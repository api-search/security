---
api_specs:
- filename: fake-store-api-auth-api-openapi.yml
  format: yaml
  label: Fake Store API Auth API
  slug: fake-store-api-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fake-store-api/openapi/fake-store-api-auth-api-openapi.yml
- filename: fake-store-api-carts-api-openapi.yml
  format: yaml
  label: Fake Store API Carts API
  slug: fake-store-api-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fake-store-api/openapi/fake-store-api-carts-api-openapi.yml
- filename: fake-store-api-products-api-openapi.yml
  format: yaml
  label: Fake Store API Products API
  slug: fake-store-api-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fake-store-api/openapi/fake-store-api-products-api-openapi.yml
- filename: fake-store-api-users-api-openapi.yml
  format: yaml
  label: Fake Store API Users API
  slug: fake-store-api-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fake-store-api/openapi/fake-store-api-users-api-openapi.yml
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
  domain: fakestoreapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 18:32:39 2027 GMT
  host: fakestoreapi.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fake Store API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fake Store API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Fake Store API
provider_slug: fake-store-api
slug: fake-store-api-domain-security
source_filename: fake-store-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fakestoreapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 18:32:39 2027 GMT\n  hsts: null\ndomains:\n- domain: fakestoreapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fake-store-api/security/fake-store-api-domain-security.yml
summary_line: TLSv1.3
tags:
- Customers
- Fake Data
- Order
- Product
- Synthetic Data
---
