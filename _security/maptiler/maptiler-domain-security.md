---
api_specs:
- filename: maptiler-maps-api-openapi.yml
  format: yaml
  label: MapTiler Maps API
  slug: maptiler-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-maps-api-openapi.yml
- filename: maptiler-tiles-api-openapi.yml
  format: yaml
  label: MapTiler Tiles API
  slug: maptiler-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-tiles-api-openapi.yml
- filename: maptiler-geocoding-api-openapi.yml
  format: yaml
  label: MapTiler Geocoding API
  slug: maptiler-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-geocoding-api-openapi.yml
- filename: maptiler-static-maps-api-openapi.yml
  format: yaml
  label: MapTiler Static Maps API
  slug: maptiler-static-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-static-maps-api-openapi.yml
- filename: maptiler-elevation-api-openapi.yml
  format: yaml
  label: MapTiler Elevation API
  slug: maptiler-elevation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-elevation-api-openapi.yml
- filename: maptiler-geolocation-api-openapi.yml
  format: yaml
  label: MapTiler Geolocation API
  slug: maptiler-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-geolocation-api-openapi.yml
- filename: maptiler-coordinates-api-openapi.yml
  format: yaml
  label: MapTiler Coordinates API
  slug: maptiler-coordinates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-coordinates-api-openapi.yml
- filename: maptiler-coordinates-api-openapi.yml
  format: yaml
  label: MapTiler Coordinates API
  slug: maptiler-coordinates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-coordinates-api-openapi.yml
- filename: maptiler-data-api-openapi.yml
  format: yaml
  label: MapTiler Data API
  slug: maptiler-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-data-api-openapi.yml
- filename: maptiler-elevation-api-openapi.yml
  format: yaml
  label: MapTiler Elevation API
  slug: maptiler-elevation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-elevation-api-openapi.yml
- filename: maptiler-geocoding-api-openapi.yml
  format: yaml
  label: MapTiler Geocoding API
  slug: maptiler-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-geocoding-api-openapi.yml
- filename: maptiler-geolocation-api-openapi.yml
  format: yaml
  label: MapTiler Geolocation API
  slug: maptiler-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-geolocation-api-openapi.yml
- filename: maptiler-images-api-openapi.yml
  format: yaml
  label: MapTiler Images API
  slug: maptiler-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-images-api-openapi.yml
- filename: maptiler-maps-api-openapi.yml
  format: yaml
  label: MapTiler Maps API
  slug: maptiler-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-maps-api-openapi.yml
- filename: maptiler-other-api-openapi.yml
  format: yaml
  label: MapTiler Other API
  slug: maptiler-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-other-api-openapi.yml
- filename: maptiler-static-maps-api-openapi.yml
  format: yaml
  label: MapTiler Static maps API
  slug: maptiler-static-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-static-maps-api-openapi.yml
- filename: maptiler-tiles-api-openapi.yml
  format: yaml
  label: MapTiler Tiles API
  slug: maptiler-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-tiles-api-openapi.yml
- filename: maptiler-weather-api-openapi.yml
  format: yaml
  label: MapTiler Weather API
  slug: maptiler-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maptiler/openapi/maptiler-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: maptiler.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  9 15:49:47 2027 GMT
  host: www.maptiler.com
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb  9 15:49:47 2027 GMT
  host: api.maptiler.com
  hsts: true
  hsts_max_age: 2592000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MapTiler Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MapTiler, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: MapTiler
provider_slug: maptiler
slug: maptiler-domain-security
source_filename: maptiler-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.maptiler.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:49:47 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.maptiler.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:49:47 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: maptiler.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/maptiler/security/maptiler-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Maps
- Geospatial
- Tiles
- Vector Tiles
- Satellite Imagery
- Geocoding
- Reverse Geocoding
- Static Maps
- Elevation
- Geolocation
- Coordinate Transformation
- GIS
- Mapping Platform
---
