---
api_specs:
- filename: qobuz-albums-api-openapi.yml
  format: yaml
  label: Qobuz Albums API
  slug: qobuz-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-albums-api-openapi.yml
- filename: qobuz-artists-api-openapi.yml
  format: yaml
  label: Qobuz Artists API
  slug: qobuz-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-artists-api-openapi.yml
- filename: qobuz-authentication-api-openapi.yml
  format: yaml
  label: Qobuz Authentication API
  slug: qobuz-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-authentication-api-openapi.yml
- filename: qobuz-playlists-api-openapi.yml
  format: yaml
  label: Qobuz Playlists API
  slug: qobuz-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-playlists-api-openapi.yml
- filename: qobuz-search-api-openapi.yml
  format: yaml
  label: Qobuz Search API
  slug: qobuz-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-search-api-openapi.yml
- filename: qobuz-tracks-api-openapi.yml
  format: yaml
  label: Qobuz Tracks API
  slug: qobuz-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-tracks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: qobuz.com
  spf: true
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: www.qobuz.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Qobuz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qobuz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Qobuz
provider_slug: qobuz
slug: qobuz-domain-security
source_filename: qobuz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qobuz.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: qobuz.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qobuz/security/qobuz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Music Streaming
- Hi-Res Audio
- FLAC
- Lossless Audio
- Music Downloads
- Catalog Search
- Streaming URLs
- Music Metadata
- Audiophile
- France
- Music
---
