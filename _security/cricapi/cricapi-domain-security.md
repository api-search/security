---
api_specs:
- filename: cricapi-fantasy-api-openapi.yml
  format: yaml
  label: CricAPI Fantasy API
  slug: cricapi-fantasy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cricapi/openapi/cricapi-fantasy-api-openapi.yml
- filename: cricapi-generic-api-openapi.yml
  format: yaml
  label: CricAPI Generic API
  slug: cricapi-generic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cricapi/openapi/cricapi-generic-api-openapi.yml
- filename: cricapi-info-api-openapi.yml
  format: yaml
  label: CricAPI Info API
  slug: cricapi-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cricapi/openapi/cricapi-info-api-openapi.yml
- filename: cricapi-matches-api-openapi.yml
  format: yaml
  label: CricAPI Matches API
  slug: cricapi-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cricapi/openapi/cricapi-matches-api-openapi.yml
- filename: cricapi-players-api-openapi.yml
  format: yaml
  label: CricAPI Players API
  slug: cricapi-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cricapi/openapi/cricapi-players-api-openapi.yml
- filename: cricapi-series-api-openapi.yml
  format: yaml
  label: CricAPI Series API
  slug: cricapi-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cricapi/openapi/cricapi-series-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: cricapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cricketdata.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Mar 10 05:49:27 2027 GMT
  host: www.cricapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 22 16:46:13 2027 GMT
  host: cricketdata.org
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 30 14:45:42 2027 GMT
  host: api.cricapi.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CricAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CricAPI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CricAPI
provider_slug: cricapi
slug: cricapi-domain-security
source_filename: cricapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cricapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 10 05:49:27 2027 GMT\n  hsts: false\n- host: cricketdata.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 22 16:46:13 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.cricapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 30 14:45:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: cricapi.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cricketdata.org\n  dnssec: false\n  dnssec_validated: false\n \
  \ caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cricapi/security/cricapi-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Cricket
- Sports
- Live Scores
- Player Statistics
- Match Data
- Fantasy Cricket
- Ball-By-Ball
- Team Rankings
- Schedule
- Sports Data
---
