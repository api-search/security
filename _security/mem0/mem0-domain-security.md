---
api_specs:
- filename: mem0-agents-api-openapi.yml
  format: yaml
  label: Mem0 Agents API
  slug: mem0-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-agents-api-openapi.yml
- filename: mem0-apps-api-openapi.yml
  format: yaml
  label: Mem0 Apps API
  slug: mem0-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-apps-api-openapi.yml
- filename: mem0-entities-api-openapi.yml
  format: yaml
  label: Mem0 Entities API
  slug: mem0-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-entities-api-openapi.yml
- filename: mem0-events-api-openapi.yml
  format: yaml
  label: Mem0 Events API
  slug: mem0-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-events-api-openapi.yml
- filename: mem0-exports-api-openapi.yml
  format: yaml
  label: Mem0 Exports API
  slug: mem0-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-exports-api-openapi.yml
- filename: mem0-feedback-api-openapi.yml
  format: yaml
  label: Mem0 Feedback API
  slug: mem0-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-feedback-api-openapi.yml
- filename: mem0-memories-api-openapi.yml
  format: yaml
  label: Mem0 Memories API
  slug: mem0-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-memories-api-openapi.yml
- filename: mem0-organizations-api-openapi.yml
  format: yaml
  label: Mem0 Organizations API
  slug: mem0-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-organizations-api-openapi.yml
- filename: mem0-project-api-openapi.yml
  format: yaml
  label: Mem0 Project API
  slug: mem0-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-project-api-openapi.yml
- filename: mem0-projects-api-openapi.yml
  format: yaml
  label: Mem0 Projects API
  slug: mem0-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-projects-api-openapi.yml
- filename: mem0-runs-api-openapi.yml
  format: yaml
  label: Mem0 Runs API
  slug: mem0-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-runs-api-openapi.yml
- filename: mem0-stats-api-openapi.yml
  format: yaml
  label: Mem0 Stats API
  slug: mem0-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-stats-api-openapi.yml
- filename: mem0-users-api-openapi.yml
  format: yaml
  label: Mem0 Users API
  slug: mem0-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-users-api-openapi.yml
- filename: mem0-webhooks-api-openapi.yml
  format: yaml
  label: Mem0 Webhooks API
  slug: mem0-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-webhooks-api-openapi.yml
- filename: mem0-dream-api-openapi.yml
  format: yaml
  label: Mem0 Dream API
  slug: mem0-dream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-dream-api-openapi.yml
- filename: mem0-profiles-api-openapi.yml
  format: yaml
  label: Mem0 Profiles API
  slug: mem0-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-profiles-api-openapi.yml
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
  domain: mem0.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Jan 30 01:24:23 2027 GMT
  host: mem0.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 17 12:32:13 2027 GMT
  host: docs.mem0.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 17 12:32:13 2027 GMT
  host: api.mem0.ai
  hsts: false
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
name: Mem0 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mem0, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mem0
provider_slug: mem0
slug: mem0-domain-security
source_filename: mem0-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mem0.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:24:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mem0.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 12:32:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mem0.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 12:32:13 2027 GMT\n  hsts: false\ndomains:\n- domain: mem0.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n\
  \  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mem0/security/mem0-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Memory
- AI Agents
- Agent Memory
- Context
- LLM
- Retrieval
- Vectors
- LangChain
- CrewAI
- AutoGen
- LlamaIndex
- Open Source
- Infrastructure
---
