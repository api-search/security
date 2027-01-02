---
api_specs:
- filename: chargy-locations-api-openapi.yml
  format: yaml
  label: char.gy Locations API
  slug: chargy-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargy/openapi/chargy-locations-api-openapi.yml
- filename: chargy-tariffs-api-openapi.yml
  format: yaml
  label: char.gy Tariffs API
  slug: chargy-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargy/openapi/chargy-tariffs-api-openapi.yml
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
  domain: char.gy
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: char.gy
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:56:40 2027 GMT
  host: help.char.gy
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: char.gy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for char.gy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: char.gy
provider_slug: chargy
slug: chargy-domain-security
source_filename: chargy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: char.gy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.char.gy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:56:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: char.gy\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chargy/security/chargy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- United Kingdom
- EV Charging
- Electricity
- Utilities
- OCPI
- Charge Point Operator
- Open Data
- Roaming
- Tariffs
- Mobility
- Electrification
---
