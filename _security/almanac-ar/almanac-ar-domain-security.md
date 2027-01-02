---
api_specs:
- filename: almanac-ar-v1-openapi.json
  format: json
  label: Almanac API V1 API
  slug: almanac-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almanac-ar/openapi/_original/almanac-ar-v1-openapi.json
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
  domain: almanac.ar
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 05:49:30 2027 GMT
  host: almanac.ar
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 03:34:36 2027 GMT
  host: api.almanac.ar
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Almanac Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Almanac, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Almanac
provider_slug: almanac-ar
slug: almanac-ar-domain-security
source_filename: almanac-ar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: almanac.ar\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 05:49:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.almanac.ar\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 03:34:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: almanac.ar\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/almanac-ar/security/almanac-ar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
