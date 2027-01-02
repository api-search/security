---
api_specs:
- filename: prisjakten-no-grocery-api-openapi.yml
  format: yaml
  label: Prisjakten Grocery API
  slug: prisjakten-no-grocery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisjakten-no/openapi/prisjakten-no-grocery-api-openapi.yml
- filename: prisjakten-no-products-api-openapi.yml
  format: yaml
  label: Prisjakten Products API
  slug: prisjakten-no-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisjakten-no/openapi/prisjakten-no-products-api-openapi.yml
- filename: prisjakten-no-search-api-openapi.yml
  format: yaml
  label: Prisjakten Search API
  slug: prisjakten-no-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisjakten-no/openapi/prisjakten-no-search-api-openapi.yml
- filename: prisjakten-no-status-api-openapi.yml
  format: yaml
  label: Prisjakten Status API
  slug: prisjakten-no-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisjakten-no/openapi/prisjakten-no-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: prisjakten.no
    published: true
  dnssec: true
  dnssec_validated: true
  domain: prisjakten.no
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 08:03:06 2027 GMT
  host: prisjakten.no
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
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
name: Prisjakten Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prisjakten, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Prisjakten
provider_slug: prisjakten-no
slug: prisjakten-no-domain-security
source_filename: prisjakten-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prisjakten.no\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:03:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: prisjakten.no\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: prisjakten.no\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/prisjakten-no/security/prisjakten-no-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Price Comparison
- Norwegian
- E-Commerce
- Consumer
---
