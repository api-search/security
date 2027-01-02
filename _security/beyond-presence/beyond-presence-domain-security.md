---
api_specs:
- filename: beyond-presence-agents-api-openapi.yml
  format: yaml
  label: Beyond Presence Agents API
  slug: beyond-presence-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-agents-api-openapi.yml
- filename: beyond-presence-authentication-api-openapi.yml
  format: yaml
  label: Beyond Presence Authentication API
  slug: beyond-presence-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-authentication-api-openapi.yml
- filename: beyond-presence-avatars-api-openapi.yml
  format: yaml
  label: Beyond Presence Avatars API
  slug: beyond-presence-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-avatars-api-openapi.yml
- filename: beyond-presence-agent-conversations-api-openapi.yml
  format: yaml
  label: Beyond Presence Agent Conversations API
  slug: beyond-presence-agent-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-agent-conversations-api-openapi.yml
- filename: beyond-presence-agent-integration-api-openapi.yml
  format: yaml
  label: Beyond Presence Agent Integration API
  slug: beyond-presence-agent-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-agent-integration-api-openapi.yml
- filename: beyond-presence-agent-knowledge-files-api-openapi.yml
  format: yaml
  label: Beyond Presence Agent Knowledge Files API
  slug: beyond-presence-agent-knowledge-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-agent-knowledge-files-api-openapi.yml
- filename: beyond-presence-agents-external-apis-api-openapi.yml
  format: yaml
  label: Beyond Presence Agents External APIs API
  slug: beyond-presence-agents-external-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-agents-external-apis-api-openapi.yml
- filename: beyond-presence-speech-to-video-sessions-api-openapi.yml
  format: yaml
  label: Beyond Presence Speech-to-Video Sessions API
  slug: beyond-presence-speech-to-video-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-speech-to-video-sessions-api-openapi.yml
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
  domain: bey.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 16:19:33 2027 GMT
  host: bey.dev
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
- cert_expires: Feb 15 07:20:53 2027 GMT
  host: docs.bey.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 04:35:09 2027 GMT
  host: api.bey.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Beyond Presence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beyond Presence, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Beyond Presence
provider_slug: beyond-presence
slug: beyond-presence-domain-security
source_filename: beyond-presence-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bey.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:19:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.bey.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:20:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.bey.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:35:09 2027 GMT\n  hsts: null\ndomains:\n- domain: bey.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/beyond-presence/security/beyond-presence-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ai Enterprise Software
- Artificial Intelligence
- Avatars
- Video
- Conversational AI
- Agents
- Speech To Video
- Real-Time Communication
- A2A
---
