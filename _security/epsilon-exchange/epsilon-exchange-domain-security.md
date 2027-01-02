---
api_specs:
- filename: epsilon-exchange-api-openapi.json
  format: json
  label: Epsilon Public API API
  slug: epsilon-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epsilon-exchange/openapi/_original/epsilon-exchange-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: epsilon.exchange
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 17:13:48 2027 GMT
  host: epsilon.exchange
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 15:03:43 2027 GMT
  host: developers.epsilon.exchange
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
- cert_expires: Jan 24 08:13:29 2027 GMT
  host: api.epsilon.exchange
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Epsilon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Epsilon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Epsilon
provider_slug: epsilon-exchange
slug: epsilon-exchange-domain-security
source_filename: epsilon-exchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: epsilon.exchange\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:13:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.epsilon.exchange\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 15:03:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.epsilon.exchange\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 08:13:29 2027 GMT\n  hsts: null\ndomains:\n- domain: epsilon.exchange\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/epsilon-exchange/security/epsilon-exchange-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Trading
- DeFi
- Cryptocurrency
- Advanced Orders
- Robinhood Chain
---
