---
api_specs:
- filename: flashdata-dev-data-queries-api-openapi.yml
  format: yaml
  label: FlashData Google Search and YouTube Data API
  slug: flashdata-dev-data-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-data-queries-api-openapi.yml
- filename: flashdata-dev-agent-connections-api-openapi.yml
  format: yaml
  label: FlashData Agent Connections API
  slug: flashdata-dev-agent-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-agent-connections-api-openapi.yml
- filename: flashdata-dev-api-keys-api-openapi.yml
  format: yaml
  label: FlashData API Keys API
  slug: flashdata-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-api-keys-api-openapi.yml
- filename: flashdata-dev-bulk-jobs-api-openapi.yml
  format: yaml
  label: FlashData Bulk Jobs API
  slug: flashdata-dev-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-bulk-jobs-api-openapi.yml
- filename: flashdata-dev-catalog-api-openapi.yml
  format: yaml
  label: FlashData Catalog API
  slug: flashdata-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-catalog-api-openapi.yml
- filename: flashdata-dev-credits-api-openapi.yml
  format: yaml
  label: FlashData Credits API
  slug: flashdata-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-credits-api-openapi.yml
- filename: flashdata-dev-jobs-api-openapi.yml
  format: yaml
  label: FlashData Jobs API
  slug: flashdata-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-jobs-api-openapi.yml
- filename: flashdata-dev-system-api-openapi.yml
  format: yaml
  label: FlashData System API
  slug: flashdata-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-system-api-openapi.yml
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
  domain: flashdata.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 19:21:21 2027 GMT
  host: flashdata.dev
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
- cert_expires: Feb  1 19:21:21 2027 GMT
  host: data.flashdata.dev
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
- cert_expires: Feb  1 19:21:21 2027 GMT
  host: api.flashdata.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FlashData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlashData, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FlashData
provider_slug: flashdata-dev
slug: flashdata-dev-domain-security
source_filename: flashdata-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flashdata.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:21:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data.flashdata.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:21:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.flashdata.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:21:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flashdata.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flashdata-dev/security/flashdata-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SERP
- Video Metadata
- Media Download
- Cloud Storage
- Developer Tools
- AI Agents
- Google Search
- YouTube
- Transcripts
- Captions
- MCP
- Agent Skills
---
