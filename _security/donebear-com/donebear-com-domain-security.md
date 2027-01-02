---
api_specs:
- filename: donebear-com-api-openapi.json
  format: json
  label: Done Bear API API
  slug: done-bear-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donebear-com/openapi/_original/donebear-com-api-openapi.json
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
  domain: donebear.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 06:15:02 2027 GMT
  host: donebear.com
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
- cert_expires: Jan 28 23:47:05 2027 GMT
  host: api.donebear.com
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
name: Done Bear Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Done Bear, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Done Bear
provider_slug: donebear-com
slug: donebear-com-domain-security
source_filename: donebear-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: donebear.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:15:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.donebear.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:47:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: donebear.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/donebear-com/security/donebear-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Task Management
- Productivity
- Cross-Platform
- To-Do
- Local-First
---
