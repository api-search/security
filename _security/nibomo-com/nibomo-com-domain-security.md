---
api_specs:
- filename: nibomo-com-openapi-generated.yml
  format: yaml
  label: Nibomo API
  slug: nibomo-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibomo-com/openapi/_ae-authored/nibomo-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nibomo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 16:05:50 2027 GMT
  host: nibomo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: api.nibomo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nibomo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nibomo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Nibomo
provider_slug: nibomo-com
slug: nibomo-com-domain-security
source_filename: nibomo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nibomo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:05:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.nibomo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nibomo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nibomo-com/security/nibomo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Education
- Productivity
- Open Source
- Flashcards
- Spaced Repetition
---
