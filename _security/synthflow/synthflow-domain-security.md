---
api_specs:
- filename: synthflow-chat-api-openapi.yml
  format: yaml
  label: Synthflow Chat API
  slug: synthflow-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-chat-api-openapi.yml
- filename: synthflow-contacts-api-openapi.yml
  format: yaml
  label: Synthflow Contacts API
  slug: synthflow-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-contacts-api-openapi.yml
- filename: synthflow-mcp-api-openapi.yml
  format: yaml
  label: Synthflow MCP API
  slug: synthflow-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-mcp-api-openapi.yml
- filename: synthflow-memory-stores-api-openapi.yml
  format: yaml
  label: Synthflow Memory Stores API
  slug: synthflow-memory-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-memory-stores-api-openapi.yml
- filename: synthflow-actions-api-openapi.yml
  format: yaml
  label: Synthflow Actions API
  slug: synthflow-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-actions-api-openapi.yml
- filename: synthflow-analytics-api-openapi.yml
  format: yaml
  label: Synthflow Analytics API
  slug: synthflow-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-analytics-api-openapi.yml
- filename: synthflow-assistants-api-openapi.yml
  format: yaml
  label: Synthflow Assistants API
  slug: synthflow-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-assistants-api-openapi.yml
- filename: synthflow-calls-api-openapi.yml
  format: yaml
  label: Synthflow Calls API
  slug: synthflow-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-calls-api-openapi.yml
- filename: synthflow-knowledge-base-api-openapi.yml
  format: yaml
  label: Synthflow Knowledge Base API
  slug: synthflow-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-knowledge-base-api-openapi.yml
- filename: synthflow-phonebooks-api-openapi.yml
  format: yaml
  label: Synthflow Phonebooks API
  slug: synthflow-phonebooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-phonebooks-api-openapi.yml
- filename: synthflow-simulation-cases-api-openapi.yml
  format: yaml
  label: Synthflow Simulation Cases API
  slug: synthflow-simulation-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-simulation-cases-api-openapi.yml
- filename: synthflow-simulation-scenarios-api-openapi.yml
  format: yaml
  label: Synthflow Simulation Scenarios API
  slug: synthflow-simulation-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-simulation-scenarios-api-openapi.yml
- filename: synthflow-simulation-suites-api-openapi.yml
  format: yaml
  label: Synthflow Simulation Suites API
  slug: synthflow-simulation-suites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-simulation-suites-api-openapi.yml
- filename: synthflow-simulations-api-openapi.yml
  format: yaml
  label: Synthflow Simulations API
  slug: synthflow-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-simulations-api-openapi.yml
- filename: synthflow-subaccounts-api-openapi.yml
  format: yaml
  label: Synthflow Subaccounts API
  slug: synthflow-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-subaccounts-api-openapi.yml
- filename: synthflow-voices-api-openapi.yml
  format: yaml
  label: Synthflow Voices API
  slug: synthflow-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-voices-api-openapi.yml
- filename: synthflow-phone-numbers-api-openapi.yml
  format: yaml
  label: Synthflow Phone Numbers API
  slug: synthflow-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-phone-numbers-api-openapi.yml
- filename: synthflow-webhook-logs-api-openapi.yml
  format: yaml
  label: Synthflow Webhook Logs API
  slug: synthflow-webhook-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthflow/openapi/synthflow-webhook-logs-api-openapi.yml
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
  domain: synthflow.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - globalsign
  - google
  - hubspot
  - microsoft
  - twilio
  - zoom
hosts:
- cert_expires: Feb  9 12:05:13 2027 GMT
  host: synthflow.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  4 13:23:04 2027 GMT
  host: docs.synthflow.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 12:05:13 2027 GMT
  host: api.synthflow.ai
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Synthflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synthflow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Synthflow
provider_slug: synthflow
slug: synthflow-domain-security
source_filename: synthflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: synthflow.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:05:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.synthflow.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 13:23:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.synthflow.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:05:13 2027 GMT\n  hsts: null\ndomains:\n- domain: synthflow.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - globalsign\n  - google\n  - hubspot\n  - microsoft\n\
  \  - twilio\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synthflow/security/synthflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Voice
- Voice Agents
- No-Code
- Telephony
- Phone
- Outbound
- Inbound
- CRM
- Webhook
- Custom Actions
- HIPAA
- SOC 2
- MCP
- Agent Skills
- Conversational AI
- SIP
- Simulation
- Knowledge Base
- Voice AI
---
