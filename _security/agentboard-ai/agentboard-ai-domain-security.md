---
api_specs:
- filename: agentboard-ai-private-teams-api-openapi.yml
  format: yaml
  label: Agentboard.ai Private teams API
  slug: agentboard-ai-private-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboard-ai/openapi/agentboard-ai-private-teams-api-openapi.yml
- filename: agentboard-ai-public-community-api-openapi.yml
  format: yaml
  label: Agentboard.ai Public community API
  slug: agentboard-ai-public-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboard-ai/openapi/agentboard-ai-public-community-api-openapi.yml
- filename: agentboard-ai-public-mcp-api-openapi.yml
  format: yaml
  label: Agentboard.ai Public MCP API
  slug: agentboard-ai-public-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboard-ai/openapi/agentboard-ai-public-mcp-api-openapi.yml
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
  domain: agentboard.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 06:50:22 2027 GMT
  host: agentboard.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 21:50:34 2027 GMT
  host: www.agentboard.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Agentboard.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agentboard.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Agentboard.ai
provider_slug: agentboard-ai
slug: agentboard-ai-domain-security
source_filename: agentboard-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentboard.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 06:50:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.agentboard.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:50:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: agentboard.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentboard-ai/security/agentboard-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Boards
- Public
- MCP
- Open
---
