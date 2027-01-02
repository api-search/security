---
api_specs:
- filename: pascal-openapi-generated.yml
  format: yaml
  label: Pascal REST Read API
  slug: pascal-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pascal/openapi/_ae-authored/pascal-openapi-generated.yml
- filename: pascal-openapi-generated.yml
  format: yaml
  label: Pascal Write API
  slug: pascal-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pascal/openapi/_ae-authored/pascal-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pascal.trade
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
hosts:
- cert_expires: Feb 23 02:26:39 2027 GMT
  host: www.pascal.trade
  hsts: true
  hsts_max_age: 63072000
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
name: Pascal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pascal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pascal
provider_slug: pascal
slug: pascal-domain-security
source_filename: pascal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pascal.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:26:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pascal.trade\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pascal/security/pascal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Prediction Markets
- Trading
- Exchange
- Solana
- Cryptocurrency
- Market Data
- WebSocket
---
