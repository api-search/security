---
api_specs:
- filename: mergestorm-ai-account-api-openapi.yml
  format: yaml
  label: Mergestorm Account API
  slug: mergestorm-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-account-api-openapi.yml
- filename: mergestorm-ai-agents-api-openapi.yml
  format: yaml
  label: Mergestorm Agents API
  slug: mergestorm-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-agents-api-openapi.yml
- filename: mergestorm-ai-api-keys-api-openapi.yml
  format: yaml
  label: Mergestorm API keys API
  slug: mergestorm-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-api-keys-api-openapi.yml
- filename: mergestorm-ai-cli-sign-in-api-openapi.yml
  format: yaml
  label: Mergestorm CLI sign-in API
  slug: mergestorm-ai-cli-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-cli-sign-in-api-openapi.yml
- filename: mergestorm-ai-mcp-api-openapi.yml
  format: yaml
  label: Mergestorm MCP API
  slug: mergestorm-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-mcp-api-openapi.yml
- filename: mergestorm-ai-memories-api-openapi.yml
  format: yaml
  label: Mergestorm Memories API
  slug: mergestorm-ai-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-memories-api-openapi.yml
- filename: mergestorm-ai-merge-queue-api-openapi.yml
  format: yaml
  label: Mergestorm Merge queue API
  slug: mergestorm-ai-merge-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-merge-queue-api-openapi.yml
- filename: mergestorm-ai-pull-request-reviews-api-openapi.yml
  format: yaml
  label: Mergestorm Pull request reviews API
  slug: mergestorm-ai-pull-request-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-pull-request-reviews-api-openapi.yml
- filename: mergestorm-ai-pull-requests-and-issues-api-openapi.yml
  format: yaml
  label: Mergestorm Pull requests and issues API
  slug: mergestorm-ai-pull-requests-and-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-pull-requests-and-issues-api-openapi.yml
- filename: mergestorm-ai-reviews-api-openapi.yml
  format: yaml
  label: Mergestorm Reviews API
  slug: mergestorm-ai-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-reviews-api-openapi.yml
- filename: mergestorm-ai-settings-api-openapi.yml
  format: yaml
  label: Mergestorm Settings API
  slug: mergestorm-ai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-settings-api-openapi.yml
- filename: mergestorm-ai-stacks-api-openapi.yml
  format: yaml
  label: Mergestorm Stacks API
  slug: mergestorm-ai-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-stacks-api-openapi.yml
- filename: mergestorm-ai-stormeval-api-openapi.yml
  format: yaml
  label: Mergestorm Storm Eval API
  slug: mergestorm-ai-stormeval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-stormeval-api-openapi.yml
- filename: mergestorm-ai-web-api-openapi.yml
  format: yaml
  label: Mergestorm Web API
  slug: mergestorm-ai-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-web-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mergestorm.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 18:45:17 2027 GMT
  host: mergestorm.ai
  hsts: true
  hsts_max_age: 31536000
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
name: Mergestorm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mergestorm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mergestorm
provider_slug: mergestorm-ai
slug: mergestorm-ai-domain-security
source_filename: mergestorm-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mergestorm.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 18:45:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mergestorm.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mergestorm-ai/security/mergestorm-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Code Review
- AI Agents
- Pull Requests
- Continuous Integration
- Merge Queue
- GitHub
- Model Context Protocol
- Developer Tools
---
