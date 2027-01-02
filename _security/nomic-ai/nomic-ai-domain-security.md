---
api_specs:
- filename: nomic-ai-embeddings-api-openapi.yml
  format: yaml
  label: Nomic AI Embeddings API
  slug: nomic-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomic-ai/openapi/nomic-ai-embeddings-api-openapi.yml
- filename: nomic-ai-files-api-openapi.yml
  format: yaml
  label: Nomic AI Files API
  slug: nomic-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomic-ai/openapi/nomic-ai-files-api-openapi.yml
- filename: nomic-ai-tasks-api-openapi.yml
  format: yaml
  label: Nomic AI Tasks API
  slug: nomic-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomic-ai/openapi/nomic-ai-tasks-api-openapi.yml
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
  domain: nomic.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 10:54:15 2027 GMT
  host: www.nomic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 00:08:57 2027 GMT
  host: docs.nomic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: api-atlas.nomic.ai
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
name: Nomic AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nomic AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nomic AI
provider_slug: nomic-ai
slug: nomic-ai-domain-security
source_filename: nomic-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nomic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:54:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.nomic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 00:08:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-atlas.nomic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nomic.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nomic-ai/security/nomic-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Embeddings
- Data Exploration
- LLM
- Open Source
- RAG
- Atlas
---
