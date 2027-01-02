---
api_specs:
- filename: creatify-ai-avatar-api-openapi.yml
  format: yaml
  label: Creatify AI Avatar API
  slug: creatify-ai-avatar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatify/openapi/creatify-ai-avatar-api-openapi.yml
- filename: creatify-ai-editing-api-openapi.yml
  format: yaml
  label: Creatify AI Editing API
  slug: creatify-ai-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatify/openapi/creatify-ai-editing-api-openapi.yml
- filename: creatify-ai-shorts-api-openapi.yml
  format: yaml
  label: Creatify AI Shorts API
  slug: creatify-ai-shorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatify/openapi/creatify-ai-shorts-api-openapi.yml
- filename: creatify-custom-templates-api-openapi.yml
  format: yaml
  label: Creatify Custom Templates API
  slug: creatify-custom-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatify/openapi/creatify-custom-templates-api-openapi.yml
- filename: creatify-link-to-video-api-openapi.yml
  format: yaml
  label: Creatify Link-to-Video API
  slug: creatify-link-to-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatify/openapi/creatify-link-to-video-api-openapi.yml
- filename: creatify-music-api-openapi.yml
  format: yaml
  label: Creatify Music API
  slug: creatify-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatify/openapi/creatify-music-api-openapi.yml
- filename: creatify-personas-api-openapi.yml
  format: yaml
  label: Creatify Personas API
  slug: creatify-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatify/openapi/creatify-personas-api-openapi.yml
- filename: creatify-product-to-video-api-openapi.yml
  format: yaml
  label: Creatify Product-to-Video API
  slug: creatify-product-to-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatify/openapi/creatify-product-to-video-api-openapi.yml
- filename: creatify-text-to-speech-api-openapi.yml
  format: yaml
  label: Creatify Text-to-Speech API
  slug: creatify-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatify/openapi/creatify-text-to-speech-api-openapi.yml
- filename: creatify-voices-api-openapi.yml
  format: yaml
  label: Creatify Voices API
  slug: creatify-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatify/openapi/creatify-voices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: creatify.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 10 07:09:47 2027 GMT
  host: creatify.ai
  hsts: false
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
- cert_expires: Mar 14 10:22:20 2027 GMT
  host: docs.creatify.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 18:15:13 2027 GMT
  host: api.creatify.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Creatify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Creatify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Creatify
provider_slug: creatify
slug: creatify-domain-security
source_filename: creatify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: creatify.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:09:47 2027 GMT\n  hsts: false\n- host: docs.creatify.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 10:22:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.creatify.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:15:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: creatify.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/creatify/security/creatify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Avatars
- Video Generation
- AI Video
- Generative AI
- Marketing Video
- Text-to-Speech
- UGC Ads
- AI Avatar
---
