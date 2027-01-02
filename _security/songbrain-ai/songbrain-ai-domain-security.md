---
api_specs:
- filename: songbrain-ai-about-api-openapi.yml
  format: yaml
  label: songbrain-ai About API
  slug: songbrain-ai-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-about-api-openapi.yml
- filename: songbrain-ai-account-api-openapi.yml
  format: yaml
  label: songbrain-ai Account API
  slug: songbrain-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-account-api-openapi.yml
- filename: songbrain-ai-examples-no-key-api-openapi.yml
  format: yaml
  label: songbrain-ai Examples (no key) API
  slug: songbrain-ai-examples-no-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-examples-no-key-api-openapi.yml
- filename: songbrain-ai-songs-api-openapi.yml
  format: yaml
  label: songbrain-ai Songs API
  slug: songbrain-ai-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-songs-api-openapi.yml
- filename: songbrain-ai-webhooks-api-openapi.yml
  format: yaml
  label: songbrain-ai Webhooks API
  slug: songbrain-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-webhooks-api-openapi.yml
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
  domain: songbrain.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 11:55:11 2027 GMT
  host: songbrain.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 16:36:32 2027 GMT
  host: www.songbrain.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 17:26:40 2027 GMT
  host: api.songbrain.ai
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
name: songbrain-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for songbrain-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: songbrain-ai
provider_slug: songbrain-ai
slug: songbrain-ai-domain-security
source_filename: songbrain-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: songbrain.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 11:55:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.songbrain.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 16:36:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.songbrain.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:26:40 2027 GMT\n  hsts: null\ndomains:\n- domain: songbrain.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/songbrain-ai/security/songbrain-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Music
- Video
---
