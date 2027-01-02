---
api_specs:
- filename: memories-serve-api-openapi.yml
  format: yaml
  label: Memories Serve API
  slug: memories-serve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memories/openapi/memories-serve-api-openapi.yml
- filename: memories-stream-understanding-api-openapi.yml
  format: yaml
  label: Memories Stream Understanding API
  slug: memories-stream-understanding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memories/openapi/memories-stream-understanding-api-openapi.yml
- filename: memories-understand-api-openapi.yml
  format: yaml
  label: Memories Understand API
  slug: memories-understand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memories/openapi/memories-understand-api-openapi.yml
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
  domain: memories.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Feb 20 13:50:05 2027 GMT
  host: memories.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 07:53:54 2027 GMT
  host: api-tools.memories.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:23:44 2027 GMT
  host: api.memories.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Memories Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Memories, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Memories
provider_slug: memories
slug: memories-domain-security
source_filename: memories-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: memories.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 13:50:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-tools.memories.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:53:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.memories.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:23:44 2027 GMT\n  hsts: null\ndomains:\n- domain: memories.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  - stripe\n\
  \  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/memories/security/memories-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Video Intelligence
- Video Understanding
- Video Search
- Transcription
- Embeddings
- Multimodal AI
- Content Moderation
- AI Agents
- Machine Learning
---
