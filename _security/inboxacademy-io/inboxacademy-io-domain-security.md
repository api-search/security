---
api_specs:
- filename: inboxacademy-io-learning-api-openapi.yml
  format: yaml
  label: Inbox Academy Learning API
  slug: inboxacademy-io-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxacademy-io/openapi/inboxacademy-io-learning-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inboxacademy.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 17:02:17 2027 GMT
  host: inboxacademy.io
  hsts: null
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
name: Inbox Academy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inbox Academy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Inbox Academy
provider_slug: inboxacademy-io
slug: inboxacademy-io-domain-security
source_filename: inboxacademy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inboxacademy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:02:17 2027 GMT\n  hsts: null\ndomains:\n- domain: inboxacademy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inboxacademy-io/security/inboxacademy-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email
- Onboarding
- Training
- Education
- Software-as-a-Service
- Platform
---
