---
api_specs:
- filename: deezer-album-api-openapi.yml
  format: yaml
  label: Deezer Album API
  slug: deezer-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-album-api-openapi.yml
- filename: deezer-artist-api-openapi.yml
  format: yaml
  label: Deezer Artist API
  slug: deezer-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-artist-api-openapi.yml
- filename: deezer-chart-api-openapi.yml
  format: yaml
  label: Deezer Chart API
  slug: deezer-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-chart-api-openapi.yml
- filename: deezer-editorial-api-openapi.yml
  format: yaml
  label: Deezer Editorial API
  slug: deezer-editorial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-editorial-api-openapi.yml
- filename: deezer-genre-api-openapi.yml
  format: yaml
  label: Deezer Genre API
  slug: deezer-genre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-genre-api-openapi.yml
- filename: deezer-infos-api-openapi.yml
  format: yaml
  label: Deezer Infos API
  slug: deezer-infos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-infos-api-openapi.yml
- filename: deezer-playlist-api-openapi.yml
  format: yaml
  label: Deezer Playlist API
  slug: deezer-playlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-playlist-api-openapi.yml
- filename: deezer-radio-api-openapi.yml
  format: yaml
  label: Deezer Radio API
  slug: deezer-radio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-radio-api-openapi.yml
- filename: deezer-search-api-openapi.yml
  format: yaml
  label: Deezer Search API
  slug: deezer-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-search-api-openapi.yml
- filename: deezer-track-api-openapi.yml
  format: yaml
  label: Deezer Track API
  slug: deezer-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-track-api-openapi.yml
- filename: deezer-user-api-openapi.yml
  format: yaml
  label: Deezer User API
  slug: deezer-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deezer/openapi/deezer-user-api-openapi.yml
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
  domain: deezer.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: www.deezer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: developers.deezer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: api.deezer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Deezer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deezer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Deezer
provider_slug: deezer
slug: deezer-domain-security
source_filename: deezer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deezer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.deezer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.deezer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: deezer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deezer/security/deezer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Streaming
- Audio
- OAuth
- Catalog
- Playlists
- Authentication
---
