---
api_specs:
- filename: bibigpt-co-api-openapi.json
  format: json
  label: BibiGPT OpenAPI 规范 API
  slug: bibigpt-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bibigpt-co/openapi/_original/bibigpt-co-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: bibigpt.co
    published: true
  dnssec: false
  dnssec_validated: false
  domain: bibigpt.co
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - openai
  - zoom
hosts:
- cert_expires: Jan 23 03:26:00 2027 GMT
  host: bibigpt.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 04:41:30 2027 GMT
  host: docs.bibigpt.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:30:40 2027 GMT
  host: api.bibigpt.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BibiGPT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BibiGPT, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BibiGPT
provider_slug: bibigpt-co
slug: bibigpt-co-domain-security
source_filename: bibigpt-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bibigpt.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:26:00 2027 GMT\n  hsts: false\n- host: docs.bibigpt.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:41:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.bibigpt.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:30:40 2027 GMT\n  hsts: false\ndomains:\n- domain: bibigpt.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - openai\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: bibigpt.co\n      alpn:\n\
  \      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/bibigpt-co/security/bibigpt-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video Summarization
- Multilingual
- Free
- Web App
---
