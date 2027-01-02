---
api_specs:
- filename: flora-and-fauna-flowershop-openapi-generated.yml
  format: yaml
  label: FLORA API
  slug: flora-and-fauna-flowershop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-and-fauna-flowershop/openapi/_ae-authored/flora-and-fauna-flowershop-openapi-generated.yml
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
  domain: flora.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 03:53:39 2027 GMT
  host: flora.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 13:37:19 2027 GMT
  host: docs.flora.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 00:30:17 2027 GMT
  host: app.flora.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FLORA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FLORA, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FLORA
provider_slug: flora-and-fauna-flowershop
slug: flora-and-fauna-flowershop-domain-security
source_filename: flora-and-fauna-flowershop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flora.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:53:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.flora.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 13:37:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.flora.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 00:30:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flora.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flora-and-fauna-flowershop/security/flora-and-fauna-flowershop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Generative AI
- Creative Tools
- Fashion
- Retail
- Advertising
- Media
- Technology
- Enterprise
---
