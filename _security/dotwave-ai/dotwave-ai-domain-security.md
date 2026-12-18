---
api_specs:
- filename: dotwave-ai-live-api-openapi.yml
  format: yaml
  label: .wave Live API
  slug: dotwave-ai-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-live-api-openapi.yml
- filename: dotwave-ai-models-api-openapi.yml
  format: yaml
  label: .wave Models API
  slug: dotwave-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-models-api-openapi.yml
- filename: dotwave-ai-operations-api-openapi.yml
  format: yaml
  label: .wave Operations API
  slug: dotwave-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-operations-api-openapi.yml
- filename: dotwave-ai-projects-api-openapi.yml
  format: yaml
  label: .wave Projects API
  slug: dotwave-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-projects-api-openapi.yml
- filename: dotwave-ai-sessions-api-openapi.yml
  format: yaml
  label: .wave Sessions API
  slug: dotwave-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-sessions-api-openapi.yml
- filename: dotwave-ai-transcription-api-openapi.yml
  format: yaml
  label: .wave Transcription API
  slug: dotwave-ai-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-transcription-api-openapi.yml
- filename: dotwave-ai-usage-api-openapi.yml
  format: yaml
  label: .wave Usage API
  slug: dotwave-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-usage-api-openapi.yml
- filename: dotwave-ai-chat-completions-api-openapi.yml
  format: yaml
  label: .wave Chat Completions API
  slug: dotwave-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-chat-completions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: dotwave.ai
  spf: true
hosts:
- cert_expires: Feb  8 17:49:30 2027 GMT
  host: dotwave.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: .wave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for .wave, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: .wave
provider_slug: dotwave-ai
slug: dotwave-ai-domain-security
source_filename: dotwave-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dotwave.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:49:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dotwave.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dotwave-ai/security/dotwave-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- Speech Recognition
- Speech to Speech
- Transcription
- Voice AI
- Real-Time
- WebSocket
---
