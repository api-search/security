---
api_specs:
- filename: traceforce-agent-accounts-api-openapi.yml
  format: yaml
  label: Traceforce Agent Accounts API
  slug: traceforce-agent-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-accounts-api-openapi.yml
- filename: traceforce-agent-incidents-api-openapi.yml
  format: yaml
  label: Traceforce Agent Incidents API
  slug: traceforce-agent-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-incidents-api-openapi.yml
- filename: traceforce-agent-instances-api-openapi.yml
  format: yaml
  label: Traceforce Agent Instances API
  slug: traceforce-agent-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-instances-api-openapi.yml
- filename: traceforce-agent-issues-api-openapi.yml
  format: yaml
  label: Traceforce Agent Issues API
  slug: traceforce-agent-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-issues-api-openapi.yml
- filename: traceforce-agents-api-openapi.yml
  format: yaml
  label: Traceforce Agents API
  slug: traceforce-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agents-api-openapi.yml
- filename: traceforce-auth-api-openapi.yml
  format: yaml
  label: Traceforce Auth API
  slug: traceforce-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-auth-api-openapi.yml
- filename: traceforce-devices-api-openapi.yml
  format: yaml
  label: Traceforce Devices API
  slug: traceforce-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-devices-api-openapi.yml
- filename: traceforce-directory-users-api-openapi.yml
  format: yaml
  label: Traceforce Directory Users API
  slug: traceforce-directory-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-directory-users-api-openapi.yml
- filename: traceforce-llm-model-instances-api-openapi.yml
  format: yaml
  label: Traceforce LLM Model Instances API
  slug: traceforce-llm-model-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-llm-model-instances-api-openapi.yml
- filename: traceforce-llm-models-api-openapi.yml
  format: yaml
  label: Traceforce LLM Models API
  slug: traceforce-llm-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-llm-models-api-openapi.yml
- filename: traceforce-mcp-incidents-api-openapi.yml
  format: yaml
  label: Traceforce MCP Incidents API
  slug: traceforce-mcp-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcp-incidents-api-openapi.yml
- filename: traceforce-mcp-instances-api-openapi.yml
  format: yaml
  label: Traceforce MCP Instances API
  slug: traceforce-mcp-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcp-instances-api-openapi.yml
- filename: traceforce-mcp-issues-api-openapi.yml
  format: yaml
  label: Traceforce MCP Issues API
  slug: traceforce-mcp-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcp-issues-api-openapi.yml
- filename: traceforce-mcps-api-openapi.yml
  format: yaml
  label: Traceforce MCPs API
  slug: traceforce-mcps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcps-api-openapi.yml
- filename: traceforce-prompt-injection-findings-api-openapi.yml
  format: yaml
  label: Traceforce Prompt Injection Findings API
  slug: traceforce-prompt-injection-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-prompt-injection-findings-api-openapi.yml
- filename: traceforce-risky-action-findings-api-openapi.yml
  format: yaml
  label: Traceforce Risky Action Findings API
  slug: traceforce-risky-action-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-risky-action-findings-api-openapi.yml
- filename: traceforce-sensitive-data-findings-api-openapi.yml
  format: yaml
  label: Traceforce Sensitive Data Findings API
  slug: traceforce-sensitive-data-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-sensitive-data-findings-api-openapi.yml
- filename: traceforce-user-groups-api-openapi.yml
  format: yaml
  label: Traceforce User Groups API
  slug: traceforce-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-user-groups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: traceforce.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Jan 24 18:54:04 2027 GMT
  host: www.traceforce.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Traceforce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Traceforce, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Traceforce
provider_slug: traceforce
slug: traceforce-domain-security
source_filename: traceforce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.traceforce.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:54:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: traceforce.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traceforce/security/traceforce-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Cybersecurity
- AI Security
- AI Agents
- MCP
- Endpoint Security
- Device Management
- Observability
---
