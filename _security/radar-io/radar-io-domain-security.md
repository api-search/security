---
api_specs:
- filename: radar-io-addresses-api-openapi.yml
  format: yaml
  label: Radar Addresses API
  slug: radar-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radar-io/openapi/radar-io-addresses-api-openapi.yml
- filename: radar-io-events-api-openapi.yml
  format: yaml
  label: Radar Events API
  slug: radar-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radar-io/openapi/radar-io-events-api-openapi.yml
- filename: radar-io-geocoding-api-openapi.yml
  format: yaml
  label: Radar Geocoding API
  slug: radar-io-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radar-io/openapi/radar-io-geocoding-api-openapi.yml
- filename: radar-io-geofences-api-openapi.yml
  format: yaml
  label: Radar Geofences API
  slug: radar-io-geofences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radar-io/openapi/radar-io-geofences-api-openapi.yml
- filename: radar-io-routing-api-openapi.yml
  format: yaml
  label: Radar Routing API
  slug: radar-io-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radar-io/openapi/radar-io-routing-api-openapi.yml
- filename: radar-io-search-api-openapi.yml
  format: yaml
  label: Radar Search API
  slug: radar-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radar-io/openapi/radar-io-search-api-openapi.yml
- filename: radar-io-tiles-api-openapi.yml
  format: yaml
  label: Radar Tiles API
  slug: radar-io-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radar-io/openapi/radar-io-tiles-api-openapi.yml
- filename: radar-io-track-api-openapi.yml
  format: yaml
  label: Radar Track API
  slug: radar-io-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radar-io/openapi/radar-io-track-api-openapi.yml
- filename: radar-io-trips-api-openapi.yml
  format: yaml
  label: Radar Trips API
  slug: radar-io-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radar-io/openapi/radar-io-trips-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: radar.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: radar.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Feb 18 16:17:37 2027 GMT
  host: radar.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 12:02:16 2027 GMT
  host: api.radar.io
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Radar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Radar, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Radar
provider_slug: radar-io
slug: radar-io-domain-security
source_filename: radar-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: radar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 16:17:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.radar.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 12:02:16 2027 GMT\n  hsts: null\ndomains:\n- domain: radar.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: radar.io\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/radar-io/security/radar-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Location
- Geocoding
- Geofencing
- Maps
- Routing
- Geospatial
---
