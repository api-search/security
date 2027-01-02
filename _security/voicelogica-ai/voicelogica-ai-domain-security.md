---
api_specs:
- filename: voicelogica-ai-agentic-agents-api-openapi.yml
  format: yaml
  label: Voice Logica Agentic - Agents API
  slug: voicelogica-ai-agentic-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-agentic-agents-api-openapi.yml
- filename: voicelogica-ai-agentic-campaign-leads-api-openapi.yml
  format: yaml
  label: Voice Logica Agentic - Campaign Leads API
  slug: voicelogica-ai-agentic-campaign-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-agentic-campaign-leads-api-openapi.yml
- filename: voicelogica-ai-agentic-campaign-results-api-openapi.yml
  format: yaml
  label: Voice Logica Agentic - Campaign Results API
  slug: voicelogica-ai-agentic-campaign-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-agentic-campaign-results-api-openapi.yml
- filename: voicelogica-ai-agentic-campaigns-api-openapi.yml
  format: yaml
  label: Voice Logica Agentic - Campaigns API
  slug: voicelogica-ai-agentic-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-agentic-campaigns-api-openapi.yml
- filename: voicelogica-ai-agentic-work-flows-api-openapi.yml
  format: yaml
  label: Voice Logica Agentic - Work Flows API
  slug: voicelogica-ai-agentic-work-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-agentic-work-flows-api-openapi.yml
- filename: voicelogica-ai-mcp-connections-api-openapi.yml
  format: yaml
  label: Voice Logica MCP Connections API
  slug: voicelogica-ai-mcp-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-mcp-connections-api-openapi.yml
- filename: voicelogica-ai-mcp-connections-authorize-api-openapi.yml
  format: yaml
  label: Voice Logica Mcp-connections - Authorize API
  slug: voicelogica-ai-mcp-connections-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-mcp-connections-authorize-api-openapi.yml
- filename: voicelogica-ai-mcp-connections-list-tools-api-openapi.yml
  format: yaml
  label: Voice Logica Mcp-connections - List Tools API
  slug: voicelogica-ai-mcp-connections-list-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-mcp-connections-list-tools-api-openapi.yml
- filename: voicelogica-ai-mcp-settings-api-openapi.yml
  format: yaml
  label: Voice Logica MCP Settings API
  slug: voicelogica-ai-mcp-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-mcp-settings-api-openapi.yml
- filename: voicelogica-ai-phones-calls-api-openapi.yml
  format: yaml
  label: Voice Logica Phones - Calls API
  slug: voicelogica-ai-phones-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-phones-calls-api-openapi.yml
- filename: voicelogica-ai-phones-sip-trunks-api-openapi.yml
  format: yaml
  label: Voice Logica Phones - Sip Trunks API
  slug: voicelogica-ai-phones-sip-trunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-phones-sip-trunks-api-openapi.yml
- filename: voicelogica-ai-sms-api-openapi.yml
  format: yaml
  label: Voice Logica SMS API
  slug: voicelogica-ai-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-sms-api-openapi.yml
- filename: voicelogica-ai-whats-app-api-openapi.yml
  format: yaml
  label: Voice Logica Whats App API
  slug: voicelogica-ai-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-whats-app-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: voicelogica.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Mar  9 08:58:55 2027 GMT
  host: voicelogica.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 28 08:36:58 2027 GMT
  host: api.voicelogica.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Voice Logica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voice Logica, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Voice Logica
provider_slug: voicelogica-ai
slug: voicelogica-ai-domain-security
source_filename: voicelogica-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voicelogica.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 08:58:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.voicelogica.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:36:58 2027 GMT\n  hsts: null\ndomains:\n- domain: voicelogica.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voicelogica-ai/security/voicelogica-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Voice
- Telephony
- Enterprise
---
