---
api_specs:
- filename: tiro-ooo-folder-api-openapi.yml
  format: yaml
  label: Tiro Folder API
  slug: tiro-ooo-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-folder-api-openapi.yml
- filename: tiro-ooo-note-api-openapi.yml
  format: yaml
  label: Tiro Note API
  slug: tiro-ooo-note-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-note-api-openapi.yml
- filename: tiro-ooo-note-document-api-openapi.yml
  format: yaml
  label: Tiro Note Document API
  slug: tiro-ooo-note-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-note-document-api-openapi.yml
- filename: tiro-ooo-note-document-template-api-openapi.yml
  format: yaml
  label: Tiro Note Document Template API
  slug: tiro-ooo-note-document-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-note-document-template-api-openapi.yml
- filename: tiro-ooo-note-share-link-api-openapi.yml
  format: yaml
  label: Tiro Note Share Link API
  slug: tiro-ooo-note-share-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-note-share-link-api-openapi.yml
- filename: tiro-ooo-note-summary-api-openapi.yml
  format: yaml
  label: Tiro Note Summary API
  slug: tiro-ooo-note-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-note-summary-api-openapi.yml
- filename: tiro-ooo-organization-api-openapi.yml
  format: yaml
  label: Tiro Organization API
  slug: tiro-ooo-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-organization-api-openapi.yml
- filename: tiro-ooo-realtime-transcription-api-openapi.yml
  format: yaml
  label: Tiro Realtime Transcription API
  slug: tiro-ooo-realtime-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-realtime-transcription-api-openapi.yml
- filename: tiro-ooo-voice-file-api-openapi.yml
  format: yaml
  label: Tiro Voice File API
  slug: tiro-ooo-voice-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-voice-file-api-openapi.yml
- filename: tiro-ooo-wiki-api-openapi.yml
  format: yaml
  label: Tiro Wiki API
  slug: tiro-ooo-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-wiki-api-openapi.yml
- filename: tiro-ooo-word-memory-api-openapi.yml
  format: yaml
  label: Tiro Word Memory API
  slug: tiro-ooo-word-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-word-memory-api-openapi.yml
- filename: tiro-ooo-workspace-api-openapi.yml
  format: yaml
  label: Tiro Workspace API
  slug: tiro-ooo-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-workspace-api-openapi.yml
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
  domain: tiro.ooo
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Jan 21 14:46:58 2027 GMT
  host: tiro.ooo
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 08:38:53 2027 GMT
  host: docs.tiro.ooo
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
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: api.tiro.ooo
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tiro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tiro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tiro
provider_slug: tiro-ooo
slug: tiro-ooo-domain-security
source_filename: tiro-ooo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tiro.ooo\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 14:46:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.tiro.ooo\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 08:38:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tiro.ooo\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tiro.ooo\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tiro-ooo/security/tiro-ooo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Meeting Notes
- Transcription
- Translation
- Enterprise Security
- Document Automation
---
