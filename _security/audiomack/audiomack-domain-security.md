---
api_specs:
- filename: audiomack-artist-api-openapi.yml
  format: yaml
  label: Audiomack Artist API
  slug: audiomack-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomack/openapi/audiomack-artist-api-openapi.yml
- filename: audiomack-chart-api-openapi.yml
  format: yaml
  label: Audiomack Chart API
  slug: audiomack-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomack/openapi/audiomack-chart-api-openapi.yml
- filename: audiomack-music-api-openapi.yml
  format: yaml
  label: Audiomack Music API
  slug: audiomack-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomack/openapi/audiomack-music-api-openapi.yml
- filename: audiomack-playlist-api-openapi.yml
  format: yaml
  label: Audiomack Playlist API
  slug: audiomack-playlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomack/openapi/audiomack-playlist-api-openapi.yml
- filename: audiomack-search-api-openapi.yml
  format: yaml
  label: Audiomack Search API
  slug: audiomack-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomack/openapi/audiomack-search-api-openapi.yml
- filename: audiomack-stats-api-openapi.yml
  format: yaml
  label: Audiomack Stats API
  slug: audiomack-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomack/openapi/audiomack-stats-api-openapi.yml
- filename: audiomack-user-api-openapi.yml
  format: yaml
  label: Audiomack User API
  slug: audiomack-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomack/openapi/audiomack-user-api-openapi.yml
- filename: audiomack-oauth-api-openapi.yml
  format: yaml
  label: Audiomack O Auth API
  slug: audiomack-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomack/openapi/audiomack-oauth-api-openapi.yml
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
  domain: audiomack.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jun  3 09:19:58 2027 GMT
  host: audiomack.com
  hsts: true
  hsts_max_age: 345600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 00:48:07 2027 GMT
  host: creators.audiomack.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 09:19:58 2027 GMT
  host: www.audiomack.com
  hsts: true
  hsts_max_age: 345600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Audiomack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Audiomack, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Audiomack
provider_slug: audiomack
slug: audiomack-domain-security
source_filename: audiomack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audiomack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 09:19:58 2027 GMT\n  hsts: true\n  hsts_max_age: 345600\n- host: creators.audiomack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 00:48:07 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.audiomack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 09:19:58 2027 GMT\n  hsts: true\n  hsts_max_age: 345600\ndomains:\n- domain: audiomack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/audiomack/security/audiomack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Music Streaming
- Audio
- Podcasts
- Hip-Hop
- Rap
- Afrobeats
- Reggae
- Dancehall
- R&B
- Electronic
- Charts
- Playlists
- Discovery
- Creator Economy
- Independent Artists
---
