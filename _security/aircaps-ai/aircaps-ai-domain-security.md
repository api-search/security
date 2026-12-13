---
api_specs:
- filename: aircaps-ai-account-api-openapi.yml
  format: yaml
  label: AirCaps AI Account API
  slug: aircaps-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-account-api-openapi.yml
- filename: aircaps-ai-diarizations-api-openapi.yml
  format: yaml
  label: AirCaps AI Diarizations API
  slug: aircaps-ai-diarizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-diarizations-api-openapi.yml
- filename: aircaps-ai-files-api-openapi.yml
  format: yaml
  label: AirCaps AI Files API
  slug: aircaps-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-files-api-openapi.yml
- filename: aircaps-ai-realtime-api-openapi.yml
  format: yaml
  label: AirCaps AI Realtime API
  slug: aircaps-ai-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-realtime-api-openapi.yml
- filename: aircaps-ai-speakers-api-openapi.yml
  format: yaml
  label: AirCaps AI Speakers API
  slug: aircaps-ai-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-speakers-api-openapi.yml
- filename: aircaps-ai-transcripts-api-openapi.yml
  format: yaml
  label: AirCaps AI Transcripts API
  slug: aircaps-ai-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-transcripts-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: aircaps.ai
  spf: true
hosts:
- cert_expires: Feb  2 03:35:35 2027 GMT
  host: aircaps.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AirCaps AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AirCaps AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AirCaps AI
provider_slug: aircaps-ai
slug: aircaps-ai-domain-security
source_filename: aircaps-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aircaps.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:35:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: aircaps.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aircaps-ai/security/aircaps-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Voice AI
- Speech-to-Text
- Diarization
- Speaker Identification
---
