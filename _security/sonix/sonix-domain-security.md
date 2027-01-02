---
api_specs:
- filename: sonix-ai-analysis-api-openapi.yml
  format: yaml
  label: Sonix AI Analysis API
  slug: sonix-ai-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonix/openapi/sonix-ai-analysis-api-openapi.yml
- filename: sonix-exports-api-openapi.yml
  format: yaml
  label: Sonix Exports API
  slug: sonix-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonix/openapi/sonix-exports-api-openapi.yml
- filename: sonix-folders-api-openapi.yml
  format: yaml
  label: Sonix Folders API
  slug: sonix-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonix/openapi/sonix-folders-api-openapi.yml
- filename: sonix-media-api-openapi.yml
  format: yaml
  label: Sonix Media API
  slug: sonix-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonix/openapi/sonix-media-api-openapi.yml
- filename: sonix-transcripts-api-openapi.yml
  format: yaml
  label: Sonix Transcripts API
  slug: sonix-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonix/openapi/sonix-transcripts-api-openapi.yml
- filename: sonix-translations-api-openapi.yml
  format: yaml
  label: Sonix Translations API
  slug: sonix-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonix/openapi/sonix-translations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: sonix.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 03:01:16 2027 GMT
  host: sonix.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 21:43:02 2027 GMT
  host: api.sonix.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sonix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sonix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Sonix
provider_slug: sonix
slug: sonix-domain-security
source_filename: sonix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sonix.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:01:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sonix.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:43:02 2027 GMT\n  hsts: null\ndomains:\n- domain: sonix.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sonix/security/sonix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Audio Transcription
- Transcription
- Speech-to-Text
- Subtitles
- Captions
- Translation
- Artificial Intelligence
- Media
---
