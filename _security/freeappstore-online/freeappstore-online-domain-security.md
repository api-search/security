---
api_specs:
- filename: freeappstore-online-openapi-generated.yml
  format: yaml
  label: FreeAppStore API
  slug: freeappstore-online-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freeappstore-online/openapi/_ae-authored/freeappstore-online-openapi-generated.yml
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
  domain: freeappstore.online
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 21:13:27 2027 GMT
  host: freeappstore.online
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 26 10:22:59 2027 GMT
  host: api.freeappstore.online
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FreeAppStore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FreeAppStore, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FreeAppStore
provider_slug: freeappstore-online
slug: freeappstore-online-domain-security
source_filename: freeappstore-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freeappstore.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 21:13:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.freeappstore.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 10:22:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: freeappstore.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freeappstore-online/security/freeappstore-online-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web App
- Free
- No Ads
- Productivity
- Finance
- Health and Fitness
- Learning
- Utilities
---
