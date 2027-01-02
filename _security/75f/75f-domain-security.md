---
api_specs:
- filename: 75f-openapi-generated.yml
  format: yaml
  label: 75F Special Schedules API
  slug: 75f-special-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/75f/openapi/_ae-authored/75f-openapi-generated.yml
- filename: 75f-openapi-generated.yml
  format: yaml
  label: 75F API
  slug: 75f-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/75f/openapi/_ae-authored/75f-openapi-generated.yml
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
  domain: 75f.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 22:33:47 2027 GMT
  host: www.75f.io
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
- cert_expires: Feb 19 23:41:27 2027 GMT
  host: support.75f.io
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 23:59:59 2027 GMT
  host: api.75f.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 75F Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 75F, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 75F
provider_slug: 75f
slug: 75f-domain-security
source_filename: 75f-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.75f.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 22:33:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.75f.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:41:27 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.75f.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: 75f.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/75f/security/75f-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Building Automation
- Smart Buildings
- HVAC
- IoT
- Energy Management
- Project Haystack
- Facilities Management
- Sensors
- Building Management System
---
