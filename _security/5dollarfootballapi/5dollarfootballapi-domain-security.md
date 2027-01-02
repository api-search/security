---
api_specs:
- filename: 5dollarfootballapi-bookmakers-api-openapi.yml
  format: yaml
  label: 5DollarFootballAPI Bookmakers API
  slug: 5dollarfootballapi-bookmakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/5dollarfootballapi/openapi/5dollarfootballapi-bookmakers-api-openapi.yml
- filename: 5dollarfootballapi-countries-api-openapi.yml
  format: yaml
  label: 5DollarFootballAPI Countries API
  slug: 5dollarfootballapi-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/5dollarfootballapi/openapi/5dollarfootballapi-countries-api-openapi.yml
- filename: 5dollarfootballapi-fixtures-api-openapi.yml
  format: yaml
  label: 5DollarFootballAPI Fixtures API
  slug: 5dollarfootballapi-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/5dollarfootballapi/openapi/5dollarfootballapi-fixtures-api-openapi.yml
- filename: 5dollarfootballapi-leagues-api-openapi.yml
  format: yaml
  label: 5DollarFootballAPI Leagues API
  slug: 5dollarfootballapi-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/5dollarfootballapi/openapi/5dollarfootballapi-leagues-api-openapi.yml
- filename: 5dollarfootballapi-standings-api-openapi.yml
  format: yaml
  label: 5DollarFootballAPI Standings API
  slug: 5dollarfootballapi-standings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/5dollarfootballapi/openapi/5dollarfootballapi-standings-api-openapi.yml
- filename: 5dollarfootballapi-status-api-openapi.yml
  format: yaml
  label: 5DollarFootballAPI Status API
  slug: 5dollarfootballapi-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/5dollarfootballapi/openapi/5dollarfootballapi-status-api-openapi.yml
- filename: 5dollarfootballapi-teams-api-openapi.yml
  format: yaml
  label: 5DollarFootballAPI Teams API
  slug: 5dollarfootballapi-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/5dollarfootballapi/openapi/5dollarfootballapi-teams-api-openapi.yml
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
  domain: 5dollarfootballapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 10:00:16 2027 GMT
  host: 5dollarfootballapi.com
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
- cert_expires: Feb  5 10:00:16 2027 GMT
  host: api.5dollarfootballapi.com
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
name: 5DollarFootballAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 5DollarFootballAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 5DollarFootballAPI
provider_slug: 5dollarfootballapi
slug: 5dollarfootballapi-domain-security
source_filename: 5dollarfootballapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 5dollarfootballapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 10:00:16 2027 GMT\n  hsts: false\n- host: api.5dollarfootballapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 10:00:16 2027 GMT\n  hsts: null\ndomains:\n- domain: 5dollarfootballapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/5dollarfootballapi/security/5dollarfootballapi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Football
- Soccer
- Sports
- Sports Data
- Live Scores
- Fixtures
- Standings
- Statistics
- Odds
- Bookmakers
---
