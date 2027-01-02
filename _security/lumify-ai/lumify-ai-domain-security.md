---
api_specs:
- filename: lumify-ai-admin-api-openapi.yml
  format: yaml
  label: lumify-ai Admin API
  slug: lumify-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-admin-api-openapi.yml
- filename: lumify-ai-agent-api-openapi.yml
  format: yaml
  label: lumify-ai Agent API
  slug: lumify-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-agent-api-openapi.yml
- filename: lumify-ai-app-api-openapi.yml
  format: yaml
  label: lumify-ai App API
  slug: lumify-ai-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-app-api-openapi.yml
- filename: lumify-ai-auth-api-openapi.yml
  format: yaml
  label: lumify-ai Auth API
  slug: lumify-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-auth-api-openapi.yml
- filename: lumify-ai-events-api-openapi.yml
  format: yaml
  label: lumify-ai Events API
  slug: lumify-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-events-api-openapi.yml
- filename: lumify-ai-grade-api-openapi.yml
  format: yaml
  label: lumify-ai Grade API
  slug: lumify-ai-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-grade-api-openapi.yml
- filename: lumify-ai-health-api-openapi.yml
  format: yaml
  label: lumify-ai Health API
  slug: lumify-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-health-api-openapi.yml
- filename: lumify-ai-mcp-api-openapi.yml
  format: yaml
  label: lumify-ai MCP API
  slug: lumify-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-mcp-api-openapi.yml
- filename: lumify-ai-oauth-api-openapi.yml
  format: yaml
  label: lumify-ai OAuth API
  slug: lumify-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-oauth-api-openapi.yml
- filename: lumify-ai-players-api-openapi.yml
  format: yaml
  label: lumify-ai Players API
  slug: lumify-ai-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-players-api-openapi.yml
- filename: lumify-ai-public-api-openapi.yml
  format: yaml
  label: lumify-ai Public API
  slug: lumify-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-public-api-openapi.yml
- filename: lumify-ai-resolve-api-openapi.yml
  format: yaml
  label: lumify-ai Resolve API
  slug: lumify-ai-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-resolve-api-openapi.yml
- filename: lumify-ai-sports-api-openapi.yml
  format: yaml
  label: lumify-ai Sports API
  slug: lumify-ai-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-sports-api-openapi.yml
- filename: lumify-ai-teams-api-openapi.yml
  format: yaml
  label: lumify-ai Teams API
  slug: lumify-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-teams-api-openapi.yml
- filename: lumify-ai-trial-api-openapi.yml
  format: yaml
  label: lumify-ai Trial API
  slug: lumify-ai-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-trial-api-openapi.yml
- filename: lumify-ai-webhooks-api-openapi.yml
  format: yaml
  label: lumify-ai Webhooks API
  slug: lumify-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-webhooks-api-openapi.yml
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
  domain: lumify.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 04:25:51 2027 GMT
  host: lumify.ai
  hsts: null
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
name: lumify-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lumify-ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: lumify-ai
provider_slug: lumify-ai
slug: lumify-ai-domain-security
source_filename: lumify-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lumify.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 04:25:51 2027 GMT\n  hsts: null\ndomains:\n- domain: lumify.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumify-ai/security/lumify-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Sports
- Artificial Intelligence
- Real-Time
- Betting
---
