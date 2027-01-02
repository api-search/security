---
api_specs:
- filename: tubearchivist-appsettings-api-openapi.yml
  format: yaml
  label: Tube Archivist Appsettings API
  slug: tubearchivist-appsettings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-appsettings-api-openapi.yml
- filename: tubearchivist-channel-api-openapi.yml
  format: yaml
  label: Tube Archivist Channel API
  slug: tubearchivist-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-channel-api-openapi.yml
- filename: tubearchivist-download-api-openapi.yml
  format: yaml
  label: Tube Archivist Download API
  slug: tubearchivist-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-download-api-openapi.yml
- filename: tubearchivist-health-api-openapi.yml
  format: yaml
  label: Tube Archivist Health API
  slug: tubearchivist-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-health-api-openapi.yml
- filename: tubearchivist-media-api-openapi.yml
  format: yaml
  label: Tube Archivist Media API
  slug: tubearchivist-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-media-api-openapi.yml
- filename: tubearchivist-notification-api-openapi.yml
  format: yaml
  label: Tube Archivist Notification API
  slug: tubearchivist-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-notification-api-openapi.yml
- filename: tubearchivist-ping-api-openapi.yml
  format: yaml
  label: Tube Archivist Ping API
  slug: tubearchivist-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-ping-api-openapi.yml
- filename: tubearchivist-playlist-api-openapi.yml
  format: yaml
  label: Tube Archivist Playlist API
  slug: tubearchivist-playlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-playlist-api-openapi.yml
- filename: tubearchivist-refresh-api-openapi.yml
  format: yaml
  label: Tube Archivist Refresh API
  slug: tubearchivist-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-refresh-api-openapi.yml
- filename: tubearchivist-search-api-openapi.yml
  format: yaml
  label: Tube Archivist Search API
  slug: tubearchivist-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-search-api-openapi.yml
- filename: tubearchivist-stats-api-openapi.yml
  format: yaml
  label: Tube Archivist Stats API
  slug: tubearchivist-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-stats-api-openapi.yml
- filename: tubearchivist-task-api-openapi.yml
  format: yaml
  label: Tube Archivist Task API
  slug: tubearchivist-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-task-api-openapi.yml
- filename: tubearchivist-user-api-openapi.yml
  format: yaml
  label: Tube Archivist User API
  slug: tubearchivist-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-user-api-openapi.yml
- filename: tubearchivist-video-api-openapi.yml
  format: yaml
  label: Tube Archivist Video API
  slug: tubearchivist-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-video-api-openapi.yml
- filename: tubearchivist-watched-api-openapi.yml
  format: yaml
  label: Tube Archivist Watched API
  slug: tubearchivist-watched-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tubearchivist/openapi/tubearchivist-watched-api-openapi.yml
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
  domain: tubearchivist.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 10:02:12 2027 GMT
  host: tubearchivist.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 31 10:02:12 2027 GMT
  host: docs.tubearchivist.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tube Archivist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tube Archivist, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tube Archivist
provider_slug: tubearchivist
slug: tubearchivist-domain-security
source_filename: tubearchivist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tubearchivist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 10:02:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tubearchivist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 10:02:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tubearchivist.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tubearchivist/security/tubearchivist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Self-Hosted
- YouTube
- Media Server
- Open Source
---
