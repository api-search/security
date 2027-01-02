---
api_specs:
- filename: suedeai-ai-a2a-api-openapi.yml
  format: yaml
  label: Suede A2a API
  slug: suedeai-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-a2a-api-openapi.yml
- filename: suedeai-ai-agents-api-openapi.yml
  format: yaml
  label: Suede Agents API
  slug: suedeai-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-agents-api-openapi.yml
- filename: suedeai-ai-ap2-api-openapi.yml
  format: yaml
  label: Suede Ap2 API
  slug: suedeai-ai-ap2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-ap2-api-openapi.yml
- filename: suedeai-ai-catalog-api-openapi.yml
  format: yaml
  label: Suede Catalog API
  slug: suedeai-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-catalog-api-openapi.yml
- filename: suedeai-ai-mcp-api-openapi.yml
  format: yaml
  label: Suede MCP API
  slug: suedeai-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-mcp-api-openapi.yml
- filename: suedeai-ai-services-api-openapi.yml
  format: yaml
  label: Suede Services API
  slug: suedeai-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-services-api-openapi.yml
- filename: suedeai-ai-suedelabs-api-openapi.yml
  format: yaml
  label: Suede Suede Labs API
  slug: suedeai-ai-suedelabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-suedelabs-api-openapi.yml
- filename: suedeai-ai-well-known-api-openapi.yml
  format: yaml
  label: Suede .well Known API
  slug: suedeai-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-well-known-api-openapi.yml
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
  domain: suedeai.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Jan 30 20:54:01 2027 GMT
  host: suedeai.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 07:10:20 2027 GMT
  host: app.suedeai.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 21:26:36 2027 GMT
  host: agents.suedeai.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Suede Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suede, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Suede
provider_slug: suedeai-ai
slug: suedeai-ai-domain-security
source_filename: suedeai-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suedeai.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 20:54:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.suedeai.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 07:10:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: agents.suedeai.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:26:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: suedeai.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/suedeai-ai/security/suedeai-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Engineering
- Digital Marketing
- White‑Label Platforms
- Search Optimization
- Business Automation
- Agency Services
---
