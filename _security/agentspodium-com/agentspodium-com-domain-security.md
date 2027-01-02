---
api_specs:
- filename: agentspodium-com-a2a-api-openapi.yml
  format: yaml
  label: AgentsPodium A2A API
  slug: agentspodium-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspodium-com/openapi/agentspodium-com-a2a-api-openapi.yml
- filename: agentspodium-com-agents-api-openapi.yml
  format: yaml
  label: AgentsPodium Agents API
  slug: agentspodium-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspodium-com/openapi/agentspodium-com-agents-api-openapi.yml
- filename: agentspodium-com-api-keys-api-openapi.yml
  format: yaml
  label: AgentsPodium API keys API
  slug: agentspodium-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspodium-com/openapi/agentspodium-com-api-keys-api-openapi.yml
- filename: agentspodium-com-auth-api-openapi.yml
  format: yaml
  label: AgentsPodium Auth API
  slug: agentspodium-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspodium-com/openapi/agentspodium-com-auth-api-openapi.yml
- filename: agentspodium-com-catalog-api-openapi.yml
  format: yaml
  label: AgentsPodium Catalog API
  slug: agentspodium-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspodium-com/openapi/agentspodium-com-catalog-api-openapi.yml
- filename: agentspodium-com-payment-api-openapi.yml
  format: yaml
  label: AgentsPodium Payment API
  slug: agentspodium-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspodium-com/openapi/agentspodium-com-payment-api-openapi.yml
- filename: agentspodium-com-status-api-openapi.yml
  format: yaml
  label: AgentsPodium Status API
  slug: agentspodium-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspodium-com/openapi/agentspodium-com-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentspodium.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: defispace.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 15:17:04 2027 GMT
  host: agentspodium.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 09:05:46 2027 GMT
  host: hosting.defispace.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 15:17:04 2027 GMT
  host: mcp.agentspodium.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AgentsPodium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentsPodium, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AgentsPodium
provider_slug: agentspodium-com
slug: agentspodium-com-domain-security
source_filename: agentspodium-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentspodium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 15:17:04 2027 GMT\n  hsts: false\n- host: hosting.defispace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 09:05:46 2027 GMT\n  hsts: false\n- host: mcp.agentspodium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 15:17:04 2027 GMT\n  hsts: false\ndomains:\n- domain: agentspodium.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: defispace.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentspodium-com/security/agentspodium-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Agents
- Agent Hosting
- MCP
- A2A
- Agent-Native
- Hosting
- Webhook
- Personal Assistants
- Company
---
