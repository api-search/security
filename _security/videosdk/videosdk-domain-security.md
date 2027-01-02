---
api_specs:
- filename: videosdk-hls-streaming-api-openapi.yml
  format: yaml
  label: VideoSDK HLS Streaming API
  slug: videosdk-hls-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videosdk/openapi/videosdk-hls-streaming-api-openapi.yml
- filename: videosdk-participant-recordings-api-openapi.yml
  format: yaml
  label: VideoSDK Participant Recordings API
  slug: videosdk-participant-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videosdk/openapi/videosdk-participant-recordings-api-openapi.yml
- filename: videosdk-recordings-api-openapi.yml
  format: yaml
  label: VideoSDK Recordings API
  slug: videosdk-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videosdk/openapi/videosdk-recordings-api-openapi.yml
- filename: videosdk-rooms-api-openapi.yml
  format: yaml
  label: VideoSDK Rooms API
  slug: videosdk-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videosdk/openapi/videosdk-rooms-api-openapi.yml
- filename: videosdk-rtmp-streaming-api-openapi.yml
  format: yaml
  label: VideoSDK RTMP Streaming API
  slug: videosdk-rtmp-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videosdk/openapi/videosdk-rtmp-streaming-api-openapi.yml
- filename: videosdk-sessions-api-openapi.yml
  format: yaml
  label: VideoSDK Sessions API
  slug: videosdk-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videosdk/openapi/videosdk-sessions-api-openapi.yml
- filename: videosdk-track-recordings-api-openapi.yml
  format: yaml
  label: VideoSDK Track Recordings API
  slug: videosdk-track-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videosdk/openapi/videosdk-track-recordings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: videosdk.live
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 26 20:49:32 2027 GMT
  host: www.videosdk.live
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 20:47:48 2027 GMT
  host: docs.videosdk.live
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 10 14:31:46 2027 GMT
  host: api.videosdk.live
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VideoSDK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VideoSDK, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: VideoSDK
provider_slug: videosdk
slug: videosdk-domain-security
source_filename: videosdk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.videosdk.live\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 20:49:32 2027 GMT\n  hsts: false\n- host: docs.videosdk.live\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 20:47:48 2027 GMT\n  hsts: false\n- host: api.videosdk.live\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 14:31:46 2027 GMT\n  hsts: null\ndomains:\n- domain: videosdk.live\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/videosdk/security/videosdk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Video
- Audio
- WebRTC
- Real-Time Communication
- Live Streaming
- HLS
- RTMP
- AI Agents
- Video Conferencing
- WebSocket
---
