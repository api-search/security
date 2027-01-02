---
api_specs:
- filename: astroway-info-v1-openapi.json
  format: json
  label: AstroWay Calculation API V1 API
  slug: astroway-calculation-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astroway-info/openapi/_original/astroway-info-v1-openapi.json
- filename: astroway-info-openapi-openapi.json
  format: json
  label: astroway-info Openapi API
  slug: astroway-info-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astroway-info/openapi/_original/astroway-info-openapi-openapi.json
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
  domain: astroway.info
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 13:40:11 2027 GMT
  host: astroway.info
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
- cert_expires: Feb 10 13:40:11 2027 GMT
  host: app.astroway.info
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
- cert_expires: Feb 10 13:40:11 2027 GMT
  host: api.astroway.info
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: astroway-info Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for astroway-info, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: astroway-info
provider_slug: astroway-info
slug: astroway-info-domain-security
source_filename: astroway-info-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: astroway.info\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:40:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.astroway.info\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:40:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.astroway.info\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:40:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: astroway.info\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astroway-info/security/astroway-info-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Astrology
- Horoscope
- Natal Chart
- Ukrainian
- Online Portal
---
