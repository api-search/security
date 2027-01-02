---
api_specs:
- filename: gettranscript-app-api-openapi.json
  format: json
  label: GetTranscript API API
  slug: gettranscript-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gettranscript-app/openapi/_original/gettranscript-app-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gettranscript.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 04:29:50 2027 GMT
  host: gettranscript.app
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
name: GetTranscript Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GetTranscript, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GetTranscript
provider_slug: gettranscript-app
slug: gettranscript-app-domain-security
source_filename: gettranscript-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gettranscript.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:29:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gettranscript.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gettranscript-app/security/gettranscript-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Transcript Extraction
- YouTube
- Bulk Extraction
- AI Summarization
- Export Formats
---
