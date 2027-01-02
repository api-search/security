---
api_specs:
- filename: air-quality-programmatic-apis-air-quality-programmatic-apis-real-time-air-quality-tile-api-api-openapi.yml
  format: yaml
  label: Air Quality Programmatic APIs Air Quality Programmatic APIs Real Time Air Quality Tile API
  slug: air-quality-programmatic-apis-air-quality-programmatic-apis-real-time-air-quality-tile-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/air-quality-programmatic-apis/openapi/air-quality-programmatic-apis-air-quality-programmatic-apis-real-time-air-quality-tile-api-api-openapi.yml
- filename: air-quality-programmatic-apis-stations-api-openapi.yml
  format: yaml
  label: Air Quality Programmatic APIs Stations API
  slug: air-quality-programmatic-apis-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/air-quality-programmatic-apis/openapi/air-quality-programmatic-apis-stations-api-openapi.yml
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
  domain: aqicn.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 22:29:13 2027 GMT
  host: www.aqicn.org
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 24 22:29:13 2027 GMT
  host: aqicn.org
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 16 23:11:33 2027 GMT
  host: tiles.aqicn.org
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Air Quality Programmatic APIs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Air Quality Programmatic APIs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Air Quality Programmatic APIs
provider_slug: air-quality-programmatic-apis
slug: air-quality-programmatic-apis-domain-security
source_filename: air-quality-programmatic-apis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aqicn.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 22:29:13 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\n- host: aqicn.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 22:29:13 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\n- host: tiles.aqicn.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 16 23:11:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: aqicn.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/air-quality-programmatic-apis/security/air-quality-programmatic-apis-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Air Quality
- Environment
- EPA
- Open Data
- Public Health
- IoT
- Government Data
- Real-Time Data
---
