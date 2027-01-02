---
api_specs:
- filename: arcmira-channels-api-openapi.yml
  format: yaml
  label: Arcmira Channels API
  slug: arcmira-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-channels-api-openapi.yml
- filename: arcmira-entities-api-openapi.yml
  format: yaml
  label: Arcmira Entities API
  slug: arcmira-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-entities-api-openapi.yml
- filename: arcmira-feedback-api-openapi.yml
  format: yaml
  label: Arcmira Feedback API
  slug: arcmira-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-feedback-api-openapi.yml
- filename: arcmira-mentions-api-openapi.yml
  format: yaml
  label: Arcmira Mentions API
  slug: arcmira-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-mentions-api-openapi.yml
- filename: arcmira-meta-api-openapi.yml
  format: yaml
  label: Arcmira Meta API
  slug: arcmira-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-meta-api-openapi.yml
- filename: arcmira-monitors-api-openapi.yml
  format: yaml
  label: Arcmira Monitors API
  slug: arcmira-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-monitors-api-openapi.yml
- filename: arcmira-recommendations-api-openapi.yml
  format: yaml
  label: Arcmira Recommendations API
  slug: arcmira-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-recommendations-api-openapi.yml
- filename: arcmira-search-api-openapi.yml
  format: yaml
  label: Arcmira Search API
  slug: arcmira-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-search-api-openapi.yml
- filename: arcmira-trackers-api-openapi.yml
  format: yaml
  label: Arcmira Trackers API
  slug: arcmira-trackers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-trackers-api-openapi.yml
- filename: arcmira-transcriptions-api-openapi.yml
  format: yaml
  label: Arcmira Transcriptions API
  slug: arcmira-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-transcriptions-api-openapi.yml
- filename: arcmira-transcripts-api-openapi.yml
  format: yaml
  label: Arcmira Transcripts API
  slug: arcmira-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-transcripts-api-openapi.yml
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
  domain: arcmira.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 11 22:10:56 2027 GMT
  host: arcmira.com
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
- cert_expires: Feb 21 02:42:40 2027 GMT
  host: api.arcmira.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Arcmira Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arcmira, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Arcmira
provider_slug: arcmira
slug: arcmira-domain-security
source_filename: arcmira-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arcmira.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:10:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.arcmira.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 02:42:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: arcmira.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arcmira/security/arcmira-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Search
- YouTube
- Transcripts
- SDK
---
