---
api_specs:
- filename: transcript-yt-com-languages-api-openapi.yml
  format: yaml
  label: transcript-yt-com Languages API
  slug: transcript-yt-com-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcript-yt-com/openapi/transcript-yt-com-languages-api-openapi.yml
- filename: transcript-yt-com-playlist-api-openapi.yml
  format: yaml
  label: transcript-yt-com Playlist API
  slug: transcript-yt-com-playlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcript-yt-com/openapi/transcript-yt-com-playlist-api-openapi.yml
- filename: transcript-yt-com-search-api-openapi.yml
  format: yaml
  label: transcript-yt-com Search API
  slug: transcript-yt-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcript-yt-com/openapi/transcript-yt-com-search-api-openapi.yml
- filename: transcript-yt-com-summary-api-openapi.yml
  format: yaml
  label: transcript-yt-com Summary API
  slug: transcript-yt-com-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcript-yt-com/openapi/transcript-yt-com-summary-api-openapi.yml
- filename: transcript-yt-com-transcript-api-openapi.yml
  format: yaml
  label: transcript-yt-com Transcript API
  slug: transcript-yt-com-transcript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcript-yt-com/openapi/transcript-yt-com-transcript-api-openapi.yml
- filename: transcript-yt-com-transcripts-api-openapi.yml
  format: yaml
  label: transcript-yt-com Transcripts API
  slug: transcript-yt-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcript-yt-com/openapi/transcript-yt-com-transcripts-api-openapi.yml
- filename: transcript-yt-com-usage-api-openapi.yml
  format: yaml
  label: transcript-yt-com Usage API
  slug: transcript-yt-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcript-yt-com/openapi/transcript-yt-com-usage-api-openapi.yml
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
  domain: transcript-yt.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 06:44:12 2027 GMT
  host: transcript-yt.com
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
name: transcript-yt-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for transcript-yt-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: transcript-yt-com
provider_slug: transcript-yt-com
slug: transcript-yt-com-domain-security
source_filename: transcript-yt-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transcript-yt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 06:44:12 2027 GMT\n  hsts: false\ndomains:\n- domain: transcript-yt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transcript-yt-com/security/transcript-yt-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- YouTube
- Transcript
- MCP
---
