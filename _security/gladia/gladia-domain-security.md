---
api_specs:
- filename: docs
  format: yaml
  label: Gladia Live (Real-time) API
  slug: gladia-live-real-time-api
  spec_type: AsyncAPI
  url: https://github.com/gladiaio/docs
- filename: gladia-audiototext-api-openapi.yml
  format: yaml
  label: Gladia AudioToText API
  slug: gladia-audiototext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladia/openapi/gladia-audiototext-api-openapi.yml
- filename: gladia-file-management-api-openapi.yml
  format: yaml
  label: Gladia File Management API
  slug: gladia-file-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladia/openapi/gladia-file-management-api-openapi.yml
- filename: gladia-job-history-api-openapi.yml
  format: yaml
  label: Gladia Job History API
  slug: gladia-job-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladia/openapi/gladia-job-history-api-openapi.yml
- filename: gladia-live-v2-api-openapi.yml
  format: yaml
  label: Gladia Live V2 API
  slug: gladia-live-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladia/openapi/gladia-live-v2-api-openapi.yml
- filename: gladia-pre-recorded-v2-api-openapi.yml
  format: yaml
  label: Gladia Pre-recorded V2 API
  slug: gladia-pre-recorded-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladia/openapi/gladia-pre-recorded-v2-api-openapi.yml
- filename: gladia-transcription-v1-api-openapi.yml
  format: yaml
  label: Gladia Transcription V1 API
  slug: gladia-transcription-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladia/openapi/gladia-transcription-v1-api-openapi.yml
- filename: gladia-transcription-v2-api-openapi.yml
  format: yaml
  label: Gladia Transcription V2 API
  slug: gladia-transcription-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladia/openapi/gladia-transcription-v2-api-openapi.yml
- filename: gladia-open-router-api-openapi.yml
  format: yaml
  label: Gladia Open Router API
  slug: gladia-open-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladia/openapi/gladia-open-router-api-openapi.yml
- filename: gladia-gladia-control-api-api-openapi.yml
  format: yaml
  label: Gladia Gladia Control API
  slug: gladia-gladia-control-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladia/openapi/gladia-gladia-control-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gladia.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - apple
  - google
  - microsoft
  - notion
  - slack
hosts:
- cert_expires: Feb 17 12:00:46 2027 GMT
  host: www.gladia.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 07:06:37 2027 GMT
  host: docs.gladia.io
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
- cert_expires: Feb  6 12:21:41 2027 GMT
  host: api.gladia.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gladia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gladia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Gladia
provider_slug: gladia
slug: gladia-domain-security
source_filename: gladia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gladia.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 12:00:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.gladia.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:06:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.gladia.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 12:21:41 2027 GMT\n  hsts: null\ndomains:\n- domain: gladia.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - google\n\
  \  - microsoft\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gladia/security/gladia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Speech-to-Text
- Transcription
- Audio Intelligence
- Real-Time
- Speaker Diarization
- Translation
- WebSocket
- REST
---
