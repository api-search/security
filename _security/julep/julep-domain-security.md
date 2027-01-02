---
api_specs:
- filename: julep-agents-api-openapi.yml
  format: yaml
  label: Julep Agents API
  slug: julep-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-agents-api-openapi.yml
- filename: julep-docs-api-openapi.yml
  format: yaml
  label: Julep Docs API
  slug: julep-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-docs-api-openapi.yml
- filename: julep-embed-api-openapi.yml
  format: yaml
  label: Julep Embed API
  slug: julep-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-embed-api-openapi.yml
- filename: julep-executions-api-openapi.yml
  format: yaml
  label: Julep Executions API
  slug: julep-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-executions-api-openapi.yml
- filename: julep-files-api-openapi.yml
  format: yaml
  label: Julep Files API
  slug: julep-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-files-api-openapi.yml
- filename: julep-jobs-api-openapi.yml
  format: yaml
  label: Julep Jobs API
  slug: julep-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-jobs-api-openapi.yml
- filename: julep-projects-api-openapi.yml
  format: yaml
  label: Julep Projects API
  slug: julep-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-projects-api-openapi.yml
- filename: julep-responses-api-openapi.yml
  format: yaml
  label: Julep Responses API
  slug: julep-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-responses-api-openapi.yml
- filename: julep-secrets-api-openapi.yml
  format: yaml
  label: Julep Secrets API
  slug: julep-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-secrets-api-openapi.yml
- filename: julep-sessions-api-openapi.yml
  format: yaml
  label: Julep Sessions API
  slug: julep-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-sessions-api-openapi.yml
- filename: julep-tasks-api-openapi.yml
  format: yaml
  label: Julep Tasks API
  slug: julep-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-tasks-api-openapi.yml
- filename: julep-users-api-openapi.yml
  format: yaml
  label: Julep Users API
  slug: julep-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep/openapi/julep-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: julep.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
  - stripe
hosts:
- cert_expires: Feb 11 08:35:10 2027 GMT
  host: www.julep.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 02:38:13 2027 GMT
  host: docs.julep.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 08:35:10 2027 GMT
  host: api.julep.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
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
name: Julep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Julep, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Julep
provider_slug: julep
slug: julep-domain-security
source_filename: julep-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.julep.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:35:10 2027 GMT\n  hsts: false\n- host: docs.julep.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 02:38:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.julep.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:35:10 2027 GMT\n  hsts: false\ndomains:\n- domain: julep.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/julep/security/julep-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Agents
- LLM
- Agents
- Workflows
- RAG
- Memory
- Orchestration
- Developer Tools
- Open Source
---
