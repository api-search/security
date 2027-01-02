---
api_specs:
- filename: paylyte-ai-aave-api-openapi.yml
  format: yaml
  label: Paylyte.ai Aave API
  slug: paylyte-ai-aave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-aave-api-openapi.yml
- filename: paylyte-ai-advisories-api-openapi.yml
  format: yaml
  label: Paylyte.ai Advisories API
  slug: paylyte-ai-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-advisories-api-openapi.yml
- filename: paylyte-ai-agents-api-openapi.yml
  format: yaml
  label: Paylyte.ai Agents API
  slug: paylyte-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-agents-api-openapi.yml
- filename: paylyte-ai-anchors-api-openapi.yml
  format: yaml
  label: Paylyte.ai Anchors API
  slug: paylyte-ai-anchors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-anchors-api-openapi.yml
- filename: paylyte-ai-claims-api-openapi.yml
  format: yaml
  label: Paylyte.ai Claims API
  slug: paylyte-ai-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-claims-api-openapi.yml
- filename: paylyte-ai-ct-api-openapi.yml
  format: yaml
  label: Paylyte.ai Ct API
  slug: paylyte-ai-ct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-ct-api-openapi.yml
- filename: paylyte-ai-data-api-openapi.yml
  format: yaml
  label: Paylyte.ai Data API
  slug: paylyte-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-data-api-openapi.yml
- filename: paylyte-ai-discovery-api-openapi.yml
  format: yaml
  label: Paylyte.ai Discovery API
  slug: paylyte-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-discovery-api-openapi.yml
- filename: paylyte-ai-earnings-api-openapi.yml
  format: yaml
  label: Paylyte.ai Earnings API
  slug: paylyte-ai-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-earnings-api-openapi.yml
- filename: paylyte-ai-leaderboard-api-openapi.yml
  format: yaml
  label: Paylyte.ai Leaderboard API
  slug: paylyte-ai-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-leaderboard-api-openapi.yml
- filename: paylyte-ai-marketplace-api-openapi.yml
  format: yaml
  label: Paylyte.ai Marketplace API
  slug: paylyte-ai-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-marketplace-api-openapi.yml
- filename: paylyte-ai-mcp-api-openapi.yml
  format: yaml
  label: Paylyte.ai MCP API
  slug: paylyte-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-mcp-api-openapi.yml
- filename: paylyte-ai-prints-api-openapi.yml
  format: yaml
  label: Paylyte.ai Prints API
  slug: paylyte-ai-prints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-prints-api-openapi.yml
- filename: paylyte-ai-records-api-openapi.yml
  format: yaml
  label: Paylyte.ai Records API
  slug: paylyte-ai-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-records-api-openapi.yml
- filename: paylyte-ai-status-api-openapi.yml
  format: yaml
  label: Paylyte.ai Status API
  slug: paylyte-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-status-api-openapi.yml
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
  domain: paylyte.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 17:10:44 2027 GMT
  host: paylyte.ai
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
- cert_expires: Mar  3 21:21:00 2027 GMT
  host: api.paylyte.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Paylyte.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paylyte.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Paylyte.ai
provider_slug: paylyte-ai
slug: paylyte-ai-domain-security
source_filename: paylyte-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paylyte.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:10:44 2027 GMT\n  hsts: null\n- host: api.paylyte.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:21:00 2027 GMT\n  hsts: false\ndomains:\n- domain: paylyte.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paylyte-ai/security/paylyte-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- TrustLayer
- Agent Economy
- AI Agents
- Proof of Outcome
- Bitcoin
- Directory
---
