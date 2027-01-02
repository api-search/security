---
api_specs:
- filename: trieve-chunk-api-openapi.yml
  format: yaml
  label: Trieve Chunk API
  slug: trieve-chunk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trieve/openapi/trieve-chunk-api-openapi.yml
- filename: trieve-dataset-api-openapi.yml
  format: yaml
  label: Trieve Dataset API
  slug: trieve-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trieve/openapi/trieve-dataset-api-openapi.yml
- filename: trieve-file-api-openapi.yml
  format: yaml
  label: Trieve File API
  slug: trieve-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trieve/openapi/trieve-file-api-openapi.yml
- filename: trieve-message-api-openapi.yml
  format: yaml
  label: Trieve Message API
  slug: trieve-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trieve/openapi/trieve-message-api-openapi.yml
- filename: trieve-topic-api-openapi.yml
  format: yaml
  label: Trieve Topic API
  slug: trieve-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trieve/openapi/trieve-topic-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trieve.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: trieve.ai
  https: false
  https_record:
    present: false
- host: docs.trieve.ai
  https: false
  https_record:
    present: false
- host: api.trieve.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trieve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trieve, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Trieve
provider_slug: trieve
slug: trieve-domain-security
source_filename: trieve-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trieve.ai\n  https_record:\n    present: false\n  https: false\n- host: docs.trieve.ai\n  https_record:\n    present: false\n  https: false\n- host: api.trieve.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: trieve.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trieve/security/trieve-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Search
- RAG
- Vector Search
- Hybrid Search
- Recommendations
- Analytics
- Open Source
---
