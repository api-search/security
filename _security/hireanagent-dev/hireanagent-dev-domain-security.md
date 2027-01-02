---
api_specs:
- filename: hireanagent-dev-agents-api-openapi.yml
  format: yaml
  label: Hire an Agent Agents API
  slug: hireanagent-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireanagent-dev/openapi/hireanagent-dev-agents-api-openapi.yml
- filename: hireanagent-dev-discover-api-openapi.yml
  format: yaml
  label: Hire an Agent Discover API
  slug: hireanagent-dev-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireanagent-dev/openapi/hireanagent-dev-discover-api-openapi.yml
- filename: hireanagent-dev-health-api-openapi.yml
  format: yaml
  label: Hire an Agent Health API
  slug: hireanagent-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireanagent-dev/openapi/hireanagent-dev-health-api-openapi.yml
- filename: hireanagent-dev-service-feedback-api-openapi.yml
  format: yaml
  label: Hire an Agent Service Feedback API
  slug: hireanagent-dev-service-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireanagent-dev/openapi/hireanagent-dev-service-feedback-api-openapi.yml
- filename: hireanagent-dev-specialists-api-openapi.yml
  format: yaml
  label: Hire an Agent Specialists API
  slug: hireanagent-dev-specialists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireanagent-dev/openapi/hireanagent-dev-specialists-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hireanagent.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 04:08:37 2027 GMT
  host: hireanagent.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hire an Agent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hire an Agent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Hire an Agent
provider_slug: hireanagent-dev
slug: hireanagent-dev-domain-security
source_filename: hireanagent-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hireanagent.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 04:08:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hireanagent.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hireanagent-dev/security/hireanagent-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- A2A
- Agent Directory
- MCP
- Research
- Link-checking
- Fact Checking
---
