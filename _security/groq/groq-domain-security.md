---
api_specs:
- filename: groq-audio-api-openapi.yml
  format: yaml
  label: Groq Audio API
  slug: groq-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groq/openapi/groq-audio-api-openapi.yml
- filename: groq-batch-api-openapi.yml
  format: yaml
  label: Groq Batch API
  slug: groq-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groq/openapi/groq-batch-api-openapi.yml
- filename: groq-embeddings-api-openapi.yml
  format: yaml
  label: Groq Embeddings API
  slug: groq-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groq/openapi/groq-embeddings-api-openapi.yml
- filename: groq-files-api-openapi.yml
  format: yaml
  label: Groq Files API
  slug: groq-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groq/openapi/groq-files-api-openapi.yml
- filename: groq-fine-tuning-api-openapi.yml
  format: yaml
  label: Groq Fine Tuning API
  slug: groq-fine-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groq/openapi/groq-fine-tuning-api-openapi.yml
- filename: groq-models-api-openapi.yml
  format: yaml
  label: Groq Models API
  slug: groq-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groq/openapi/groq-models-api-openapi.yml
- filename: groq-reranking-api-openapi.yml
  format: yaml
  label: Groq Reranking API
  slug: groq-reranking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groq/openapi/groq-reranking-api-openapi.yml
- filename: groq-responses-api-openapi.yml
  format: yaml
  label: Groq Responses API
  slug: groq-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groq/openapi/groq-responses-api-openapi.yml
- filename: groq-chat-completions-api-openapi.yml
  format: yaml
  label: Groq Chat Completions API
  slug: groq-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groq/openapi/groq-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: groq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - cisco
  - docusign
  - dropbox
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb  3 16:42:30 2027 GMT
  host: groq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 19:56:52 2027 GMT
  host: console.groq.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  2 10:51:57 2027 GMT
  host: api.groq.com
  hsts: null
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
name: Groq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Groq, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Groq
provider_slug: groq
slug: groq-domain-security
source_filename: groq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: groq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 16:42:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: console.groq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:56:52 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.groq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:51:57 2027 GMT\n  hsts: null\ndomains:\n- domain: groq.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue\
  \ \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/groq/security/groq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Inference
- LPU
- Low Latency
- Real-Time
---
