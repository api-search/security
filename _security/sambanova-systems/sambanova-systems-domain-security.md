---
api_specs:
- filename: sambanova-systems-audio-api-openapi.yml
  format: yaml
  label: SambaNova Systems Audio API
  slug: sambanova-systems-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-audio-api-openapi.yml
- filename: sambanova-systems-chat-completions-api-openapi.yml
  format: yaml
  label: SambaNova Systems Chat completions API
  slug: sambanova-systems-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-chat-completions-api-openapi.yml
- filename: sambanova-systems-completions-api-openapi.yml
  format: yaml
  label: SambaNova Systems Completions API
  slug: sambanova-systems-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-completions-api-openapi.yml
- filename: sambanova-systems-embeddings-api-openapi.yml
  format: yaml
  label: SambaNova Systems Embeddings API
  slug: sambanova-systems-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-embeddings-api-openapi.yml
- filename: sambanova-systems-file-management-api-openapi.yml
  format: yaml
  label: SambaNova Systems File Management API
  slug: sambanova-systems-file-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-file-management-api-openapi.yml
- filename: sambanova-systems-main-agent-api-openapi.yml
  format: yaml
  label: SambaNova Systems Main Agent API
  slug: sambanova-systems-main-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-main-agent-api-openapi.yml
- filename: sambanova-systems-main-agent-interactive-api-openapi.yml
  format: yaml
  label: SambaNova Systems Main Agent Interactive API
  slug: sambanova-systems-main-agent-interactive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-main-agent-interactive-api-openapi.yml
- filename: sambanova-systems-messages-api-openapi.yml
  format: yaml
  label: SambaNova Systems Messages API
  slug: sambanova-systems-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-messages-api-openapi.yml
- filename: sambanova-systems-models-api-openapi.yml
  format: yaml
  label: SambaNova Systems Models API
  slug: sambanova-systems-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-models-api-openapi.yml
- filename: sambanova-systems-responses-api-openapi.yml
  format: yaml
  label: SambaNova Systems Responses API
  slug: sambanova-systems-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-responses-api-openapi.yml
- filename: sambanova-systems-subagents-api-openapi.yml
  format: yaml
  label: SambaNova Systems Subagents API
  slug: sambanova-systems-subagents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-subagents-api-openapi.yml
- filename: sambanova-systems-subagents-interactive-api-openapi.yml
  format: yaml
  label: SambaNova Systems Subagents Interactive API
  slug: sambanova-systems-subagents-interactive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sambanova-systems/openapi/sambanova-systems-subagents-interactive-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: sambanova.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - openai
hosts:
- cert_expires: Feb  7 03:26:06 2027 GMT
  host: sambanova.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 23:04:00 2027 GMT
  host: docs.sambanova.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 23:04:00 2027 GMT
  host: api.sambanova.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SambaNova Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SambaNova Systems, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SambaNova Systems
provider_slug: sambanova-systems
slug: sambanova-systems-domain-security
source_filename: sambanova-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sambanova.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 03:26:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sambanova.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:04:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sambanova.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:04:00 2027 GMT\n  hsts: null\ndomains:\n- domain: sambanova.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/sambanova-systems/security/sambanova-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- LLM
- Inference
- Generative AI
- Agents
- Embeddings
- Platform
- Enterprise
---
