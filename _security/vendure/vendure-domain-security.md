---
api_specs:
- filename: vendure-assets-api-openapi.yml
  format: yaml
  label: Vendure Assets API
  slug: vendure-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendure/openapi/vendure-assets-api-openapi.yml
- filename: vendure-vendure-admin-api-api-openapi.yml
  format: yaml
  label: Vendure Admin API
  slug: vendure-vendure-admin-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendure/openapi/vendure-vendure-admin-api-api-openapi.yml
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
  domain: vendure.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - slack
hosts:
- cert_expires: Jan 26 05:40:38 2027 GMT
  host: vendure.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 01:48:18 2027 GMT
  host: docs.vendure.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vendure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vendure, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vendure
provider_slug: vendure
slug: vendure-domain-security
source_filename: vendure-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vendure.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:40:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.vendure.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:48:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vendure.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vendure/security/vendure-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commerce
- Headless Commerce
- E-Commerce
- GraphQL
- Open Source
- TypeScript
- NestJS
- B2B
- Consumer
- Storefront
- Plugins
---
