---
api_specs:
- filename: traxy-ai-customer-rest-api-openapi.yml
  format: yaml
  label: traxy Customer REST API
  slug: traxy-ai-customer-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-customer-rest-api-openapi.yml
- filename: traxy-ai-lead-requests-api-openapi.yml
  format: yaml
  label: traxy Lead requests API
  slug: traxy-ai-lead-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-lead-requests-api-openapi.yml
- filename: traxy-ai-mcp-api-openapi.yml
  format: yaml
  label: traxy MCP API
  slug: traxy-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-mcp-api-openapi.yml
- filename: traxy-ai-mcp-oauth-api-openapi.yml
  format: yaml
  label: traxy MCP OAuth API
  slug: traxy-ai-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-mcp-oauth-api-openapi.yml
- filename: traxy-ai-ordinal-audience-analytics-api-openapi.yml
  format: yaml
  label: traxy Ordinal Audience Analytics API
  slug: traxy-ai-ordinal-audience-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-ordinal-audience-analytics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: traxy.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 19:41:55 2027 GMT
  host: traxy.ai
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
name: traxy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for traxy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: traxy
provider_slug: traxy-ai
slug: traxy-ai-domain-security
source_filename: traxy-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traxy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 19:41:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: traxy.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traxy-ai/security/traxy-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Sales
- Lead Generation
- B2B
- LinkedIn
- Outbound
- Prospecting
- MCP
- Artificial Intelligence
---
