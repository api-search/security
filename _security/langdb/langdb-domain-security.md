---
api_specs:
- filename: langdb-analytics-api-openapi.yml
  format: yaml
  label: LangDB Analytics API
  slug: langdb-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdb/openapi/langdb-analytics-api-openapi.yml
- filename: langdb-embeddings-api-openapi.yml
  format: yaml
  label: LangDB Embeddings API
  slug: langdb-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdb/openapi/langdb-embeddings-api-openapi.yml
- filename: langdb-images-api-openapi.yml
  format: yaml
  label: LangDB Images API
  slug: langdb-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdb/openapi/langdb-images-api-openapi.yml
- filename: langdb-models-api-openapi.yml
  format: yaml
  label: LangDB Models API
  slug: langdb-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdb/openapi/langdb-models-api-openapi.yml
- filename: langdb-threads-api-openapi.yml
  format: yaml
  label: LangDB Threads API
  slug: langdb-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdb/openapi/langdb-threads-api-openapi.yml
- filename: langdb-chat-completions-api-openapi.yml
  format: yaml
  label: LangDB Chat Completions API
  slug: langdb-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdb/openapi/langdb-chat-completions-api-openapi.yml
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
  domain: langdb.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 10:30:03 2027 GMT
  host: langdb.ai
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
- cert_expires: Feb 14 07:52:13 2027 GMT
  host: docs.langdb.ai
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
- host: api.us-east-1.langdb.ai
  https: false
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LangDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LangDB, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LangDB
provider_slug: langdb
slug: langdb-domain-security
source_filename: langdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: langdb.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 10:30:03 2027 GMT\n  hsts: false\n- host: docs.langdb.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:52:13 2027 GMT\n  hsts: false\n- host: api.us-east-1.langdb.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: false\ndomains:\n- domain: langdb.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/langdb/security/langdb-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- LLM
- AI Gateway
- Routing
- Governance
- MCP
- Real-Time
---
