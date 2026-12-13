---
api_specs:
- filename: heygen-account-api-openapi.yml
  format: yaml
  label: HeyGen Account API
  slug: heygen-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-account-api-openapi.yml
- filename: heygen-assets-api-openapi.yml
  format: yaml
  label: HeyGen Assets API
  slug: heygen-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-assets-api-openapi.yml
- filename: heygen-avatars-api-openapi.yml
  format: yaml
  label: HeyGen Avatars API
  slug: heygen-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-avatars-api-openapi.yml
- filename: heygen-digital-twins-api-openapi.yml
  format: yaml
  label: HeyGen Digital Twins API
  slug: heygen-digital-twins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-digital-twins-api-openapi.yml
- filename: heygen-folders-api-openapi.yml
  format: yaml
  label: HeyGen Folders API
  slug: heygen-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-folders-api-openapi.yml
- filename: heygen-photo-avatars-api-openapi.yml
  format: yaml
  label: HeyGen Photo Avatars API
  slug: heygen-photo-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-photo-avatars-api-openapi.yml
- filename: heygen-streaming-api-openapi.yml
  format: yaml
  label: HeyGen Streaming API
  slug: heygen-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-streaming-api-openapi.yml
- filename: heygen-templates-api-openapi.yml
  format: yaml
  label: HeyGen Templates API
  slug: heygen-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-templates-api-openapi.yml
- filename: heygen-video-translation-api-openapi.yml
  format: yaml
  label: HeyGen Video Translation API
  slug: heygen-video-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-video-translation-api-openapi.yml
- filename: heygen-videos-api-openapi.yml
  format: yaml
  label: HeyGen Videos API
  slug: heygen-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-videos-api-openapi.yml
- filename: heygen-voices-api-openapi.yml
  format: yaml
  label: HeyGen Voices API
  slug: heygen-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-voices-api-openapi.yml
- filename: heygen-webhooks-api-openapi.yml
  format: yaml
  label: HeyGen Webhooks API
  slug: heygen-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heygen/openapi/heygen-webhooks-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: heygen.com
  spf: true
hosts:
- cert_expires: Mar  9 20:55:07 2027 GMT
  host: www.heygen.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:43:12 2027 GMT
  host: developers.heygen.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.heygen.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HeyGen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HeyGen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HeyGen
provider_slug: heygen
slug: heygen-domain-security
source_filename: heygen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.heygen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 20:55:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.heygen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:43:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.heygen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: heygen.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heygen/security/heygen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Generative AI
- Video
- Avatars
- Voice Cloning
- Text-to-Speech
- Lip Sync
- Translation
- Streaming
- MCP
---
