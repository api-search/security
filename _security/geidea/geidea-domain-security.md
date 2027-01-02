---
api_specs:
- filename: geidea-checkout-api-openapi.yml
  format: yaml
  label: Geidea Checkout API
  slug: geidea-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geidea/openapi/geidea-checkout-api-openapi.yml
- filename: geidea-direct-api-api-openapi.yml
  format: yaml
  label: Geidea Direct API
  slug: geidea-direct-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geidea/openapi/geidea-direct-api-api-openapi.yml
- filename: geidea-tokenization-api-openapi.yml
  format: yaml
  label: Geidea Tokenization API
  slug: geidea-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geidea/openapi/geidea-tokenization-api-openapi.yml
- filename: geidea-transaction-management-api-openapi.yml
  format: yaml
  label: Geidea Transaction Management API
  slug: geidea-transaction-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geidea/openapi/geidea-transaction-management-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geidea.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: www.geidea.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 07:08:56 2027 GMT
  host: docs.geidea.net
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
- cert_expires: May  1 23:59:59 2027 GMT
  host: api.merchant.geidea.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Geidea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geidea, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Geidea
provider_slug: geidea
slug: geidea-domain-security
source_filename: geidea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geidea.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.geidea.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 07:08:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.merchant.geidea.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: geidea.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geidea/security/geidea-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Gateway
- Saudi Arabia
- Egypt
- MENA
- mada
- Cards
- Point-of-Sale
- Checkout
- Fintech
---
