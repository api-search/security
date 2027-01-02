---
api_specs:
- filename: d-id-agents-api-openapi.yml
  format: yaml
  label: D-ID Agents API
  slug: d-id-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/d-id/openapi/d-id-agents-api-openapi.yml
- filename: d-id-chat-api-openapi.yml
  format: yaml
  label: D-ID Chat API
  slug: d-id-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/d-id/openapi/d-id-chat-api-openapi.yml
- filename: d-id-credits-api-openapi.yml
  format: yaml
  label: D-ID Credits API
  slug: d-id-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/d-id/openapi/d-id-credits-api-openapi.yml
- filename: d-id-knowledge-api-openapi.yml
  format: yaml
  label: D-ID Knowledge API
  slug: d-id-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/d-id/openapi/d-id-knowledge-api-openapi.yml
- filename: d-id-sessions-api-openapi.yml
  format: yaml
  label: D-ID Sessions API
  slug: d-id-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/d-id/openapi/d-id-sessions-api-openapi.yml
- filename: d-id-talks-api-openapi.yml
  format: yaml
  label: D-ID Talks API
  slug: d-id-talks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/d-id/openapi/d-id-talks-api-openapi.yml
- filename: d-id-translations-api-openapi.yml
  format: yaml
  label: D-ID Translations API
  slug: d-id-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/d-id/openapi/d-id-translations-api-openapi.yml
- filename: d-id-videos-v4-api-openapi.yml
  format: yaml
  label: D-ID Videos V4 API
  slug: d-id-videos-v4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/d-id/openapi/d-id-videos-v4-api-openapi.yml
- filename: d-id-voices-api-openapi.yml
  format: yaml
  label: D-ID Voices API
  slug: d-id-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/d-id/openapi/d-id-voices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: d-id.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Jun 15 00:47:58 2027 GMT
  host: www.d-id.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 04:41:31 2027 GMT
  host: docs.d-id.com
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
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: api.d-id.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: D-ID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for D-ID, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: D-ID
provider_slug: d-id
slug: d-id-domain-security
source_filename: d-id-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.d-id.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 00:47:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.d-id.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:41:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.d-id.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: d-id.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/d-id/security/d-id-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Avatars
- DID
- AI Video
- Digital Humans
- Talking Head
- Generative AI
- Video Generation
- Real-Time Streaming
- Video Translation
- Voice Cloning
---
