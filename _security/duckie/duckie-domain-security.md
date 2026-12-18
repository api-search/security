---
api_specs:
- filename: duckie-agents-api-openapi.yml
  format: yaml
  label: Duckie Agents API
  slug: duckie-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-agents-api-openapi.yml
- filename: duckie-guardrails-api-openapi.yml
  format: yaml
  label: Duckie Guardrails API
  slug: duckie-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-guardrails-api-openapi.yml
- filename: duckie-guidelines-api-openapi.yml
  format: yaml
  label: Duckie Guidelines API
  slug: duckie-guidelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-guidelines-api-openapi.yml
- filename: duckie-runbooks-api-openapi.yml
  format: yaml
  label: Duckie Runbooks API
  slug: duckie-runbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-runbooks-api-openapi.yml
- filename: duckie-runs-api-openapi.yml
  format: yaml
  label: Duckie Runs API
  slug: duckie-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-runs-api-openapi.yml
- filename: duckie-tools-api-openapi.yml
  format: yaml
  label: Duckie Tools API
  slug: duckie-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-tools-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: duckie.ai
  spf: true
hosts:
- cert_expires: Feb 25 13:58:41 2027 GMT
  host: duckie.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Duckie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Duckie, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Duckie
provider_slug: duckie
slug: duckie-domain-security
source_filename: duckie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: duckie.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:58:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: duckie.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/duckie/security/duckie-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Customer Support
- Help Desk
- MCP
- Automation
---
