---
api_specs:
- filename: rmassistanthub-io-openapi-generated.yml
  format: yaml
  label: Assistant Hub API
  slug: rmassistanthub-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmassistanthub-io/openapi/_ae-authored/rmassistanthub-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rmassistanthub.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 22:06:08 2027 GMT
  host: rmassistanthub.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Assistant Hub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Assistant Hub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Assistant Hub
provider_slug: rmassistanthub-io
slug: rmassistanthub-io-domain-security
source_filename: rmassistanthub-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rmassistanthub.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:06:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rmassistanthub.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rmassistanthub-io/security/rmassistanthub-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
---
