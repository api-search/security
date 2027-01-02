---
api_specs:
- filename: positron-access-tokens-api-openapi.yml
  format: yaml
  label: Positron Access Tokens API
  slug: positron-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/positron/openapi/positron-access-tokens-api-openapi.yml
- filename: positron-completion-api-openapi.yml
  format: yaml
  label: Positron Completion API
  slug: positron-completion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/positron/openapi/positron-completion-api-openapi.yml
- filename: positron-models-api-openapi.yml
  format: yaml
  label: Positron Models API
  slug: positron-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/positron/openapi/positron-models-api-openapi.yml
- filename: positron-service-nodes-api-openapi.yml
  format: yaml
  label: Positron Service Nodes API
  slug: positron-service-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/positron/openapi/positron-service-nodes-api-openapi.yml
- filename: positron-users-api-openapi.yml
  format: yaml
  label: Positron Users API
  slug: positron-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/positron/openapi/positron-users-api-openapi.yml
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
  domain: positron.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Jan 28 17:11:54 2027 GMT
  host: www.positron.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 13:37:19 2027 GMT
  host: support.positron.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 19:08:47 2027 GMT
  host: api.positron.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Positron Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Positron, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Positron
provider_slug: positron
slug: positron-domain-security
source_filename: positron-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.positron.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:11:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: support.positron.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 13:37:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.positron.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:08:47 2027 GMT\n  hsts: null\ndomains:\n- domain: positron.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/positron/security/positron-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Inference
- Inference Hardware
- AI Accelerators
- LLM
- Transformers
- OpenAI-Compatible
- Machine Learning
- Semiconductors
- Data Center
- Llm Serving
- Model Hosting
---
