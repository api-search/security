---
api_specs:
- filename: vivideo-ai-account-api-openapi.yml
  format: yaml
  label: Vivideo Account API
  slug: vivideo-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-account-api-openapi.yml
- filename: vivideo-ai-assets-api-openapi.yml
  format: yaml
  label: Vivideo Assets API
  slug: vivideo-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-assets-api-openapi.yml
- filename: vivideo-ai-avatars-api-openapi.yml
  format: yaml
  label: Vivideo Avatars API
  slug: vivideo-ai-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-avatars-api-openapi.yml
- filename: vivideo-ai-brand-kits-api-openapi.yml
  format: yaml
  label: Vivideo Brand kits API
  slug: vivideo-ai-brand-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-brand-kits-api-openapi.yml
- filename: vivideo-ai-folders-api-openapi.yml
  format: yaml
  label: Vivideo Folders API
  slug: vivideo-ai-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-folders-api-openapi.yml
- filename: vivideo-ai-videos-api-openapi.yml
  format: yaml
  label: Vivideo Videos API
  slug: vivideo-ai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-videos-api-openapi.yml
- filename: vivideo-ai-voices-api-openapi.yml
  format: yaml
  label: Vivideo Voices API
  slug: vivideo-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-voices-api-openapi.yml
- filename: vivideo-ai-webhooks-api-openapi.yml
  format: yaml
  label: Vivideo Webhooks API
  slug: vivideo-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-webhooks-api-openapi.yml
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
  domain: vivideo.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - openai
hosts:
- cert_expires: Feb 26 03:12:24 2027 GMT
  host: vivideo.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 13:33:37 2027 GMT
  host: developers.vivideo.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: api.vivideo.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vivideo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vivideo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vivideo
provider_slug: vivideo-ai
slug: vivideo-ai-domain-security
source_filename: vivideo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vivideo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 03:12:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.vivideo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:33:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vivideo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: vivideo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vivideo-ai/security/vivideo-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video
- Generation
- Free Tier
- Platform
---
