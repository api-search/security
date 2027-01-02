---
api_specs:
- filename: acousticindex-com-materials-api-openapi.yml
  format: yaml
  label: Acoustic Index Materials API
  slug: acousticindex-com-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acousticindex-com/openapi/acousticindex-com-materials-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: acousticindex.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 01:10:30 2027 GMT
  host: acousticindex.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Acoustic Index Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acoustic Index, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Acoustic Index
provider_slug: acousticindex-com
slug: acousticindex-com-domain-security
source_filename: acousticindex-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acousticindex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 01:10:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: acousticindex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acousticindex-com/security/acousticindex-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Acoustics
- Building Materials
- Architecture
- Construction
- Room Acoustics
- Material Data
- MCP
- Company
---
