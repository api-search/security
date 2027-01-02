---
api_specs:
- filename: beatra-ai-account-api-openapi.yml
  format: yaml
  label: Beatra AI Account API
  slug: beatra-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-account-api-openapi.yml
- filename: beatra-ai-account-feedback-api-openapi.yml
  format: yaml
  label: Beatra AI Account Feedback API
  slug: beatra-ai-account-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-account-feedback-api-openapi.yml
- filename: beatra-ai-audio-api-openapi.yml
  format: yaml
  label: Beatra AI Audio API
  slug: beatra-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-audio-api-openapi.yml
- filename: beatra-ai-catalog-api-openapi.yml
  format: yaml
  label: Beatra AI Catalog API
  slug: beatra-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-catalog-api-openapi.yml
- filename: beatra-ai-health-api-openapi.yml
  format: yaml
  label: Beatra AI Health API
  slug: beatra-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-health-api-openapi.yml
- filename: beatra-ai-images-api-openapi.yml
  format: yaml
  label: Beatra AI Images API
  slug: beatra-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-images-api-openapi.yml
- filename: beatra-ai-mcp-device-authorization-api-openapi.yml
  format: yaml
  label: Beatra AI MCP Device Authorization API
  slug: beatra-ai-mcp-device-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-mcp-device-authorization-api-openapi.yml
- filename: beatra-ai-music-api-openapi.yml
  format: yaml
  label: Beatra AI Music API
  slug: beatra-ai-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-music-api-openapi.yml
- filename: beatra-ai-payments-api-openapi.yml
  format: yaml
  label: Beatra AI Payments API
  slug: beatra-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-payments-api-openapi.yml
- filename: beatra-ai-tasks-api-openapi.yml
  format: yaml
  label: Beatra AI Tasks API
  slug: beatra-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-tasks-api-openapi.yml
- filename: beatra-ai-uploads-api-openapi.yml
  format: yaml
  label: Beatra AI Uploads API
  slug: beatra-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-uploads-api-openapi.yml
- filename: beatra-ai-videos-api-openapi.yml
  format: yaml
  label: Beatra AI Videos API
  slug: beatra-ai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-videos-api-openapi.yml
- filename: beatra-ai-voices-api-openapi.yml
  format: yaml
  label: Beatra AI Voices API
  slug: beatra-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-voices-api-openapi.yml
- filename: beatra-ai-webhooks-api-openapi.yml
  format: yaml
  label: Beatra AI Webhooks API
  slug: beatra-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-webhooks-api-openapi.yml
- filename: beatra-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Beatra AI Chat Completions API
  slug: beatra-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: beatra.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 18:35:49 2027 GMT
  host: beatra.ai
  hsts: false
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
- cert_expires: Feb  2 18:35:49 2027 GMT
  host: docs.beatra.ai
  hsts: false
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
- cert_expires: Feb  2 18:35:49 2027 GMT
  host: api.beatra.ai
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
name: Beatra AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beatra AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Beatra AI
provider_slug: beatra-ai
slug: beatra-ai-domain-security
source_filename: beatra-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beatra.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 18:35:49 2027 GMT\n  hsts: false\n- host: docs.beatra.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 18:35:49 2027 GMT\n  hsts: false\n- host: api.beatra.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 18:35:49 2027 GMT\n  hsts: null\ndomains:\n- domain: beatra.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beatra-ai/security/beatra-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Multi-Modal
- Generation
- Social Data
---
