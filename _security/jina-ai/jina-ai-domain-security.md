---
api_specs:
- filename: jina-ai-reader-api-openapi.yml
  format: yaml
  label: Jina AI Reader API
  slug: jina-ai-reader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-reader-api-openapi.yml
- filename: jina-ai-batch-embeddings-api-openapi.yml
  format: yaml
  label: Jina AI Batch Embeddings API
  slug: jina-ai-batch-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-batch-embeddings-api-openapi.yml
- filename: jina-ai-generative-models-api-openapi.yml
  format: yaml
  label: Jina AI Generative Models API
  slug: jina-ai-generative-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-generative-models-api-openapi.yml
- filename: jina-ai-model-list-api-openapi.yml
  format: yaml
  label: Jina AI Model List API
  slug: jina-ai-model-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-model-list-api-openapi.yml
- filename: jina-ai-search-api-openapi.yml
  format: yaml
  label: Jina AI Search API
  slug: jina-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-search-api-openapi.yml
- filename: jina-ai-search-foundation-models-api-openapi.yml
  format: yaml
  label: Jina AI Search Foundation Models API
  slug: jina-ai-search-foundation-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-search-foundation-models-api-openapi.yml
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
  domain: jina.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 13 11:29:17 2027 GMT
  host: jina.ai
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
- cert_expires: Feb  3 11:33:16 2027 GMT
  host: api.jina.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Jina AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jina AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jina AI
provider_slug: jina-ai
slug: jina-ai-domain-security
source_filename: jina-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jina.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:29:17 2027 GMT\n  hsts: false\n- host: api.jina.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:33:16 2027 GMT\n  hsts: null\ndomains:\n- domain: jina.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jina-ai/security/jina-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Embeddings
- Machine Learning
- Reranking
- Search
---
