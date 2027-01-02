---
api_specs:
- filename: 100ms-live-active-rooms-api-openapi.yml
  format: yaml
  label: 100ms Active Rooms API
  slug: 100ms-live-active-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-active-rooms-api-openapi.yml
- filename: 100ms-live-analytics-api-openapi.yml
  format: yaml
  label: 100ms Analytics API
  slug: 100ms-live-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-analytics-api-openapi.yml
- filename: 100ms-live-external-streams-api-openapi.yml
  format: yaml
  label: 100ms External Streams API
  slug: 100ms-live-external-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-external-streams-api-openapi.yml
- filename: 100ms-live-live-streams-api-openapi.yml
  format: yaml
  label: 100ms Live Streams API
  slug: 100ms-live-live-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-live-streams-api-openapi.yml
- filename: 100ms-live-policy-api-openapi.yml
  format: yaml
  label: 100ms Policy API
  slug: 100ms-live-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-policy-api-openapi.yml
- filename: 100ms-live-polls-api-openapi.yml
  format: yaml
  label: 100ms Polls API
  slug: 100ms-live-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-polls-api-openapi.yml
- filename: 100ms-live-recording-assets-api-openapi.yml
  format: yaml
  label: 100ms Recording Assets API
  slug: 100ms-live-recording-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-recording-assets-api-openapi.yml
- filename: 100ms-live-recordings-api-openapi.yml
  format: yaml
  label: 100ms Recordings API
  slug: 100ms-live-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-recordings-api-openapi.yml
- filename: 100ms-live-room-codes-api-openapi.yml
  format: yaml
  label: 100ms Room Codes API
  slug: 100ms-live-room-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-room-codes-api-openapi.yml
- filename: 100ms-live-rooms-api-openapi.yml
  format: yaml
  label: 100ms Rooms API
  slug: 100ms-live-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-rooms-api-openapi.yml
- filename: 100ms-live-sessions-api-openapi.yml
  format: yaml
  label: 100ms Sessions API
  slug: 100ms-live-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-sessions-api-openapi.yml
- filename: 100ms-live-stream-keys-api-openapi.yml
  format: yaml
  label: 100ms Stream Keys API
  slug: 100ms-live-stream-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/100ms-live/openapi/100ms-live-stream-keys-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 100ms.live
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 28 18:53:20 2027 GMT
  host: www.100ms.live
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: api.100ms.live
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 100ms.live Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 100ms.live, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 100ms.live
provider_slug: 100ms-live
slug: 100ms-live-domain-security
source_filename: 100ms-live-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.100ms.live\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:53:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.100ms.live\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: 100ms.live\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/100ms-live/security/100ms-live-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Live Streaming
- Video Conferencing
- WebRTC
- HLS
- RTMP
- Recording
- Real-Time Messaging
- Live Infrastructure
- India
---
