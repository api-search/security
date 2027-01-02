---
api_specs:
- filename: voyage-ai-contextualized-api-openapi.yml
  format: yaml
  label: Voyage AI Contextualized API
  slug: voyage-ai-contextualized-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-ai/openapi/voyage-ai-contextualized-api-openapi.yml
- filename: voyage-ai-embeddings-api-openapi.yml
  format: yaml
  label: Voyage AI Embeddings API
  slug: voyage-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-ai/openapi/voyage-ai-embeddings-api-openapi.yml
- filename: voyage-ai-multimodal-api-openapi.yml
  format: yaml
  label: Voyage AI Multimodal API
  slug: voyage-ai-multimodal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-ai/openapi/voyage-ai-multimodal-api-openapi.yml
- filename: voyage-ai-rerank-api-openapi.yml
  format: yaml
  label: Voyage AI Rerank API
  slug: voyage-ai-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-ai/openapi/voyage-ai-rerank-api-openapi.yml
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
  domain: voyageai.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 21 09:59:39 2027 GMT
  host: www.voyageai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 10:30:05 2027 GMT
  host: docs.voyageai.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 10 07:40:44 2027 GMT
  host: api.voyageai.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Voyage AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voyage AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Voyage AI
provider_slug: voyage-ai
slug: voyage-ai-domain-security
source_filename: voyage-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.voyageai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 09:59:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.voyageai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 10:30:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.voyageai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:40:44 2027 GMT\n  hsts: null\ndomains:\n- domain: voyageai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voyage-ai/security/voyage-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Embeddings
- Rerankers
- RAG
- Semantic Search
- AI Models
- Vector Search
- Multi-Modal
---
