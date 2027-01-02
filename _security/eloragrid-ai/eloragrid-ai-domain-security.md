---
api_specs:
- filename: eloragrid-ai-mcp-api-openapi.yml
  format: yaml
  label: Elora MCP
  slug: elora-mcp
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-mcp-api-openapi.yml
- filename: eloragrid-ai-agent-keys-api-openapi.yml
  format: yaml
  label: Elora Grid Agent Keys API
  slug: eloragrid-ai-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-agent-keys-api-openapi.yml
- filename: eloragrid-ai-allowance-api-openapi.yml
  format: yaml
  label: Elora Grid Allowance API
  slug: eloragrid-ai-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-allowance-api-openapi.yml
- filename: eloragrid-ai-artifacts-api-openapi.yml
  format: yaml
  label: Elora Grid Artifacts API
  slug: eloragrid-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-artifacts-api-openapi.yml
- filename: eloragrid-ai-cables-api-openapi.yml
  format: yaml
  label: Elora Grid Cables API
  slug: eloragrid-ai-cables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-cables-api-openapi.yml
- filename: eloragrid-ai-capabilities-api-openapi.yml
  format: yaml
  label: Elora Grid Capabilities API
  slug: eloragrid-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-capabilities-api-openapi.yml
- filename: eloragrid-ai-deliveries-api-openapi.yml
  format: yaml
  label: Elora Grid Deliveries API
  slug: eloragrid-ai-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-deliveries-api-openapi.yml
- filename: eloragrid-ai-documents-api-openapi.yml
  format: yaml
  label: Elora Grid Documents API
  slug: eloragrid-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-documents-api-openapi.yml
- filename: eloragrid-ai-items-api-openapi.yml
  format: yaml
  label: Elora Grid Items API
  slug: eloragrid-ai-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-items-api-openapi.yml
- filename: eloragrid-ai-tools-api-openapi.yml
  format: yaml
  label: Elora Grid Tools API
  slug: eloragrid-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-tools-api-openapi.yml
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
  domain: eloragrid.ai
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
- cert_expires: Mar 13 01:50:02 2027 GMT
  host: eloragrid.ai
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
name: Elora Grid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elora Grid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Elora Grid
provider_slug: eloragrid-ai
slug: eloragrid-ai-domain-security
source_filename: eloragrid-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eloragrid.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 01:50:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: eloragrid.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eloragrid-ai/security/eloragrid-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Electrical Engineering
- CAD
- Engineering Drawings
- Energy
- AI Drafting
- Equipment Data
- MCP
- Agent-Native
---
