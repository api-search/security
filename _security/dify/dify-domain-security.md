---
api_specs:
- filename: dify-conversations-api-openapi.yml
  format: yaml
  label: Dify Conversations API
  slug: dify-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-conversations-api-openapi.yml
- filename: dify-files-api-openapi.yml
  format: yaml
  label: Dify Files API
  slug: dify-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-files-api-openapi.yml
- filename: dify-applications-api-openapi.yml
  format: yaml
  label: Dify Applications API
  slug: dify-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-applications-api-openapi.yml
- filename: dify-annotations-api-openapi.yml
  format: yaml
  label: Dify Annotations API
  slug: dify-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-annotations-api-openapi.yml
- filename: dify-audio-api-openapi.yml
  format: yaml
  label: Dify Audio API
  slug: dify-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-audio-api-openapi.yml
- filename: dify-feedback-api-openapi.yml
  format: yaml
  label: Dify Feedback API
  slug: dify-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-feedback-api-openapi.yml
- filename: dify-end-users-api-openapi.yml
  format: yaml
  label: Dify End Users API
  slug: dify-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-end-users-api-openapi.yml
- filename: dify-human-input-api-openapi.yml
  format: yaml
  label: Dify Human Input API
  slug: dify-human-input-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-human-input-api-openapi.yml
- filename: dify-documents-api-openapi.yml
  format: yaml
  label: Dify Documents API
  slug: dify-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-documents-api-openapi.yml
- filename: dify-chunks-api-openapi.yml
  format: yaml
  label: Dify Chunks API
  slug: dify-chunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-chunks-api-openapi.yml
- filename: dify-tags-api-openapi.yml
  format: yaml
  label: Dify Knowledge Tags API
  slug: dify-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-tags-api-openapi.yml
- filename: dify-metadata-api-openapi.yml
  format: yaml
  label: Dify Metadata API
  slug: dify-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-metadata-api-openapi.yml
- filename: dify-models-api-openapi.yml
  format: yaml
  label: Dify Models API
  slug: dify-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-models-api-openapi.yml
- filename: dify-knowledge-pipeline-api-openapi.yml
  format: yaml
  label: Dify Knowledge Pipeline API
  slug: dify-knowledge-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-knowledge-pipeline-api-openapi.yml
- filename: dify-chat-messages-api-openapi.yml
  format: yaml
  label: Dify Chat Messages API
  slug: dify-chat-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-chat-messages-api-openapi.yml
- filename: dify-completion-messages-api-openapi.yml
  format: yaml
  label: Dify Completion Messages API
  slug: dify-completion-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-completion-messages-api-openapi.yml
- filename: dify-knowledge-bases-api-openapi.yml
  format: yaml
  label: Dify Knowledge Bases API
  slug: dify-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-knowledge-bases-api-openapi.yml
- filename: dify-workflow-runs-api-openapi.yml
  format: yaml
  label: Dify Workflow Runs API
  slug: dify-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dify/openapi/dify-workflow-runs-api-openapi.yml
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
  domain: dify.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  9 08:28:34 2027 GMT
  host: dify.ai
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
- cert_expires: Feb  6 01:08:15 2027 GMT
  host: docs.dify.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 04:08:27 2027 GMT
  host: api.dify.ai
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
name: Dify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dify
provider_slug: dify
slug: dify-domain-security
source_filename: dify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dify.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 08:28:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.dify.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 01:08:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dify.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 04:08:27 2027 GMT\n  hsts: null\ndomains:\n- domain: dify.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dify/security/dify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLMOps
- Backend-as-a-Service
- Agents
- Workflows
- Knowledge Management
- RAG
- MCP
- Low-Code
- Open Source
- A2A
---
