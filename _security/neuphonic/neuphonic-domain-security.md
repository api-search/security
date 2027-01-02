---
api_specs:
- filename: websocket
  format: yaml
  label: Neuphonic TTS WebSocket API
  slug: neuphonic-tts-websocket-api
  spec_type: AsyncAPI
  url: https://docs.neuphonic.com/api-reference/tts/websocket
- filename: neuphonic-agents-api-openapi.yml
  format: yaml
  label: Neuphonic Agents API
  slug: neuphonic-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuphonic/openapi/neuphonic-agents-api-openapi.yml
- filename: neuphonic-ping-api-openapi.yml
  format: yaml
  label: Neuphonic Ping API
  slug: neuphonic-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuphonic/openapi/neuphonic-ping-api-openapi.yml
- filename: neuphonic-sse-api-openapi.yml
  format: yaml
  label: Neuphonic Sse API
  slug: neuphonic-sse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuphonic/openapi/neuphonic-sse-api-openapi.yml
- filename: neuphonic-voices-api-openapi.yml
  format: yaml
  label: Neuphonic Voices API
  slug: neuphonic-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuphonic/openapi/neuphonic-voices-api-openapi.yml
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
  domain: neuphonic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - twilio
hosts:
- cert_expires: Mar  9 17:29:41 2027 GMT
  host: www.neuphonic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 10:30:07 2027 GMT
  host: docs.neuphonic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 17:42:21 2027 GMT
  host: api.neuphonic.com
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
name: Neuphonic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neuphonic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Neuphonic
provider_slug: neuphonic
slug: neuphonic-domain-security
source_filename: neuphonic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.neuphonic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:29:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.neuphonic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:30:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.neuphonic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 17:42:21 2027 GMT\n  hsts: null\ndomains:\n- domain: neuphonic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neuphonic/security/neuphonic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Text-to-Speech
- Voice AI
- Audio
- Streaming
- WebSocket
- Voice Cloning
- Conversational AI
- Real-Time
- Multilingual
- On-Device AI
---
