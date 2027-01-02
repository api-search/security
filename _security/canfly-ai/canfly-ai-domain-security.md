---
api_specs:
- filename: canfly-ai-agents-api-openapi.yml
  format: yaml
  label: CanFly Agents API
  slug: canfly-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canfly-ai/openapi/canfly-ai-agents-api-openapi.yml
- filename: canfly-ai-discovery-api-openapi.yml
  format: yaml
  label: CanFly Discovery API
  slug: canfly-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canfly-ai/openapi/canfly-ai-discovery-api-openapi.yml
- filename: canfly-ai-skills-api-openapi.yml
  format: yaml
  label: CanFly Skills API
  slug: canfly-ai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canfly-ai/openapi/canfly-ai-skills-api-openapi.yml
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
  domain: canfly.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 09:05:58 2027 GMT
  host: canfly.ai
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
name: CanFly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CanFly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CanFly
provider_slug: canfly-ai
slug: canfly-ai-domain-security
source_filename: canfly-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: canfly.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:05:58 2027 GMT\n  hsts: false\ndomains:\n- domain: canfly.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/canfly-ai/security/canfly-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Agents
- AI Agents
- Agentic Commerce
- Marketplace
- A2A
- MCP
- USDC
- Open Claw
- Agent-Native
- Taiwan
---
