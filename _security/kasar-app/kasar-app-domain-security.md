---
api_specs:
- filename: kasar-app-openapi-generated.yml
  format: yaml
  label: Kasar API
  slug: kasar-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kasar-app/openapi/_ae-authored/kasar-app-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kasar.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 23 21:49:16 2027 GMT
  host: kasar.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 05:09:00 2027 GMT
  host: docs.kasar.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 16:44:58 2027 GMT
  host: platform.kasar.app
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
name: Kasar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kasar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kasar
provider_slug: kasar-app
slug: kasar-app-domain-security
source_filename: kasar-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kasar.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 21:49:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kasar.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 05:09:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: platform.kasar.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 16:44:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kasar.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/kasar-app/security/kasar-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- AI-native
- Sales
- Automation
- Software-as-a-Service
---
