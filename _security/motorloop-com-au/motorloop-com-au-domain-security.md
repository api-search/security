---
api_specs:
- filename: motorloop-com-au-openapi-generated.yml
  format: yaml
  label: MotorLoop API
  slug: motorloop-com-au-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/motorloop-com-au/openapi/_ae-authored/motorloop-com-au-openapi-generated.yml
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
  domain: motorloop.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 07:43:41 2027 GMT
  host: motorloop.com.au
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
- cert_expires: Mar 11 00:51:18 2027 GMT
  host: api.motorloop.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MotorLoop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MotorLoop, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MotorLoop
provider_slug: motorloop-com-au
slug: motorloop-com-au-domain-security
source_filename: motorloop-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: motorloop.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 07:43:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.motorloop.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 00:51:18 2027 GMT\n  hsts: null\ndomains:\n- domain: motorloop.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/motorloop-com-au/security/motorloop-com-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automotive
- Marketplace
- Australia
- Used Cars
- Artificial Intelligence
---
