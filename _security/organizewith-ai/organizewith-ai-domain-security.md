---
api_specs:
- filename: organizewith-ai-assets-api-openapi.yml
  format: yaml
  label: Organize with AI Assets API
  slug: organizewith-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizewith-ai/openapi/organizewith-ai-assets-api-openapi.yml
- filename: organizewith-ai-health-api-openapi.yml
  format: yaml
  label: Organize with AI Health API
  slug: organizewith-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizewith-ai/openapi/organizewith-ai-health-api-openapi.yml
- filename: organizewith-ai-mcp-api-openapi.yml
  format: yaml
  label: Organize with AI MCP API
  slug: organizewith-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizewith-ai/openapi/organizewith-ai-mcp-api-openapi.yml
- filename: organizewith-ai-well-known-api-openapi.yml
  format: yaml
  label: Organize with AI .well Known API
  slug: organizewith-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizewith-ai/openapi/organizewith-ai-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: organizewith.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 09:09:34 2027 GMT
  host: organizewith.ai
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
- cert_expires: Jan 28 08:51:56 2027 GMT
  host: index.organizewith.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Organize with AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Organize with AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Organize with AI
provider_slug: organizewith-ai
slug: organizewith-ai-domain-security
source_filename: organizewith-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: organizewith.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 09:09:34 2027 GMT\n  hsts: false\n- host: index.organizewith.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 08:51:56 2027 GMT\n  hsts: null\ndomains:\n- domain: organizewith.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/organizewith-ai/security/organizewith-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Photo Organization
- video organization
- AI Search
- cloud indexing
- MCP integration
- OneDrive integration
- Apple Photos integration
---
