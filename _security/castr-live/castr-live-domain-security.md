---
api_specs:
- filename: castr-live-analytics-api-openapi.yml
  format: yaml
  label: Castr Analytics API
  slug: castr-live-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/castr-live/openapi/castr-live-analytics-api-openapi.yml
- filename: castr-live-live-streams-api-openapi.yml
  format: yaml
  label: Castr Live Streams API
  slug: castr-live-live-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/castr-live/openapi/castr-live-live-streams-api-openapi.yml
- filename: castr-live-sub-second-streams-api-openapi.yml
  format: yaml
  label: Castr Sub-Second Streams API
  slug: castr-live-sub-second-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/castr-live/openapi/castr-live-sub-second-streams-api-openapi.yml
- filename: castr-live-video-hosting-api-openapi.yml
  format: yaml
  label: Castr Video Hosting API
  slug: castr-live-video-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/castr-live/openapi/castr-live-video-hosting-api-openapi.yml
- filename: castr-live-webhooks-api-openapi.yml
  format: yaml
  label: Castr Webhooks API
  slug: castr-live-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/castr-live/openapi/castr-live-webhooks-api-openapi.yml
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
  domain: castr.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 09:09:22 2027 GMT
  host: castr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 03:57:14 2027 GMT
  host: developers.castr.com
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
- cert_expires: Dec 25 16:28:13 2026 GMT
  host: api.castr.com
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
name: Castr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Castr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Castr
provider_slug: castr-live
slug: castr-live-domain-security
source_filename: castr-live-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: castr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 09:09:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.castr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:57:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.castr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 16:28:13 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: castr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/castr-live/security/castr-live-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Live Streaming
- Multistreaming
- Video Hosting
- VOD
- Video
- Restreaming
- Sub-Second Streaming
- WebRTC
- Analytics
- Webhook
---
