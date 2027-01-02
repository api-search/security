---
api_specs:
- filename: ffmpeg-micro-com-blueprints-api-openapi.yml
  format: yaml
  label: ffmpeg-micro-com Blueprints API
  slug: ffmpeg-micro-com-blueprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffmpeg-micro-com/openapi/ffmpeg-micro-com-blueprints-api-openapi.yml
- filename: ffmpeg-micro-com-ffprobe-api-openapi.yml
  format: yaml
  label: ffmpeg-micro-com Ffprobe API
  slug: ffmpeg-micro-com-ffprobe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffmpeg-micro-com/openapi/ffmpeg-micro-com-ffprobe-api-openapi.yml
- filename: ffmpeg-micro-com-generate-api-openapi.yml
  format: yaml
  label: ffmpeg-micro-com Generate API
  slug: ffmpeg-micro-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffmpeg-micro-com/openapi/ffmpeg-micro-com-generate-api-openapi.yml
- filename: ffmpeg-micro-com-transcodes-api-openapi.yml
  format: yaml
  label: ffmpeg-micro-com Transcodes API
  slug: ffmpeg-micro-com-transcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffmpeg-micro-com/openapi/ffmpeg-micro-com-transcodes-api-openapi.yml
- filename: ffmpeg-micro-com-transcribe-api-openapi.yml
  format: yaml
  label: ffmpeg-micro-com Transcribe API
  slug: ffmpeg-micro-com-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffmpeg-micro-com/openapi/ffmpeg-micro-com-transcribe-api-openapi.yml
- filename: ffmpeg-micro-com-transcribes-api-openapi.yml
  format: yaml
  label: ffmpeg-micro-com Transcribes API
  slug: ffmpeg-micro-com-transcribes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffmpeg-micro-com/openapi/ffmpeg-micro-com-transcribes-api-openapi.yml
- filename: ffmpeg-micro-com-upload-api-openapi.yml
  format: yaml
  label: ffmpeg-micro-com Upload API
  slug: ffmpeg-micro-com-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffmpeg-micro-com/openapi/ffmpeg-micro-com-upload-api-openapi.yml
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
  domain: ffmpeg-micro.com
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
- cert_expires: Feb  1 03:00:44 2027 GMT
  host: ffmpeg-micro.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 12:17:02 2027 GMT
  host: www.ffmpeg-micro.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 17:50:31 2027 GMT
  host: api.ffmpeg-micro.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ffmpeg-micro-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ffmpeg-micro-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ffmpeg-micro-com
provider_slug: ffmpeg-micro-com
slug: ffmpeg-micro-com-domain-security
source_filename: ffmpeg-micro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ffmpeg-micro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:00:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.ffmpeg-micro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 12:17:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ffmpeg-micro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 17:50:31 2027 GMT\n  hsts: null\ndomains:\n- domain: ffmpeg-micro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ffmpeg-micro-com/security/ffmpeg-micro-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Automation
- FFmpeg
- Cloud
- Media Processing
---
