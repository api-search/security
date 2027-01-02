---
api_specs:
- filename: chroma-system-api-openapi.yml
  format: yaml
  label: Chroma System API
  slug: chroma-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-system-api-openapi.yml
- filename: chroma-authentication-api-openapi.yml
  format: yaml
  label: Chroma Authentication API
  slug: chroma-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-authentication-api-openapi.yml
- filename: chroma-collection-api-openapi.yml
  format: yaml
  label: Chroma Collection API
  slug: chroma-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-collection-api-openapi.yml
- filename: chroma-database-api-openapi.yml
  format: yaml
  label: Chroma Database API
  slug: chroma-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-database-api-openapi.yml
- filename: chroma-function-api-openapi.yml
  format: yaml
  label: Chroma Function API
  slug: chroma-function-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-function-api-openapi.yml
- filename: chroma-record-api-openapi.yml
  format: yaml
  label: Chroma Record API
  slug: chroma-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-record-api-openapi.yml
- filename: chroma-tenant-api-openapi.yml
  format: yaml
  label: Chroma Tenant API
  slug: chroma-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-tenant-api-openapi.yml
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
  dnssec_validated: true
  domain: trychroma.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - microsoft
  - notion
  - stripe
hosts:
- cert_expires: Jan 22 22:14:19 2027 GMT
  host: www.trychroma.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 18:47:18 2027 GMT
  host: docs.trychroma.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 14 01:20:35 2027 GMT
  host: api.trychroma.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Chroma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chroma, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Chroma
provider_slug: chroma
slug: chroma-domain-security
source_filename: chroma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trychroma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 22:14:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.trychroma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:47:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.trychroma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 01:20:35 2027 GMT\n  hsts: null\ndomains:\n- domain: trychroma.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/chroma/security/chroma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- AI-native
- Apache 2.0
- Cloud
- Embeddings
- Hybrid Search
- JavaScript
- LLM
- Machine Learning
- Multi-Modal
- Open Source
- Python
- RAG
- Retrieval
- SDK
- Search
- Serverless
- TypeScript
- Vector Search
- Database
---
