---
api_specs:
- filename: cohere-chat-api-openapi.yml
  format: yaml
  label: Cohere Chat API
  slug: chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-chat-api-openapi.yml
- filename: cohere-embed-api-openapi.yml
  format: yaml
  label: Cohere Embed API
  slug: embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-embed-api-openapi.yml
- filename: cohere-rerank-api-openapi.yml
  format: yaml
  label: Cohere Rerank API
  slug: rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-rerank-api-openapi.yml
- filename: cohere-classify-api-openapi.yml
  format: yaml
  label: Cohere Classify API
  slug: classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-classify-api-openapi.yml
- filename: cohere-datasets-api-openapi.yml
  format: yaml
  label: Cohere Datasets API
  slug: datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-datasets-api-openapi.yml
- filename: cohere-models-api-openapi.yml
  format: yaml
  label: Cohere Models API
  slug: models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-models-api-openapi.yml
- filename: cohere-tokenize-api-openapi.yml
  format: yaml
  label: Cohere Tokenize API
  slug: tokenize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-tokenize-api-openapi.yml
- filename: cohere-detokenize-api-openapi.yml
  format: yaml
  label: Cohere Detokenize API
  slug: detokenize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-detokenize-api-openapi.yml
- filename: cohere-batches-api-openapi.yml
  format: yaml
  label: Cohere Batches API
  slug: cohere-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-batches-api-openapi.yml
- filename: cohere-check-api-key-api-openapi.yml
  format: yaml
  label: Cohere Check Api Key API
  slug: cohere-check-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-check-api-key-api-openapi.yml
- filename: cohere-connectors-api-openapi.yml
  format: yaml
  label: Cohere Connectors API
  slug: cohere-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-connectors-api-openapi.yml
- filename: cohere-embedjobs-api-openapi.yml
  format: yaml
  label: Cohere Embed Jobs API
  slug: cohere-embedjobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-embedjobs-api-openapi.yml
- filename: cohere-finetuning-api-openapi.yml
  format: yaml
  label: Cohere /finetuning API
  slug: cohere-finetuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-finetuning-api-openapi.yml
- filename: cohere-generate-api-openapi.yml
  format: yaml
  label: Cohere Generate API
  slug: cohere-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-generate-api-openapi.yml
- filename: cohere-parse-api-openapi.yml
  format: yaml
  label: Cohere Parse API
  slug: cohere-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-parse-api-openapi.yml
- filename: cohere-summarize-api-openapi.yml
  format: yaml
  label: Cohere Summarize API
  slug: cohere-summarize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-summarize-api-openapi.yml
- filename: cohere-transcriptions-api-openapi.yml
  format: yaml
  label: Cohere Transcriptions API
  slug: cohere-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-transcriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cohere.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - cisco
  - docusign
  - google
  - microsoft
  - notion
  - slack
hosts:
- cert_expires: Jan 22 14:38:03 2027 GMT
  host: www.cohere.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 01:47:54 2027 GMT
  host: docs.cohere.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 16 09:58:23 2027 GMT
  host: api.cohere.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cohere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cohere, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cohere
provider_slug: cohere
slug: cohere-domain-security
source_filename: cohere-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cohere.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 14:38:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cohere.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 01:47:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cohere.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 09:58:23 2027 GMT\n  hsts: null\ndomains:\n- domain: cohere.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cohere/security/cohere-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Natural Language Processing
- Embeddings
- Vector Search
- LLM
- Canada
- Foundation Models
---
