---
api_specs:
- filename: contextdb-ai-decisions-api-openapi.yml
  format: yaml
  label: ContextDB Decisions API
  slug: contextdb-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdb-ai/openapi/contextdb-ai-decisions-api-openapi.yml
- filename: contextdb-ai-mcp-api-openapi.yml
  format: yaml
  label: ContextDB MCP API
  slug: contextdb-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdb-ai/openapi/contextdb-ai-mcp-api-openapi.yml
- filename: contextdb-ai-memory-api-openapi.yml
  format: yaml
  label: ContextDB Memory API
  slug: contextdb-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdb-ai/openapi/contextdb-ai-memory-api-openapi.yml
- filename: contextdb-ai-meta-api-openapi.yml
  format: yaml
  label: ContextDB Meta API
  slug: contextdb-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdb-ai/openapi/contextdb-ai-meta-api-openapi.yml
- filename: contextdb-ai-oauth-api-openapi.yml
  format: yaml
  label: ContextDB OAuth API
  slug: contextdb-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdb-ai/openapi/contextdb-ai-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: contextdb.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 08:38:05 2027 GMT
  host: contextdb.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 11:58:54 2027 GMT
  host: api.contextdb.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ContextDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ContextDB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: ContextDB
provider_slug: contextdb-ai
slug: contextdb-ai-domain-security
source_filename: contextdb-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contextdb.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 08:38:05 2027 GMT\n  hsts: false\n- host: api.contextdb.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 11:58:54 2027 GMT\n  hsts: null\ndomains:\n- domain: contextdb.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contextdb-ai/security/contextdb-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Memory
- Customer Data
- Agent Platform
- Context
---
