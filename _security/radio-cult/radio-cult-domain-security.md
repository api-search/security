---
api_specs:
- filename: radio-cult-artists-api-openapi.yml
  format: yaml
  label: Radio Cult Artists API
  slug: radio-cult-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-cult/openapi/radio-cult-artists-api-openapi.yml
- filename: radio-cult-media-api-openapi.yml
  format: yaml
  label: Radio Cult Media API
  slug: radio-cult-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-cult/openapi/radio-cult-media-api-openapi.yml
- filename: radio-cult-playlists-api-openapi.yml
  format: yaml
  label: Radio Cult Playlists API
  slug: radio-cult-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-cult/openapi/radio-cult-playlists-api-openapi.yml
- filename: radio-cult-recordings-api-openapi.yml
  format: yaml
  label: Radio Cult Recordings API
  slug: radio-cult-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-cult/openapi/radio-cult-recordings-api-openapi.yml
- filename: radio-cult-schedule-api-openapi.yml
  format: yaml
  label: Radio Cult Schedule API
  slug: radio-cult-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-cult/openapi/radio-cult-schedule-api-openapi.yml
- filename: radio-cult-streaming-api-openapi.yml
  format: yaml
  label: Radio Cult Streaming API
  slug: radio-cult-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-cult/openapi/radio-cult-streaming-api-openapi.yml
- filename: radio-cult-tags-api-openapi.yml
  format: yaml
  label: Radio Cult Tags API
  slug: radio-cult-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-cult/openapi/radio-cult-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issue "amazonaws.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: radiocult.fm
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: radiocult.fm
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 23 09:32:24 2027 GMT
  host: www.radiocult.fm
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: api.radiocult.fm
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Radio Cult Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Radio Cult, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Radio Cult
provider_slug: radio-cult
slug: radio-cult-domain-security
source_filename: radio-cult-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: radiocult.fm\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.radiocult.fm\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:32:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.radiocult.fm\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: radiocult.fm\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: false\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/radio-cult/security/radio-cult-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Radio
- Streaming
- Audio
- Music
- Broadcasting
---
