---
api_specs:
- filename: dataforb2b-ai-dataforb2b-api-api-openapi.yml
  format: yaml
  label: dataforb2b-ai DataForB2B API
  slug: dataforb2b-ai-dataforb2b-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforb2b-ai/openapi/dataforb2b-ai-dataforb2b-api-api-openapi.yml
- filename: dataforb2b-ai-health-api-openapi.yml
  format: yaml
  label: dataforb2b-ai Health API
  slug: dataforb2b-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforb2b-ai/openapi/dataforb2b-ai-health-api-openapi.yml
- filename: dataforb2b-ai-search-api-openapi.yml
  format: yaml
  label: dataforb2b-ai Search API
  slug: dataforb2b-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforb2b-ai/openapi/dataforb2b-ai-search-api-openapi.yml
- filename: dataforb2b-ai-stats-api-openapi.yml
  format: yaml
  label: dataforb2b-ai Stats API
  slug: dataforb2b-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforb2b-ai/openapi/dataforb2b-ai-stats-api-openapi.yml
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
  domain: dataforb2b.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 02:49:18 2027 GMT
  host: dataforb2b.ai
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
- cert_expires: Jan 20 20:05:33 2027 GMT
  host: docs.dataforb2b.ai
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
- cert_expires: Jan 20 20:05:33 2027 GMT
  host: api.dataforb2b.ai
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
name: dataforb2b-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dataforb2b-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: dataforb2b-ai
provider_slug: dataforb2b-ai
slug: dataforb2b-ai-domain-security
source_filename: dataforb2b-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dataforb2b.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 02:49:18 2027 GMT\n  hsts: false\n- host: docs.dataforb2b.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 20:05:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dataforb2b.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 20:05:33 2027 GMT\n  hsts: null\ndomains:\n- domain: dataforb2b.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  -\
  \ google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dataforb2b-ai/security/dataforb2b-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- B2B
- Artificial Intelligence
- Analytics
---
