---
api_specs:
- filename: superviz-channels-api-openapi.yml
  format: yaml
  label: SuperViz Channels API
  slug: superviz-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superviz/openapi/superviz-channels-api-openapi.yml
- filename: superviz-comments-api-openapi.yml
  format: yaml
  label: SuperViz Comments API
  slug: superviz-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superviz/openapi/superviz-comments-api-openapi.yml
- filename: superviz-meetings-api-openapi.yml
  format: yaml
  label: SuperViz Meetings API
  slug: superviz-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superviz/openapi/superviz-meetings-api-openapi.yml
- filename: superviz-presence-api-openapi.yml
  format: yaml
  label: SuperViz Presence API
  slug: superviz-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superviz/openapi/superviz-presence-api-openapi.yml
- filename: superviz-realtime-api-openapi.yml
  format: yaml
  label: SuperViz Realtime API
  slug: superviz-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superviz/openapi/superviz-realtime-api-openapi.yml
- filename: superviz-rooms-api-openapi.yml
  format: yaml
  label: SuperViz Rooms API
  slug: superviz-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superviz/openapi/superviz-rooms-api-openapi.yml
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
  domain: superviz.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: superviz.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 21:24:04 2027 GMT
  host: docs.superviz.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: api.superviz.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SuperViz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuperViz, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: SuperViz
provider_slug: superviz
slug: superviz-domain-security
source_filename: superviz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superviz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: false\n- host: docs.superviz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:24:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.superviz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: superviz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superviz/security/superviz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real-Time
- Collaboration
- Presence
- Synchronization
- Video
- WebRTC
- SDK
---
