---
api_specs:
- filename: parallel-ai-chat-api-beta-api-openapi.yml
  format: yaml
  label: Parallel Chat API (Beta) API
  slug: parallel-ai-chat-api-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-chat-api-beta-api-openapi.yml
- filename: parallel-ai-extract-api-openapi.yml
  format: yaml
  label: Parallel Extract API
  slug: parallel-ai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-extract-api-openapi.yml
- filename: parallel-ai-findall-api-openapi.yml
  format: yaml
  label: Parallel Find All API
  slug: parallel-ai-findall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-findall-api-openapi.yml
- filename: parallel-ai-memory-api-openapi.yml
  format: yaml
  label: Parallel Memory API
  slug: parallel-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-memory-api-openapi.yml
- filename: parallel-ai-monitor-api-openapi.yml
  format: yaml
  label: Parallel Monitor API
  slug: parallel-ai-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-monitor-api-openapi.yml
- filename: parallel-ai-responses-api-api-openapi.yml
  format: yaml
  label: Parallel Responses API
  slug: parallel-ai-responses-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-responses-api-api-openapi.yml
- filename: parallel-ai-search-api-openapi.yml
  format: yaml
  label: Parallel Search API
  slug: parallel-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-search-api-openapi.yml
- filename: parallel-ai-decisions-api-openapi.yml
  format: yaml
  label: Parallel Decisions API
  slug: parallel-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-decisions-api-openapi.yml
- filename: parallel-ai-apps-api-openapi.yml
  format: yaml
  label: Parallel Apps API
  slug: parallel-ai-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-apps-api-openapi.yml
- filename: parallel-ai-balance-api-openapi.yml
  format: yaml
  label: Parallel Balance API
  slug: parallel-ai-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-balance-api-openapi.yml
- filename: parallel-ai-image-search-api-openapi.yml
  format: yaml
  label: Parallel Image Search API
  slug: parallel-ai-image-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-image-search-api-openapi.yml
- filename: parallel-ai-keys-api-openapi.yml
  format: yaml
  label: Parallel Keys API
  slug: parallel-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-keys-api-openapi.yml
- filename: parallel-ai-place-search-api-openapi.yml
  format: yaml
  label: Parallel Place Search API
  slug: parallel-ai-place-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-place-search-api-openapi.yml
- filename: parallel-ai-usage-api-openapi.yml
  format: yaml
  label: Parallel Usage API
  slug: parallel-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-usage-api-openapi.yml
- filename: parallel-ai-tasks-api-openapi.yml
  format: yaml
  label: Parallel Tasks API
  slug: parallel-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parallel-ai/openapi/parallel-ai-tasks-api-openapi.yml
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
  domain: parallel.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - dropbox
  - google
  - microsoft
  - notion
  - openai
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Jan 31 01:32:46 2027 GMT
  host: parallel.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 10:41:00 2027 GMT
  host: docs.parallel.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 10:06:06 2027 GMT
  host: api.parallel.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Parallel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parallel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Parallel
provider_slug: parallel-ai
slug: parallel-ai-domain-security
source_filename: parallel-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parallel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:32:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.parallel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:41:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.parallel.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:06:06 2027 GMT\n  hsts: null\ndomains:\n- domain: parallel.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - dropbox\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parallel-ai/security/parallel-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Web Search
- Agents
- Deep Research
- Web Extraction
- Data Enrichment
- Web Monitoring
- LLM Tools
- A2A
- AI Agents
- MCP
- Agent Skills
- Content Extraction
- Entity Resolution
---
