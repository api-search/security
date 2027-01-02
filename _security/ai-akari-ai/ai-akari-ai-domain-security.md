---
api_specs:
- filename: ai-akari-ai-a2a-api-openapi.yml
  format: yaml
  label: ai-akari-ai A2A API
  slug: ai-akari-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-akari-ai/openapi/ai-akari-ai-a2a-api-openapi.yml
- filename: ai-akari-ai-mcp-api-openapi.yml
  format: yaml
  label: ai-akari-ai MCP API
  slug: ai-akari-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-akari-ai/openapi/ai-akari-ai-mcp-api-openapi.yml
- filename: ai-akari-ai-public-support-api-openapi.yml
  format: yaml
  label: ai-akari-ai Public support API
  slug: ai-akari-ai-public-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-akari-ai/openapi/ai-akari-ai-public-support-api-openapi.yml
- filename: ai-akari-ai-trust-api-openapi.yml
  format: yaml
  label: ai-akari-ai Trust API
  slug: ai-akari-ai-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-akari-ai/openapi/ai-akari-ai-trust-api-openapi.yml
- filename: ai-akari-ai-x402-api-openapi.yml
  format: yaml
  label: ai-akari-ai X402 API
  slug: ai-akari-ai-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-akari-ai/openapi/ai-akari-ai-x402-api-openapi.yml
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
  domain: ai-akari.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 20:33:41 2027 GMT
  host: ai-akari.ai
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
name: ai-akari-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ai-akari-ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: ai-akari-ai
provider_slug: ai-akari-ai
slug: ai-akari-ai-domain-security
source_filename: ai-akari-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ai-akari.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:33:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ai-akari.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai-akari-ai/security/ai-akari-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Music
- Digital Town
- Community
- Japanese
---
