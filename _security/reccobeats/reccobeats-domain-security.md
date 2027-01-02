---
api_specs:
- filename: reccobeats-album-api-openapi.yml
  format: yaml
  label: ReccoBeats Album API
  slug: reccobeats-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reccobeats/openapi/reccobeats-album-api-openapi.yml
- filename: reccobeats-artist-api-openapi.yml
  format: yaml
  label: ReccoBeats Artist API
  slug: reccobeats-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reccobeats/openapi/reccobeats-artist-api-openapi.yml
- filename: reccobeats-audio-analysis-api-openapi.yml
  format: yaml
  label: ReccoBeats Audio Analysis API
  slug: reccobeats-audio-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reccobeats/openapi/reccobeats-audio-analysis-api-openapi.yml
- filename: reccobeats-audio-features-api-openapi.yml
  format: yaml
  label: ReccoBeats Audio Features API
  slug: reccobeats-audio-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reccobeats/openapi/reccobeats-audio-features-api-openapi.yml
- filename: reccobeats-recommendation-api-openapi.yml
  format: yaml
  label: ReccoBeats Recommendation API
  slug: reccobeats-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reccobeats/openapi/reccobeats-recommendation-api-openapi.yml
- filename: reccobeats-track-api-openapi.yml
  format: yaml
  label: ReccoBeats Track API
  slug: reccobeats-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reccobeats/openapi/reccobeats-track-api-openapi.yml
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
  domain: reccobeats.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 15:05:28 2027 GMT
  host: reccobeats.com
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
- cert_expires: Mar  8 15:05:28 2027 GMT
  host: api.reccobeats.com
  hsts: null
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
name: ReccoBeats Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReccoBeats, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ReccoBeats
provider_slug: reccobeats
slug: reccobeats-domain-security
source_filename: reccobeats-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reccobeats.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 15:05:28 2027 GMT\n  hsts: false\n- host: api.reccobeats.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 15:05:28 2027 GMT\n  hsts: null\ndomains:\n- domain: reccobeats.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reccobeats/security/reccobeats-domain-security.yml
summary_line: TLSv1.3
tags:
- Music
- Recommendations
- Audio Features
- Audio Analysis
- Music Database
- Spotify Alternative
---
