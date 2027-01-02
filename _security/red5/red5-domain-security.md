---
api_specs:
- filename: red5-webrtc-streaming-asyncapi.yml
  format: yaml
  label: Red5 Pro WebRTC SDK
  slug: webrtc-sdk
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/red5/asyncapi/red5-webrtc-streaming-asyncapi.yml
- filename: red5-admin-api-openapi.yml
  format: yaml
  label: Red5 Admin API
  slug: red5-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-admin-api-openapi.yml
- filename: red5-file-restreamer-api-openapi.yml
  format: yaml
  label: Red5 File Restreamer API
  slug: red5-file-restreamer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-file-restreamer-api-openapi.yml
- filename: red5-images-api-openapi.yml
  format: yaml
  label: Red5 Images API
  slug: red5-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-images-api-openapi.yml
- filename: red5-inputs-api-openapi.yml
  format: yaml
  label: Red5 Inputs API
  slug: red5-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-inputs-api-openapi.yml
- filename: red5-mixers-api-openapi.yml
  format: yaml
  label: Red5 Mixers API
  slug: red5-mixers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-mixers-api-openapi.yml
- filename: red5-provision-api-openapi.yml
  format: yaml
  label: Red5 Provision API
  slug: red5-provision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-provision-api-openapi.yml
- filename: red5-proxy-api-openapi.yml
  format: yaml
  label: Red5 Proxy API
  slug: red5-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-proxy-api-openapi.yml
- filename: red5-rtmp-restreamer-api-openapi.yml
  format: yaml
  label: Red5 RTMP Restreamer API
  slug: red5-rtmp-restreamer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-rtmp-restreamer-api-openapi.yml
- filename: red5-servlet-configuration-api-openapi.yml
  format: yaml
  label: Red5 Servlet Configuration API
  slug: red5-servlet-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-servlet-configuration-api-openapi.yml
- filename: red5-streams-api-openapi.yml
  format: yaml
  label: Red5 Streams API
  slug: red5-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-streams-api-openapi.yml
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
  domain: red5.net
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 21 20:07:13 2027 GMT
  host: www.red5.net
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Red5 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Red5, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Red5
provider_slug: red5
slug: red5-domain-security
source_filename: red5-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.red5.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:07:13 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: red5.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/red5/security/red5-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Live Streaming
- Media
- Real-Time
- RTMP
- Streaming
- Video
- WebRTC
---
