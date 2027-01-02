---
api_specs:
- filename: transcriptmagic-com-openapi-generated.yml
  format: yaml
  label: TranscriptMagic API
  slug: transcriptmagic-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptmagic-com/openapi/_ae-authored/transcriptmagic-com-openapi-generated.yml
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
  domain: transcriptmagic.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 10:22:22 2027 GMT
  host: transcriptmagic.com
  hsts: false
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
- cert_expires: Jan 29 21:43:22 2027 GMT
  host: docs.transcriptmagic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 02:03:47 2027 GMT
  host: api.transcriptmagic.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TranscriptMagic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TranscriptMagic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TranscriptMagic
provider_slug: transcriptmagic-com
slug: transcriptmagic-com-domain-security
source_filename: transcriptmagic-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transcriptmagic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:22:22 2027 GMT\n  hsts: false\n- host: docs.transcriptmagic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:43:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.transcriptmagic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:03:47 2027 GMT\n  hsts: null\ndomains:\n- domain: transcriptmagic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transcriptmagic-com/security/transcriptmagic-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transcription
- Video
- Audio
- Artificial Intelligence
- Software-as-a-Service
---
