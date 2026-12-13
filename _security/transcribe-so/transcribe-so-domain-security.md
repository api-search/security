---
api_specs:
- filename: transcribe-so-account-api-openapi.yml
  format: yaml
  label: Transcribe.so Account API
  slug: transcribe-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-account-api-openapi.yml
- filename: transcribe-so-clips-api-openapi.yml
  format: yaml
  label: Transcribe.so Clips API
  slug: transcribe-so-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-clips-api-openapi.yml
- filename: transcribe-so-pipelines-api-openapi.yml
  format: yaml
  label: Transcribe.so Pipelines API
  slug: transcribe-so-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-pipelines-api-openapi.yml
- filename: transcribe-so-quotes-api-openapi.yml
  format: yaml
  label: Transcribe.so Quotes API
  slug: transcribe-so-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-quotes-api-openapi.yml
- filename: transcribe-so-realtime-api-openapi.yml
  format: yaml
  label: Transcribe.so Realtime API
  slug: transcribe-so-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-realtime-api-openapi.yml
- filename: transcribe-so-transcriptions-api-openapi.yml
  format: yaml
  label: Transcribe.so Transcriptions API
  slug: transcribe-so-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-transcriptions-api-openapi.yml
- filename: transcribe-so-translations-api-openapi.yml
  format: yaml
  label: Transcribe.so Translations API
  slug: transcribe-so-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-translations-api-openapi.yml
- filename: transcribe-so-uploads-api-openapi.yml
  format: yaml
  label: Transcribe.so Uploads API
  slug: transcribe-so-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-uploads-api-openapi.yml
- filename: transcribe-so-webhooks-api-openapi.yml
  format: yaml
  label: Transcribe.so Webhooks API
  slug: transcribe-so-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-26'
    index:
    - alpn: []
      target: mcp._mcp._agents.transcribe.so
    published: true
  dnssec: true
  domain: transcribe.so
  spf: true
hosts:
- cert_expires: Feb 18 03:04:02 2027 GMT
  host: transcribe.so
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Transcribe.so Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transcribe.so, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Transcribe.so
provider_slug: transcribe-so
slug: transcribe-so-domain-security
source_filename: transcribe-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transcribe.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 03:04:02 2027 GMT\n  hsts: false\ndomains:\n- domain: transcribe.so\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: true\n    index:\n    - target: mcp._mcp._agents.transcribe.so\n      alpn: []\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/transcribe-so/security/transcribe-so-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Speech-to-Text
- Artificial Intelligence
- Transcription
- Developer Tools
---
