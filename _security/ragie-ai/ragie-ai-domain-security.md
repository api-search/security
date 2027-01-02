---
api_specs:
- filename: ragie-ai-connections-api-openapi.yml
  format: yaml
  label: Ragie Connections API
  slug: ragie-ai-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragie-ai/openapi/ragie-ai-connections-api-openapi.yml
- filename: ragie-ai-documents-api-openapi.yml
  format: yaml
  label: Ragie Documents API
  slug: ragie-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragie-ai/openapi/ragie-ai-documents-api-openapi.yml
- filename: ragie-ai-entities-api-openapi.yml
  format: yaml
  label: Ragie Entities API
  slug: ragie-ai-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragie-ai/openapi/ragie-ai-entities-api-openapi.yml
- filename: ragie-ai-partitions-api-openapi.yml
  format: yaml
  label: Ragie Partitions API
  slug: ragie-ai-partitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragie-ai/openapi/ragie-ai-partitions-api-openapi.yml
- filename: ragie-ai-retrievals-api-openapi.yml
  format: yaml
  label: Ragie Retrievals API
  slug: ragie-ai-retrievals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragie-ai/openapi/ragie-ai-retrievals-api-openapi.yml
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
  domain: ragie.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb  9 03:15:51 2027 GMT
  host: www.ragie.ai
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
- host: docs.ragie.ai
  https: false
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
- host: api.ragie.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ragie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ragie, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ragie
provider_slug: ragie-ai
slug: ragie-ai-domain-security
source_filename: ragie-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ragie.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:15:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ragie.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: false\n- host: api.ragie.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ragie.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ragie-ai/security/ragie-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- RAG
- Retrieval
- Vector Search
- Document Ingestion
---
