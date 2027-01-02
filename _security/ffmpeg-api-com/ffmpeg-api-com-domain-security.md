---
api_specs:
- filename: ffmpeg-api-com-ffmpeg-api-openapi.yml
  format: yaml
  label: ffmpeg-api-com F Fmpeg API
  slug: ffmpeg-api-com-ffmpeg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffmpeg-api-com/openapi/ffmpeg-api-com-ffmpeg-api-openapi.yml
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
  domain: ffmpeg-api.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - iabtoumq.up.railway.app.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ffmpegapi.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 02:14:27 2027 GMT
  host: ffmpeg-api.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 11:46:05 2027 GMT
  host: api.ffmpeg-api.com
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
- cert_expires: Feb  1 14:51:44 2027 GMT
  host: ffmpegapi.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ffmpeg-api-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ffmpeg-api-com, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ffmpeg-api-com
provider_slug: ffmpeg-api-com
slug: ffmpeg-api-com-domain-security
source_filename: ffmpeg-api-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ffmpeg-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 02:14:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ffmpeg-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:46:05 2027 GMT\n  hsts: false\n- host: ffmpegapi.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:51:44 2027 GMT\n  hsts: false\ndomains:\n- domain: ffmpeg-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: ffmpegapi.net\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - iabtoumq.up.railway.app.\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ffmpeg-api-com/security/ffmpeg-api-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Video
- Audio
- Media Processing
- FFmpeg
---
