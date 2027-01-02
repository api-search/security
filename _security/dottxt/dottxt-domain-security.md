---
api_specs:
- filename: dottxt-models-api-openapi.yml
  format: yaml
  label: dottxt Models API
  slug: dottxt-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-models-api-openapi.yml
- filename: dottxt-batches-api-openapi.yml
  format: yaml
  label: dottxt Batches API
  slug: dottxt-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-batches-api-openapi.yml
- filename: dottxt-embeddings-api-openapi.yml
  format: yaml
  label: dottxt Embeddings API
  slug: dottxt-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-embeddings-api-openapi.yml
- filename: dottxt-files-api-openapi.yml
  format: yaml
  label: dottxt Files API
  slug: dottxt-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-files-api-openapi.yml
- filename: dottxt-responses-api-api-openapi.yml
  format: yaml
  label: dottxt Responses API
  slug: dottxt-responses-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-responses-api-api-openapi.yml
- filename: dottxt-chat-completions-api-openapi.yml
  format: yaml
  label: dottxt Chat Completions API
  slug: dottxt-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-chat-completions-api-openapi.yml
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
  domain: dottxt.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 16:25:15 2027 GMT
  host: dottxt.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 12:20:27 2027 GMT
  host: docs.dottxt.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 15:11:33 2027 GMT
  host: api.dottxt.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: dottxt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dottxt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: dottxt
provider_slug: dottxt
slug: dottxt-domain-security
source_filename: dottxt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dottxt.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:25:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.dottxt.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 12:20:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dottxt.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:11:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dottxt.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dottxt/security/dottxt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- LLM
- Structured Outputs
- JSON Schema
- Machine Learning
- Developer Tools
- Constrained Decoding
- Inference
---
