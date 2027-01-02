---
api_specs:
- filename: unify-ai-agent-api-openapi.yml
  format: yaml
  label: Unify Agent API
  slug: unify-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify-ai/openapi/unify-ai-agent-api-openapi.yml
- filename: unify-ai-assistants-api-openapi.yml
  format: yaml
  label: Unify Assistants API
  slug: unify-ai-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify-ai/openapi/unify-ai-assistants-api-openapi.yml
- filename: unify-ai-contexts-api-openapi.yml
  format: yaml
  label: Unify Contexts API
  slug: unify-ai-contexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify-ai/openapi/unify-ai-contexts-api-openapi.yml
- filename: unify-ai-logs-api-openapi.yml
  format: yaml
  label: Unify Logs API
  slug: unify-ai-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify-ai/openapi/unify-ai-logs-api-openapi.yml
- filename: unify-ai-organizations-api-openapi.yml
  format: yaml
  label: Unify Organizations API
  slug: unify-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify-ai/openapi/unify-ai-organizations-api-openapi.yml
- filename: unify-ai-platform-api-openapi.yml
  format: yaml
  label: Unify Platform API
  slug: unify-ai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify-ai/openapi/unify-ai-platform-api-openapi.yml
- filename: unify-ai-projects-api-openapi.yml
  format: yaml
  label: Unify Projects API
  slug: unify-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify-ai/openapi/unify-ai-projects-api-openapi.yml
- filename: unify-ai-spaces-api-openapi.yml
  format: yaml
  label: Unify Spaces API
  slug: unify-ai-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify-ai/openapi/unify-ai-spaces-api-openapi.yml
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
  domain: unify.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 26 20:12:26 2027 GMT
  host: unify.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 06:15:31 2027 GMT
  host: api.unify.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Unify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unify, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Unify
provider_slug: unify-ai
slug: unify-ai-domain-security
source_filename: unify-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unify.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:12:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.unify.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 06:15:31 2027 GMT\n  hsts: null\ndomains:\n- domain: unify.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unify-ai/security/unify-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- LLM
- Artificial Intelligence
- LLM Routing
- Model Gateway
- AI Gateway
- OpenAI
- Anthropic
- Mistral
- Benchmarking
- Model Comparison
- AI Infrastructure
- Machine Learning
---
