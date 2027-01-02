---
api_specs:
- filename: langbase-agent-api-openapi.yml
  format: yaml
  label: Langbase Agent API
  slug: langbase-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-agent-api-openapi.yml
- filename: langbase-chunker-api-openapi.yml
  format: yaml
  label: Langbase Chunker API
  slug: langbase-chunker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-chunker-api-openapi.yml
- filename: langbase-embed-api-openapi.yml
  format: yaml
  label: Langbase Embed API
  slug: langbase-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-embed-api-openapi.yml
- filename: langbase-memory-api-openapi.yml
  format: yaml
  label: Langbase Memory API
  slug: langbase-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-memory-api-openapi.yml
- filename: langbase-parser-api-openapi.yml
  format: yaml
  label: Langbase Parser API
  slug: langbase-parser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-parser-api-openapi.yml
- filename: langbase-pipes-api-openapi.yml
  format: yaml
  label: Langbase Pipes API
  slug: langbase-pipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-pipes-api-openapi.yml
- filename: langbase-threads-api-openapi.yml
  format: yaml
  label: Langbase Threads API
  slug: langbase-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-threads-api-openapi.yml
- filename: langbase-tools-api-openapi.yml
  format: yaml
  label: Langbase Tools API
  slug: langbase-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-tools-api-openapi.yml
- filename: langbase-beta-api-openapi.yml
  format: yaml
  label: Langbase Beta API
  slug: langbase-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-beta-api-openapi.yml
- filename: langbase-health-api-openapi.yml
  format: yaml
  label: Langbase Health API
  slug: langbase-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-health-api-openapi.yml
- filename: langbase-images-api-openapi.yml
  format: yaml
  label: Langbase Images API
  slug: langbase-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-images-api-openapi.yml
- filename: langbase-langbase-api-api-openapi.yml
  format: yaml
  label: Langbase Langbase API
  slug: langbase-langbase-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-langbase-api-api-openapi.yml
- filename: langbase-models-api-openapi.yml
  format: yaml
  label: Langbase Models API
  slug: langbase-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-models-api-openapi.yml
- filename: langbase-routes-api-openapi.yml
  format: yaml
  label: Langbase Routes API
  slug: langbase-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-routes-api-openapi.yml
- filename: langbase-traces-api-openapi.yml
  format: yaml
  label: Langbase Traces API
  slug: langbase-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-traces-api-openapi.yml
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
  domain: langbase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 06:47:46 2027 GMT
  host: langbase.com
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
- host: api.langbase.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Langbase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Langbase, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Langbase
provider_slug: langbase
slug: langbase-domain-security
source_filename: langbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: langbase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 06:47:46 2027 GMT\n  hsts: false\n- host: api.langbase.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: langbase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/langbase/security/langbase-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Agents
- RAG
- LLM
- Serverless
---
