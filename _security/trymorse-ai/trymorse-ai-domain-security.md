---
api_specs:
- filename: trymorse-ai-audio-api-openapi.yml
  format: yaml
  label: Morse Audio API
  slug: trymorse-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-audio-api-openapi.yml
- filename: trymorse-ai-fetch-api-openapi.yml
  format: yaml
  label: Morse Fetch API
  slug: trymorse-ai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-fetch-api-openapi.yml
- filename: trymorse-ai-images-api-openapi.yml
  format: yaml
  label: Morse Images API
  slug: trymorse-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-images-api-openapi.yml
- filename: trymorse-ai-messages-api-openapi.yml
  format: yaml
  label: Morse Messages API
  slug: trymorse-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-messages-api-openapi.yml
- filename: trymorse-ai-models-api-openapi.yml
  format: yaml
  label: Morse Models API
  slug: trymorse-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-models-api-openapi.yml
- filename: trymorse-ai-responses-api-openapi.yml
  format: yaml
  label: Morse Responses API
  slug: trymorse-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-responses-api-openapi.yml
- filename: trymorse-ai-search-api-openapi.yml
  format: yaml
  label: Morse Search API
  slug: trymorse-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-search-api-openapi.yml
- filename: trymorse-ai-version-api-openapi.yml
  format: yaml
  label: Morse Version API
  slug: trymorse-ai-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-version-api-openapi.yml
- filename: trymorse-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Morse Chat Completions API
  slug: trymorse-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-chat-completions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: trymorse.ai
  spf: true
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: trymorse.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Morse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Morse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Morse
provider_slug: trymorse-ai
slug: trymorse-ai-domain-security
source_filename: trymorse-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trymorse.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trymorse.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trymorse-ai/security/trymorse-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Private Inference
- Security
- OpenAI-Compatible
---
