---
api_specs:
- filename: dacast-analytics-api-openapi.yml
  format: yaml
  label: Dacast Analytics API
  slug: dacast-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dacast/openapi/dacast-analytics-api-openapi.yml
- filename: dacast-live-channels-api-openapi.yml
  format: yaml
  label: Dacast Live Channels API
  slug: dacast-live-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dacast/openapi/dacast-live-channels-api-openapi.yml
- filename: dacast-playlists-api-openapi.yml
  format: yaml
  label: Dacast Playlists API
  slug: dacast-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dacast/openapi/dacast-playlists-api-openapi.yml
- filename: dacast-vod-api-openapi.yml
  format: yaml
  label: Dacast VOD API
  slug: dacast-vod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dacast/openapi/dacast-vod-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "geotrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dacast.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - postman
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: www.dacast.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 16:32:32 2027 GMT
  host: docs.dacast.com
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
- cert_expires: Jun 22 23:59:59 2027 GMT
  host: developer.dacast.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dacast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dacast, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dacast
provider_slug: dacast
slug: dacast-domain-security
source_filename: dacast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dacast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: docs.dacast.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:32:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.dacast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dacast.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"geotrust.com\"\n  - 0 issue \"letsencrypt.org\"\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - postman\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dacast/security/dacast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Live Streaming
- Video
- VOD
- OTT
- Video Hosting
- Media
- Analytics
---
