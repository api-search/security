---
api_specs:
- filename: transcriptapi-com-youtube-channel-api-openapi.yml
  format: yaml
  label: transcriptapi-com YouTube channel API
  slug: transcriptapi-com-youtube-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-youtube-channel-api-openapi.yml
- filename: transcriptapi-com-youtube-playlist-api-openapi.yml
  format: yaml
  label: transcriptapi-com YouTube playlist API
  slug: transcriptapi-com-youtube-playlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-youtube-playlist-api-openapi.yml
- filename: transcriptapi-com-youtube-search-api-openapi.yml
  format: yaml
  label: transcriptapi-com YouTube search API
  slug: transcriptapi-com-youtube-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-youtube-search-api-openapi.yml
- filename: transcriptapi-com-youtube-transcript-api-openapi.yml
  format: yaml
  label: transcriptapi-com YouTube transcript API
  slug: transcriptapi-com-youtube-transcript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-youtube-transcript-api-openapi.yml
- filename: transcriptapi-com-youtube-video-api-openapi.yml
  format: yaml
  label: transcriptapi-com YouTube video API
  slug: transcriptapi-com-youtube-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-youtube-video-api-openapi.yml
- filename: transcriptapi-com-auth-api-openapi.yml
  format: yaml
  label: transcriptapi-com Auth API
  slug: transcriptapi-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-auth-api-openapi.yml
- filename: transcriptapi-com-channels-api-openapi.yml
  format: yaml
  label: transcriptapi-com Channels API
  slug: transcriptapi-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-channels-api-openapi.yml
- filename: transcriptapi-com-health-api-openapi.yml
  format: yaml
  label: transcriptapi-com Health API
  slug: transcriptapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-health-api-openapi.yml
- filename: transcriptapi-com-playlists-api-openapi.yml
  format: yaml
  label: transcriptapi-com Playlists API
  slug: transcriptapi-com-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-playlists-api-openapi.yml
- filename: transcriptapi-com-public-tools-api-openapi.yml
  format: yaml
  label: transcriptapi-com Public tools API
  slug: transcriptapi-com-public-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-public-tools-api-openapi.yml
- filename: transcriptapi-com-search-api-openapi.yml
  format: yaml
  label: transcriptapi-com Search API
  slug: transcriptapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-search-api-openapi.yml
- filename: transcriptapi-com-transcripts-api-openapi.yml
  format: yaml
  label: transcriptapi-com Transcripts API
  slug: transcriptapi-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-transcripts-api-openapi.yml
- filename: transcriptapi-com-webhooks-api-openapi.yml
  format: yaml
  label: transcriptapi-com Webhooks API
  slug: transcriptapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-com/openapi/transcriptapi-com-webhooks-api-openapi.yml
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
  domain: transcriptapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 08:14:57 2027 GMT
  host: transcriptapi.com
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
name: transcriptapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for transcriptapi-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: transcriptapi-com
provider_slug: transcriptapi-com
slug: transcriptapi-com-domain-security
source_filename: transcriptapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transcriptapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:14:57 2027 GMT\n  hsts: false\ndomains:\n- domain: transcriptapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transcriptapi-com/security/transcriptapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Transcripts
- YouTube API
- Search
- Content Extraction
---
