---
api_specs:
- filename: greenpixie-rate-cards-api-openapi.yml
  format: yaml
  label: Greenpixie Rate cards API
  slug: greenpixie-rate-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenpixie/openapi/greenpixie-rate-cards-api-openapi.yml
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
  domain: greenpixie.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Jan 28 08:32:24 2027 GMT
  host: greenpixie.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: api.greenpixie.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Greenpixie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Greenpixie, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Greenpixie
provider_slug: greenpixie
slug: greenpixie-domain-security
source_filename: greenpixie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: greenpixie.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 08:32:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.greenpixie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: greenpixie.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greenpixie/security/greenpixie-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sustainability
- Green Ops
- FinOps
- Carbon Emissions
- Cloud Computing
- Artificial Intelligence
---
