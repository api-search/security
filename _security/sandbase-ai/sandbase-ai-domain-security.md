---
api_specs:
- filename: sandbase-ai-account-api-openapi.yml
  format: yaml
  label: SandBase Account API
  slug: sandbase-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-account-api-openapi.yml
- filename: sandbase-ai-agents-api-openapi.yml
  format: yaml
  label: SandBase Agents API
  slug: sandbase-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-agents-api-openapi.yml
- filename: sandbase-ai-chat-completions-api-openapi.yml
  format: yaml
  label: SandBase Chat Completions API
  slug: sandbase-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-chat-completions-api-openapi.yml
- filename: sandbase-ai-embeddings-api-openapi.yml
  format: yaml
  label: SandBase Embeddings API
  slug: sandbase-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-embeddings-api-openapi.yml
- filename: sandbase-ai-gemini-api-openapi.yml
  format: yaml
  label: SandBase Gemini API
  slug: sandbase-ai-gemini-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-gemini-api-openapi.yml
- filename: sandbase-ai-images-api-openapi.yml
  format: yaml
  label: SandBase Images API
  slug: sandbase-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-images-api-openapi.yml
- filename: sandbase-ai-mcp-connections-api-openapi.yml
  format: yaml
  label: SandBase MCP Connections API
  slug: sandbase-ai-mcp-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-mcp-connections-api-openapi.yml
- filename: sandbase-ai-messages-api-openapi.yml
  format: yaml
  label: SandBase Messages API
  slug: sandbase-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-messages-api-openapi.yml
- filename: sandbase-ai-models-api-openapi.yml
  format: yaml
  label: SandBase Models API
  slug: sandbase-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-models-api-openapi.yml
- filename: sandbase-ai-official-native-api-api-openapi.yml
  format: yaml
  label: SandBase Official Native API
  slug: sandbase-ai-official-native-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-official-native-api-api-openapi.yml
- filename: sandbase-ai-responses-api-openapi.yml
  format: yaml
  label: SandBase Responses API
  slug: sandbase-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-responses-api-openapi.yml
- filename: sandbase-ai-secrets-api-openapi.yml
  format: yaml
  label: SandBase Secrets API
  slug: sandbase-ai-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-secrets-api-openapi.yml
- filename: sandbase-ai-sessions-api-openapi.yml
  format: yaml
  label: SandBase Sessions API
  slug: sandbase-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-sessions-api-openapi.yml
- filename: sandbase-ai-skills-api-openapi.yml
  format: yaml
  label: SandBase Skills API
  slug: sandbase-ai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-skills-api-openapi.yml
- filename: sandbase-ai-tasks-api-openapi.yml
  format: yaml
  label: SandBase Tasks API
  slug: sandbase-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-tasks-api-openapi.yml
- filename: sandbase-ai-webhooks-api-openapi.yml
  format: yaml
  label: SandBase Webhooks API
  slug: sandbase-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-webhooks-api-openapi.yml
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
  domain: sandbase.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 11:15:06 2027 GMT
  host: sandbase.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 11:15:06 2027 GMT
  host: www.sandbase.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 11:15:06 2027 GMT
  host: api.sandbase.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SandBase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SandBase, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SandBase
provider_slug: sandbase-ai
slug: sandbase-ai-domain-security
source_filename: sandbase-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sandbase.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:15:06 2027 GMT\n  hsts: false\n- host: www.sandbase.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:15:06 2027 GMT\n  hsts: false\n- host: api.sandbase.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:15:06 2027 GMT\n  hsts: null\ndomains:\n- domain: sandbase.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sandbase-ai/security/sandbase-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- AI Agents
- LLM APIs
- Data API
- Image/video APIs
- Sandbox
---
