---
api_specs:
- filename: soundstripe-categories-api-openapi.yml
  format: yaml
  label: Soundstripe Categories API
  slug: soundstripe-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstripe/openapi/soundstripe-categories-api-openapi.yml
- filename: soundstripe-playlists-api-openapi.yml
  format: yaml
  label: Soundstripe Playlists API
  slug: soundstripe-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstripe/openapi/soundstripe-playlists-api-openapi.yml
- filename: soundstripe-private-playlists-api-openapi.yml
  format: yaml
  label: Soundstripe Private Playlists API
  slug: soundstripe-private-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstripe/openapi/soundstripe-private-playlists-api-openapi.yml
- filename: soundstripe-songs-api-openapi.yml
  format: yaml
  label: Soundstripe Songs API
  slug: soundstripe-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstripe/openapi/soundstripe-songs-api-openapi.yml
- filename: soundstripe-sound-effects-api-openapi.yml
  format: yaml
  label: Soundstripe Sound Effects API
  slug: soundstripe-sound-effects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstripe/openapi/soundstripe-sound-effects-api-openapi.yml
- filename: soundstripe-supe-assets-api-openapi.yml
  format: yaml
  label: Soundstripe Supe Assets API
  slug: soundstripe-supe-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstripe/openapi/soundstripe-supe-assets-api-openapi.yml
- filename: soundstripe-supe-search-api-openapi.yml
  format: yaml
  label: Soundstripe Supe Search API
  slug: soundstripe-supe-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstripe/openapi/soundstripe-supe-search-api-openapi.yml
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
  domain: soundstripe.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb  8 11:55:10 2027 GMT
  host: www.soundstripe.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 04:12:58 2027 GMT
  host: docs.soundstripe.com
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
- cert_expires: Feb  8 11:55:10 2027 GMT
  host: api.soundstripe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Soundstripe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Soundstripe, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Soundstripe
provider_slug: soundstripe
slug: soundstripe-domain-security
source_filename: soundstripe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.soundstripe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:55:10 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: docs.soundstripe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:12:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.soundstripe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:55:10 2027 GMT\n  hsts: null\ndomains:\n- domain: soundstripe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soundstripe/security/soundstripe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Sound Effects
- Stock Video
- Royalty-Free
- Licensing
- Subscription
- Creators
- Content Creation
- Video Production
- Podcasts
- AI Music Supervisor
- Stems
---
