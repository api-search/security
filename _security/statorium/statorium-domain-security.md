---
api_specs:
- filename: statorium-games-api-openapi.yml
  format: yaml
  label: Statorium Games API
  slug: statorium-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorium/openapi/statorium-games-api-openapi.yml
- filename: statorium-leagues-api-openapi.yml
  format: yaml
  label: Statorium Leagues API
  slug: statorium-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorium/openapi/statorium-leagues-api-openapi.yml
- filename: statorium-matches-api-openapi.yml
  format: yaml
  label: Statorium Matches API
  slug: statorium-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorium/openapi/statorium-matches-api-openapi.yml
- filename: statorium-news-api-openapi.yml
  format: yaml
  label: Statorium News API
  slug: statorium-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorium/openapi/statorium-news-api-openapi.yml
- filename: statorium-players-api-openapi.yml
  format: yaml
  label: Statorium Players API
  slug: statorium-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorium/openapi/statorium-players-api-openapi.yml
- filename: statorium-seasons-api-openapi.yml
  format: yaml
  label: Statorium Seasons API
  slug: statorium-seasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorium/openapi/statorium-seasons-api-openapi.yml
- filename: statorium-standings-api-openapi.yml
  format: yaml
  label: Statorium Standings API
  slug: statorium-standings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorium/openapi/statorium-standings-api-openapi.yml
- filename: statorium-teams-api-openapi.yml
  format: yaml
  label: Statorium Teams API
  slug: statorium-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorium/openapi/statorium-teams-api-openapi.yml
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
  domain: statorium.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 08:22:22 2027 GMT
  host: statorium.com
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
- cert_expires: Jan 25 12:48:41 2027 GMT
  host: api.statorium.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Statorium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Statorium, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Statorium
provider_slug: statorium
slug: statorium-domain-security
source_filename: statorium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: statorium.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 08:22:22 2027 GMT\n  hsts: false\n- host: api.statorium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:48:41 2027 GMT\n  hsts: false\ndomains:\n- domain: statorium.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statorium/security/statorium-domain-security.yml
summary_line: TLSv1.3
tags:
- Sports
- Sports Data
- Football
- Soccer
- Basketball
- American Football
- Live Scores
- Statistics
---
