---
api_specs:
- filename: hamla-io-openapi-generated.yml
  format: yaml
  label: Hamla API
  slug: hamla-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hamla-io/openapi/_ae-authored/hamla-io-openapi-generated.yml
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
  domain: hamla.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 04:14:36 2027 GMT
  host: hamla.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 10:27:20 2027 GMT
  host: www.hamla.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 18:19:45 2027 GMT
  host: docs.hamla.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hamla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hamla, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Hamla
provider_slug: hamla-io
slug: hamla-io-domain-security
source_filename: hamla-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hamla.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:14:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.hamla.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 10:27:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.hamla.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 18:19:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hamla.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n \
  \   checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hamla-io/security/hamla-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketing
- Artificial Intelligence
- Automation
- E-Commerce
- Software-as-a-Service
- Customer Engagement
---
