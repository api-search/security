---
api_specs:
- filename: machinelibrary-ai-documents-api-openapi.yml
  format: yaml
  label: Space Frontiers Documents API
  slug: machinelibrary-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinelibrary-ai/openapi/machinelibrary-ai-documents-api-openapi.yml
- filename: machinelibrary-ai-payments-api-openapi.yml
  format: yaml
  label: Space Frontiers Payments API
  slug: machinelibrary-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinelibrary-ai/openapi/machinelibrary-ai-payments-api-openapi.yml
- filename: machinelibrary-ai-raw-document-downloads-api-openapi.yml
  format: yaml
  label: Space Frontiers Raw document downloads API
  slug: machinelibrary-ai-raw-document-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinelibrary-ai/openapi/machinelibrary-ai-raw-document-downloads-api-openapi.yml
- filename: machinelibrary-ai-recognition-api-openapi.yml
  format: yaml
  label: Space Frontiers Recognition API
  slug: machinelibrary-ai-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinelibrary-ai/openapi/machinelibrary-ai-recognition-api-openapi.yml
- filename: machinelibrary-ai-search-api-openapi.yml
  format: yaml
  label: Space Frontiers Search API
  slug: machinelibrary-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinelibrary-ai/openapi/machinelibrary-ai-search-api-openapi.yml
- filename: machinelibrary-ai-conversations-api-openapi.yml
  format: yaml
  label: Space Frontiers Conversations API
  slug: machinelibrary-ai-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinelibrary-ai/openapi/machinelibrary-ai-conversations-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: machinelibrary.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 08:56:22 2027 GMT
  host: machinelibrary.ai
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  8 08:56:22 2027 GMT
  host: mcp.machinelibrary.ai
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
- cert_expires: Feb  8 08:56:22 2027 GMT
  host: api.machinelibrary.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Space Frontiers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Space Frontiers, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Space Frontiers
provider_slug: machinelibrary-ai
slug: machinelibrary-ai-domain-security
source_filename: machinelibrary-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: machinelibrary.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:56:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: mcp.machinelibrary.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:56:22 2027 GMT\n  hsts: null\n- host: api.machinelibrary.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:56:22 2027 GMT\n  hsts: null\ndomains:\n- domain: machinelibrary.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/machinelibrary-ai/security/machinelibrary-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Research
- Scholarly Search
- Full-Text Search
- Retrieval
- RAG
- Patents
- Documents
- OCR
- Document Recognition
- MCP
- A2A
- Agent-Native
- AI Agents
- Data
- Search
---
