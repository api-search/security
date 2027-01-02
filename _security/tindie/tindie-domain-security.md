---
api_specs:
- filename: tindie-order-api-openapi.yml
  format: yaml
  label: Tindie Order API
  slug: tindie-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tindie/openapi/tindie-order-api-openapi.yml
- filename: tindie-orderitem-api-openapi.yml
  format: yaml
  label: Tindie Orderitem API
  slug: tindie-orderitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tindie/openapi/tindie-orderitem-api-openapi.yml
- filename: tindie-product-api-openapi.yml
  format: yaml
  label: Tindie Product API
  slug: tindie-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tindie/openapi/tindie-product-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tindie.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 20:49:01 2027 GMT
  host: www.tindie.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tindie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tindie, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tindie
provider_slug: tindie
slug: tindie-domain-security
source_filename: tindie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tindie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 20:49:01 2027 GMT\n  hsts: null\ndomains:\n- domain: tindie.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tindie/security/tindie-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Marketplace
- Hardware
- Electronics
- Maker
- E-Commerce
- Open Source Hardware
- Order
---
