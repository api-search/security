---
api_specs:
- filename: paperlink-online-v1-openapi.json
  format: json
  label: PaperLink API V1 API
  slug: paperlink-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperlink-online/openapi/_original/paperlink-online-v1-openapi.json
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
  domain: paperlink.online
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 07:59:58 2027 GMT
  host: paperlink.online
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 04:20:03 2027 GMT
  host: developers.paperlink.online
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 22:47:26 2027 GMT
  host: app.paperlink.online
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PaperLink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PaperLink, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PaperLink
provider_slug: paperlink-online
slug: paperlink-online-domain-security
source_filename: paperlink-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paperlink.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:59:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.paperlink.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:20:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.paperlink.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 22:47:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: paperlink.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paperlink-online/security/paperlink-online-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Document Analytics
- Secure Sharing
- Software-as-a-Service
- Sales Enablement
- Data Security
---
