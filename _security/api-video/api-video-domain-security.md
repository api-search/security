---
api_specs:
- filename: api-video-videos-api-openapi.yml
  format: yaml
  label: API.Video Videos API
  slug: api-video-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-videos-api-openapi.yml
- filename: api-video-advanced-authentication-api-openapi.yml
  format: yaml
  label: API.Video Advanced authentication API
  slug: api-video-advanced-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-advanced-authentication-api-openapi.yml
- filename: api-video-analytics-api-openapi.yml
  format: yaml
  label: API.Video Analytics API
  slug: api-video-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-analytics-api-openapi.yml
- filename: api-video-captions-api-openapi.yml
  format: yaml
  label: API.Video Captions API
  slug: api-video-captions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-captions-api-openapi.yml
- filename: api-video-chapters-api-openapi.yml
  format: yaml
  label: API.Video Chapters API
  slug: api-video-chapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-chapters-api-openapi.yml
- filename: api-video-live-streams-api-openapi.yml
  format: yaml
  label: API.Video Live Streams API
  slug: api-video-live-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-live-streams-api-openapi.yml
- filename: api-video-player-themes-api-openapi.yml
  format: yaml
  label: API.Video Player Themes API
  slug: api-video-player-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-player-themes-api-openapi.yml
- filename: api-video-summaries-api-openapi.yml
  format: yaml
  label: API.Video Summaries API
  slug: api-video-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-summaries-api-openapi.yml
- filename: api-video-tags-api-openapi.yml
  format: yaml
  label: API.Video Tags API
  slug: api-video-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-tags-api-openapi.yml
- filename: api-video-upload-tokens-api-openapi.yml
  format: yaml
  label: API.Video Upload Tokens API
  slug: api-video-upload-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-upload-tokens-api-openapi.yml
- filename: api-video-watermarks-api-openapi.yml
  format: yaml
  label: API.Video Watermarks API
  slug: api-video-watermarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-watermarks-api-openapi.yml
- filename: api-video-webhooks-api-openapi.yml
  format: yaml
  label: API.Video Webhooks API
  slug: api-video-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: api.video
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - postman
  - stripe
hosts:
- cert_expires: Jan 19 20:34:04 2027 GMT
  host: api.video
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 15:42:18 2027 GMT
  host: docs.api.video
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: ws.api.video
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: API.Video Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API.Video, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: API.Video
provider_slug: api-video
slug: api-video-domain-security
source_filename: api-video-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.video\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 20:34:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.api.video\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 15:42:18 2027 GMT\n  hsts: false\n- host: ws.api.video\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: api.video\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - postman\n  - stripe\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api-video/security/api-video-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Analytics
- CDN
- Encoding
- Live Streaming
- Transcription
- Video
- Video-on-Demand
---
