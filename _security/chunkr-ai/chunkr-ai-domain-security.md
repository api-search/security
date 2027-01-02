---
api_specs:
- filename: chunkr-ai-files-api-openapi.yml
  format: yaml
  label: Chunkr Files API
  slug: chunkr-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chunkr-ai/openapi/chunkr-ai-files-api-openapi.yml
- filename: chunkr-ai-health-api-openapi.yml
  format: yaml
  label: Chunkr Health API
  slug: chunkr-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chunkr-ai/openapi/chunkr-ai-health-api-openapi.yml
- filename: chunkr-ai-tasks-api-openapi.yml
  format: yaml
  label: Chunkr Tasks API
  slug: chunkr-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chunkr-ai/openapi/chunkr-ai-tasks-api-openapi.yml
- filename: chunkr-ai-chunkr-api-api-openapi.yml
  format: yaml
  label: Chunkr Chunkr API
  slug: chunkr-ai-chunkr-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chunkr-ai/openapi/chunkr-ai-chunkr-api-api-openapi.yml
- filename: chunkr-ai-extras-api-openapi.yml
  format: yaml
  label: Chunkr Extras API
  slug: chunkr-ai-extras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chunkr-ai/openapi/chunkr-ai-extras-api-openapi.yml
- filename: chunkr-ai-webhook-api-openapi.yml
  format: yaml
  label: Chunkr Webhook API
  slug: chunkr-ai-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chunkr-ai/openapi/chunkr-ai-webhook-api-openapi.yml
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
  domain: chunkr.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 23:24:45 2027 GMT
  host: chunkr.ai
  hsts: false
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
- cert_expires: Jan 18 11:38:34 2027 GMT
  host: docs.chunkr.ai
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
- cert_expires: Jan 18 11:38:34 2027 GMT
  host: api.chunkr.ai
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Chunkr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chunkr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Chunkr
provider_slug: chunkr-ai
slug: chunkr-ai-domain-security
source_filename: chunkr-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chunkr.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:24:45 2027 GMT\n  hsts: false\n- host: docs.chunkr.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 11:38:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.chunkr.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 11:38:34 2027 GMT\n  hsts: null\ndomains:\n- domain: chunkr.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chunkr-ai/security/chunkr-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Document Parsing
- OCR
- Chunking
- RAG
- Document Intelligence
---
