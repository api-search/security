---
api_specs:
- filename: melorra-collections-api-openapi.yml
  format: yaml
  label: Melorra Collections API
  slug: melorra-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melorra/openapi/melorra-collections-api-openapi.yml
- filename: melorra-product-api-openapi.yml
  format: yaml
  label: Melorra Product API
  slug: melorra-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melorra/openapi/melorra-product-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: www.melorra.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: melorra.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jun 12 10:21:18 2027 GMT
  host: www.melorra.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 12 10:21:18 2027 GMT
  host: services-catalog.melorra.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Melorra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Melorra, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Melorra
provider_slug: melorra
slug: melorra-domain-security
source_filename: melorra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.melorra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 10:21:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: services-catalog.melorra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 10:21:18 2027 GMT\n  hsts: null\ndomains:\n- domain: melorra.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.melorra.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/melorra/security/melorra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Jewellery
- Retail
- E-Commerce
- Product Catalog
- Direct to Consumer
- Fashion
- India
---
