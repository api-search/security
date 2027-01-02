---
api_specs:
- filename: decart-client-api-openapi.yml
  format: yaml
  label: Decart Client API
  slug: decart-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-client-api-openapi.yml
- filename: decart-files-api-openapi.yml
  format: yaml
  label: Decart Files API
  slug: decart-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-files-api-openapi.yml
- filename: decart-generate-api-openapi.yml
  format: yaml
  label: Decart Generate API
  slug: decart-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-generate-api-openapi.yml
- filename: decart-jobs-api-openapi.yml
  format: yaml
  label: Decart Jobs API
  slug: decart-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-jobs-api-openapi.yml
- filename: decart-models-api-openapi.yml
  format: yaml
  label: Decart Models API
  slug: decart-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-models-api-openapi.yml
- filename: decart-realtime-api-openapi.yml
  format: yaml
  label: Decart Realtime API
  slug: decart-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-realtime-api-openapi.yml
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
  domain: decart.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Jan 19 08:18:17 2027 GMT
  host: decart.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 20:38:13 2027 GMT
  host: docs.platform.decart.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: api.decart.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Decart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Decart, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Decart
provider_slug: decart
slug: decart-domain-security
source_filename: decart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: decart.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 08:18:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.platform.decart.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:38:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.decart.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: decart.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/decart/security/decart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Machine Learning
- Video
- Video Generation
- Video Editing
- Image Editing
- Real-Time
- Generative AI
- World Models
- Streaming
- WebRTC
- Media
- Developer Tools
- Company
- A2A
---
