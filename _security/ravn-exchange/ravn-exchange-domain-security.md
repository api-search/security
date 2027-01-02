---
api_specs:
- filename: ravn-exchange-openapi-generated.yml
  format: yaml
  label: RAVN API
  slug: ravn-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravn-exchange/openapi/_ae-authored/ravn-exchange-openapi-generated.yml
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
  domain: ravn.exchange
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 09:40:14 2027 GMT
  host: ravn.exchange
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 15:57:08 2027 GMT
  host: docs.ravn.exchange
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
- cert_expires: Feb  3 14:23:21 2027 GMT
  host: app.ravn.exchange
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
name: RAVN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RAVN, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RAVN
provider_slug: ravn-exchange
slug: ravn-exchange-domain-security
source_filename: ravn-exchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ravn.exchange\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 09:40:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.ravn.exchange\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 15:57:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.ravn.exchange\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 14:23:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ravn.exchange\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ravn-exchange/security/ravn-exchange-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Cryptocurrency
- DeFi
- Swap
---
