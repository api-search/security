---
api_specs:
- filename: afmr-ai-a2a-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry A2a API
  slug: afmr-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-a2a-api-openapi.yml
- filename: afmr-ai-agents-json-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Agents.json API
  slug: afmr-ai-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-agents-json-api-openapi.yml
- filename: afmr-ai-changelog-json-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Changelog.json API
  slug: afmr-ai-changelog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-changelog-json-api-openapi.yml
- filename: afmr-ai-evidence-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Evidence API
  slug: afmr-ai-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-evidence-api-openapi.yml
- filename: afmr-ai-feed-xml-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Feed.xml API
  slug: afmr-ai-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-feed-xml-api-openapi.yml
- filename: afmr-ai-lift-evidence-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Lift Evidence API
  slug: afmr-ai-lift-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-lift-evidence-api-openapi.yml
- filename: afmr-ai-llms-full-txt-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Llms Full.txt API
  slug: afmr-ai-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-llms-full-txt-api-openapi.yml
- filename: afmr-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Llms.txt API
  slug: afmr-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-llms-txt-api-openapi.yml
- filename: afmr-ai-registries-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Registries API
  slug: afmr-ai-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-registries-api-openapi.yml
- filename: afmr-ai-resources-json-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Resources.json API
  slug: afmr-ai-resources-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-resources-json-api-openapi.yml
- filename: afmr-ai-rpc-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Rpc API
  slug: afmr-ai-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-rpc-api-openapi.yml
- filename: afmr-ai-server-json-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Server.json API
  slug: afmr-ai-server-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-server-json-api-openapi.yml
- filename: afmr-ai-sitemap-xml-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Sitemap.xml API
  slug: afmr-ai-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-sitemap-xml-api-openapi.yml
- filename: afmr-ai-standards-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Standards API
  slug: afmr-ai-standards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-standards-api-openapi.yml
- filename: afmr-ai-status-json-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry Status.json API
  slug: afmr-ai-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-status-json-api-openapi.yml
- filename: afmr-ai-well-known-api-openapi.yml
  format: yaml
  label: Agent Failure Mode Registry .well Known API
  slug: afmr-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afmr-ai/openapi/afmr-ai-well-known-api-openapi.yml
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
  domain: afmr.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 17 23:41:43 2027 GMT
  host: afmr.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agent Failure Mode Registry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Failure Mode Registry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Agent Failure Mode Registry
provider_slug: afmr-ai
slug: afmr-ai-domain-security
source_filename: afmr-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: afmr.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:41:43 2027 GMT\n  hsts: false\ndomains:\n- domain: afmr.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/afmr-ai/security/afmr-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Agents
- Agent Governance
- Standards
- Reputation
- Failure Modes
- Discovery
- MCP
- A2A
- Machine-Readable Standards
---
