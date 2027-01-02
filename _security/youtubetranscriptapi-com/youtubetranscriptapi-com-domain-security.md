---
api_specs:
- filename: youtubetranscriptapi-com-account-api-openapi.yml
  format: yaml
  label: YouTube Transcript API Account API
  slug: youtubetranscriptapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youtubetranscriptapi-com/openapi/youtubetranscriptapi-com-account-api-openapi.yml
- filename: youtubetranscriptapi-com-channels-api-openapi.yml
  format: yaml
  label: YouTube Transcript API Channels API
  slug: youtubetranscriptapi-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youtubetranscriptapi-com/openapi/youtubetranscriptapi-com-channels-api-openapi.yml
- filename: youtubetranscriptapi-com-playlists-api-openapi.yml
  format: yaml
  label: YouTube Transcript API Playlists API
  slug: youtubetranscriptapi-com-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youtubetranscriptapi-com/openapi/youtubetranscriptapi-com-playlists-api-openapi.yml
- filename: youtubetranscriptapi-com-search-api-openapi.yml
  format: yaml
  label: YouTube Transcript API Search API
  slug: youtubetranscriptapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youtubetranscriptapi-com/openapi/youtubetranscriptapi-com-search-api-openapi.yml
- filename: youtubetranscriptapi-com-transcripts-api-openapi.yml
  format: yaml
  label: YouTube Transcript API Transcripts API
  slug: youtubetranscriptapi-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youtubetranscriptapi-com/openapi/youtubetranscriptapi-com-transcripts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: youtubetranscriptapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 06:48:21 2027 GMT
  host: youtubetranscriptapi.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: YouTube Transcript API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YouTube Transcript API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: YouTube Transcript API
provider_slug: youtubetranscriptapi-com
slug: youtubetranscriptapi-com-domain-security
source_filename: youtubetranscriptapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: youtubetranscriptapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:48:21 2027 GMT\n  hsts: false\ndomains:\n- domain: youtubetranscriptapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/youtubetranscriptapi-com/security/youtubetranscriptapi-com-domain-security.yml
summary_line: TLSv1.3
tags:
- YouTube
- Transcripts
- MCP
- Artificial Intelligence
---
