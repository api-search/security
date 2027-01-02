---
api_specs:
- filename: respeecher-asyncapi.yml
  format: yaml
  label: Respeecher Space Real-Time TTS API
  slug: respeecher-space-realtime-tts-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/respeecher/asyncapi/respeecher-asyncapi.yml
- filename: respeecher-accents-api-openapi.yml
  format: yaml
  label: Respeecher Accents API
  slug: respeecher-accents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-accents-api-openapi.yml
- filename: respeecher-auth-api-openapi.yml
  format: yaml
  label: Respeecher Auth API
  slug: respeecher-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-auth-api-openapi.yml
- filename: respeecher-calibration-api-openapi.yml
  format: yaml
  label: Respeecher Calibration API
  slug: respeecher-calibration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-calibration-api-openapi.yml
- filename: respeecher-credits-api-openapi.yml
  format: yaml
  label: Respeecher Credits API
  slug: respeecher-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-credits-api-openapi.yml
- filename: respeecher-folders-api-openapi.yml
  format: yaml
  label: Respeecher Folders API
  slug: respeecher-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-folders-api-openapi.yml
- filename: respeecher-healtz-api-openapi.yml
  format: yaml
  label: Respeecher Healtz API
  slug: respeecher-healtz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-healtz-api-openapi.yml
- filename: respeecher-models-api-openapi.yml
  format: yaml
  label: Respeecher Models API
  slug: respeecher-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-models-api-openapi.yml
- filename: respeecher-narration-styles-api-openapi.yml
  format: yaml
  label: Respeecher Narration Styles API
  slug: respeecher-narration-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-narration-styles-api-openapi.yml
- filename: respeecher-notes-api-openapi.yml
  format: yaml
  label: Respeecher Notes API
  slug: respeecher-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-notes-api-openapi.yml
- filename: respeecher-orders-api-openapi.yml
  format: yaml
  label: Respeecher Orders API
  slug: respeecher-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-orders-api-openapi.yml
- filename: respeecher-projects-api-openapi.yml
  format: yaml
  label: Respeecher Projects API
  slug: respeecher-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-projects-api-openapi.yml
- filename: respeecher-recordings-api-openapi.yml
  format: yaml
  label: Respeecher Recordings API
  slug: respeecher-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-recordings-api-openapi.yml
- filename: respeecher-stats-api-openapi.yml
  format: yaml
  label: Respeecher Stats API
  slug: respeecher-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-stats-api-openapi.yml
- filename: respeecher-storage-api-openapi.yml
  format: yaml
  label: Respeecher Storage API
  slug: respeecher-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-storage-api-openapi.yml
- filename: respeecher-tts-api-openapi.yml
  format: yaml
  label: Respeecher Tts API
  slug: respeecher-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-tts-api-openapi.yml
- filename: respeecher-voices-api-openapi.yml
  format: yaml
  label: Respeecher Voices API
  slug: respeecher-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-voices-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: respeecher.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  6 21:01:03 2027 GMT
  host: www.respeecher.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan  4 08:34:56 2027 GMT
  host: space.respeecher.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan  4 08:34:56 2027 GMT
  host: api.respeecher.com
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
name: Respeecher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Respeecher, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Respeecher
provider_slug: respeecher
slug: respeecher-domain-security
source_filename: respeecher-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.respeecher.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:01:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: space.respeecher.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 08:34:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.respeecher.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 08:34:56 2027 GMT\n  hsts: null\ndomains:\n- domain: respeecher.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog;\
  \ cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: false\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/respeecher/security/respeecher-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Voice AI
- Voice Cloning
- Speech to Speech
- Text-to-Speech
- Voice Conversion
- Real-Time
- Media and Entertainment
---
