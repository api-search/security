---
api_specs:
- filename: aqua-voice-customizations-api-openapi.yml
  format: yaml
  label: Aqua Voice Customizations API
  slug: aqua-voice-customizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-customizations-api-openapi.yml
- filename: aqua-voice-dictation-api-openapi.yml
  format: yaml
  label: Aqua Voice Dictation API
  slug: aqua-voice-dictation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-dictation-api-openapi.yml
- filename: aqua-voice-principal-api-openapi.yml
  format: yaml
  label: Aqua Voice Principal API
  slug: aqua-voice-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-principal-api-openapi.yml
- filename: aqua-voice-sessions-api-openapi.yml
  format: yaml
  label: Aqua Voice Sessions API
  slug: aqua-voice-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-sessions-api-openapi.yml
- filename: aqua-voice-settings-api-openapi.yml
  format: yaml
  label: Aqua Voice Settings API
  slug: aqua-voice-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-settings-api-openapi.yml
- filename: aqua-voice-transcription-api-openapi.yml
  format: yaml
  label: Aqua Voice Transcription API
  slug: aqua-voice-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-transcription-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: aquavoice.com
  spf: true
hosts:
- cert_expires: Jan 17 08:30:28 2027 GMT
  host: aquavoice.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 27 00:24:35 2027 GMT
  host: api.aquavoice.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Aqua Voice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aqua Voice, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Aqua Voice
provider_slug: aqua-voice
slug: aqua-voice-domain-security
source_filename: aqua-voice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aquavoice.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 08:30:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.aquavoice.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 00:24:35 2027 GMT\n  hsts: null\ndomains:\n- domain: aquavoice.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aqua-voice/security/aqua-voice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Voice
- Dictation
- Speech-to-Text
- Transcription
- Artificial Intelligence
- MCP
- Productivity
---
