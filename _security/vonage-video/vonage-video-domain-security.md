---
api_specs:
- filename: vonage-video-archives-api-openapi.yml
  format: yaml
  label: Vonage Video API Archives API
  slug: vonage-video-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vonage-video/openapi/vonage-video-archives-api-openapi.yml
- filename: vonage-video-broadcasts-api-openapi.yml
  format: yaml
  label: Vonage Video API Broadcasts API
  slug: vonage-video-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vonage-video/openapi/vonage-video-broadcasts-api-openapi.yml
- filename: vonage-video-captions-api-openapi.yml
  format: yaml
  label: Vonage Video API Captions API
  slug: vonage-video-captions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vonage-video/openapi/vonage-video-captions-api-openapi.yml
- filename: vonage-video-moderation-api-openapi.yml
  format: yaml
  label: Vonage Video API Moderation API
  slug: vonage-video-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vonage-video/openapi/vonage-video-moderation-api-openapi.yml
- filename: vonage-video-render-api-openapi.yml
  format: yaml
  label: Vonage Video API Render API
  slug: vonage-video-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vonage-video/openapi/vonage-video-render-api-openapi.yml
- filename: vonage-video-sessions-api-openapi.yml
  format: yaml
  label: Vonage Video API Sessions API
  slug: vonage-video-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vonage-video/openapi/vonage-video-sessions-api-openapi.yml
- filename: vonage-video-signaling-api-openapi.yml
  format: yaml
  label: Vonage Video API Signaling API
  slug: vonage-video-signaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vonage-video/openapi/vonage-video-signaling-api-openapi.yml
- filename: vonage-video-sip-api-openapi.yml
  format: yaml
  label: Vonage Video API SIP API
  slug: vonage-video-sip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vonage-video/openapi/vonage-video-sip-api-openapi.yml
- filename: vonage-video-streams-api-openapi.yml
  format: yaml
  label: Vonage Video API Streams API
  slug: vonage-video-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vonage-video/openapi/vonage-video-streams-api-openapi.yml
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
  domain: vonage.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - atlassian
  - google
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Jan 28 01:11:18 2027 GMT
  host: www.vonage.com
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
- cert_expires: May 12 23:59:59 2027 GMT
  host: developer.vonage.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: video.api.vonage.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vonage Video API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vonage Video API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vonage Video API
provider_slug: vonage-video
slug: vonage-video-domain-security
source_filename: vonage-video-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vonage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:11:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.vonage.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: video.api.vonage.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: vonage.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vonage-video/security/vonage-video-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- WebRTC
- Live Streaming
- Real-Time Communication
- CPaaS
---
