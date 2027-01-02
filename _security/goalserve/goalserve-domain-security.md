---
api_specs:
- filename: goalserve-commentaries-api-openapi.yml
  format: yaml
  label: GoalServe Commentaries API
  slug: goalserve-commentaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goalserve/openapi/goalserve-commentaries-api-openapi.yml
- filename: goalserve-fixtures-api-openapi.yml
  format: yaml
  label: GoalServe Fixtures API
  slug: goalserve-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goalserve/openapi/goalserve-fixtures-api-openapi.yml
- filename: goalserve-player-data-api-openapi.yml
  format: yaml
  label: GoalServe Player Data API
  slug: goalserve-player-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goalserve/openapi/goalserve-player-data-api-openapi.yml
- filename: goalserve-standings-api-openapi.yml
  format: yaml
  label: GoalServe Standings API
  slug: goalserve-standings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goalserve/openapi/goalserve-standings-api-openapi.yml
- filename: goalserve-team-data-api-openapi.yml
  format: yaml
  label: GoalServe Team Data API
  slug: goalserve-team-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goalserve/openapi/goalserve-team-data-api-openapi.yml
- filename: goalserve-livescores-api-openapi.yml
  format: yaml
  label: GoalServe Livescores API
  slug: goalserve-livescores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goalserve/openapi/goalserve-livescores-api-openapi.yml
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
  domain: goalserve.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan  9 23:59:59 2027 GMT
  host: www.goalserve.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GoalServe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoalServe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GoalServe
provider_slug: goalserve
slug: goalserve-domain-security
source_filename: goalserve-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.goalserve.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: goalserve.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goalserve/security/goalserve-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Sports Data
- Live Scores
- Odds
- Fixtures
- Soccer
---
