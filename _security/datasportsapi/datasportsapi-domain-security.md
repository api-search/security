---
api_specs:
- filename: datasportsapi-catalog-api-openapi.yml
  format: yaml
  label: DataSportsAPI Catalog API
  slug: datasportsapi-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-catalog-api-openapi.yml
- filename: datasportsapi-discovery-api-openapi.yml
  format: yaml
  label: DataSportsAPI Discovery API
  slug: datasportsapi-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-discovery-api-openapi.yml
- filename: datasportsapi-exports-api-openapi.yml
  format: yaml
  label: DataSportsAPI Exports API
  slug: datasportsapi-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-exports-api-openapi.yml
- filename: datasportsapi-fixtures-api-openapi.yml
  format: yaml
  label: DataSportsAPI Fixtures API
  slug: datasportsapi-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-fixtures-api-openapi.yml
- filename: datasportsapi-leagues-api-openapi.yml
  format: yaml
  label: DataSportsAPI Leagues API
  slug: datasportsapi-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-leagues-api-openapi.yml
- filename: datasportsapi-livescores-api-openapi.yml
  format: yaml
  label: DataSportsAPI Livescores API
  slug: datasportsapi-livescores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-livescores-api-openapi.yml
- filename: datasportsapi-odds-api-openapi.yml
  format: yaml
  label: DataSportsAPI Odds API
  slug: datasportsapi-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-odds-api-openapi.yml
- filename: datasportsapi-people-api-openapi.yml
  format: yaml
  label: DataSportsAPI People API
  slug: datasportsapi-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-people-api-openapi.yml
- filename: datasportsapi-players-api-openapi.yml
  format: yaml
  label: DataSportsAPI Players API
  slug: datasportsapi-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-players-api-openapi.yml
- filename: datasportsapi-races-api-openapi.yml
  format: yaml
  label: DataSportsAPI Races API
  slug: datasportsapi-races-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-races-api-openapi.yml
- filename: datasportsapi-search-api-openapi.yml
  format: yaml
  label: DataSportsAPI Search API
  slug: datasportsapi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-search-api-openapi.yml
- filename: datasportsapi-teams-api-openapi.yml
  format: yaml
  label: DataSportsAPI Teams API
  slug: datasportsapi-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-teams-api-openapi.yml
- filename: datasportsapi-tracking-api-openapi.yml
  format: yaml
  label: DataSportsAPI Tracking API
  slug: datasportsapi-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-tracking-api-openapi.yml
- filename: datasportsapi-venues-api-openapi.yml
  format: yaml
  label: DataSportsAPI Venues API
  slug: datasportsapi-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-venues-api-openapi.yml
- filename: datasportsapi-websocket-api-openapi.yml
  format: yaml
  label: DataSportsAPI WebSocket API
  slug: datasportsapi-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasportsapi/openapi/datasportsapi-websocket-api-openapi.yml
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
  domain: datasportsapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 14 11:02:16 2027 GMT
  host: datasportsapi.com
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
- cert_expires: Feb 15 07:00:32 2027 GMT
  host: api.datasportsapi.com
  hsts: null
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
name: DataSportsAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataSportsAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DataSportsAPI
provider_slug: datasportsapi
slug: datasportsapi-domain-security
source_filename: datasportsapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datasportsapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:02:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.datasportsapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:00:32 2027 GMT\n  hsts: null\ndomains:\n- domain: datasportsapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datasportsapi/security/datasportsapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sports
- Live Data
- Real-Time
- JSON
---
