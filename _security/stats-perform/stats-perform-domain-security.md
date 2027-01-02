---
api_specs:
- filename: stats-perform-editorial-api-openapi.yml
  format: yaml
  label: Stats Perform Editorial API
  slug: stats-perform-editorial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stats-perform/openapi/stats-perform-editorial-api-openapi.yml
- filename: stats-perform-events-api-openapi.yml
  format: yaml
  label: Stats Perform Events API
  slug: stats-perform-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stats-perform/openapi/stats-perform-events-api-openapi.yml
- filename: stats-perform-players-api-openapi.yml
  format: yaml
  label: Stats Perform Players API
  slug: stats-perform-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stats-perform/openapi/stats-perform-players-api-openapi.yml
- filename: stats-perform-reference-data-api-openapi.yml
  format: yaml
  label: Stats Perform Reference Data API
  slug: stats-perform-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stats-perform/openapi/stats-perform-reference-data-api-openapi.yml
- filename: stats-perform-standings-api-openapi.yml
  format: yaml
  label: Stats Perform Standings API
  slug: stats-perform-standings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stats-perform/openapi/stats-perform-standings-api-openapi.yml
- filename: stats-perform-statistics-api-openapi.yml
  format: yaml
  label: Stats Perform Statistics API
  slug: stats-perform-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stats-perform/openapi/stats-perform-statistics-api-openapi.yml
- filename: stats-perform-teams-api-openapi.yml
  format: yaml
  label: Stats Perform Teams API
  slug: stats-perform-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stats-perform/openapi/stats-perform-teams-api-openapi.yml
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
  domain: stats.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 21:13:07 2027 GMT
  host: developer.stats.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 13:43:15 2027 GMT
  host: api.stats.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Stats Perform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stats Perform, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stats Perform
provider_slug: stats-perform
slug: stats-perform-domain-security
source_filename: stats-perform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.stats.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 21:13:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.stats.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:43:15 2027 GMT\n  hsts: null\ndomains:\n- domain: stats.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stats-perform/security/stats-perform-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sports
- Sports Data
- Football
- Baseball
- Basketball
- Hockey
- Soccer
- Golf
- Tennis
- Live Scores
- Statistics
- Sports Analytics
---
