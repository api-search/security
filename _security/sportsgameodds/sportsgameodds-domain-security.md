---
api_specs:
- filename: sportsgameodds-leagues-api-openapi.yml
  format: yaml
  label: SportsGameOdds Leagues API
  slug: sportsgameodds-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsgameodds/openapi/sportsgameodds-leagues-api-openapi.yml
- filename: sportsgameodds-markets-api-openapi.yml
  format: yaml
  label: SportsGameOdds Markets API
  slug: sportsgameodds-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsgameodds/openapi/sportsgameodds-markets-api-openapi.yml
- filename: sportsgameodds-players-api-openapi.yml
  format: yaml
  label: SportsGameOdds Players API
  slug: sportsgameodds-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsgameodds/openapi/sportsgameodds-players-api-openapi.yml
- filename: sportsgameodds-sports-api-openapi.yml
  format: yaml
  label: SportsGameOdds Sports API
  slug: sportsgameodds-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsgameodds/openapi/sportsgameodds-sports-api-openapi.yml
- filename: sportsgameodds-stats-api-openapi.yml
  format: yaml
  label: SportsGameOdds Stats API
  slug: sportsgameodds-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsgameodds/openapi/sportsgameodds-stats-api-openapi.yml
- filename: sportsgameodds-teams-api-openapi.yml
  format: yaml
  label: SportsGameOdds Teams API
  slug: sportsgameodds-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsgameodds/openapi/sportsgameodds-teams-api-openapi.yml
- filename: sportsgameodds-account-api-openapi.yml
  format: yaml
  label: SportsGameOdds Account API
  slug: sportsgameodds-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsgameodds/openapi/sportsgameodds-account-api-openapi.yml
- filename: sportsgameodds-events-api-openapi.yml
  format: yaml
  label: SportsGameOdds Events API
  slug: sportsgameodds-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsgameodds/openapi/sportsgameodds-events-api-openapi.yml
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
  domain: sportsgameodds.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb  9 18:00:25 2027 GMT
  host: sportsgameodds.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 18:00:25 2027 GMT
  host: api.sportsgameodds.com
  hsts: true
  hsts_max_age: 31536000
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
name: SportsGameOdds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SportsGameOdds, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SportsGameOdds
provider_slug: sportsgameodds
slug: sportsgameodds-domain-security
source_filename: sportsgameodds-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sportsgameodds.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:00:25 2027 GMT\n  hsts: false\n- host: api.sportsgameodds.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:00:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sportsgameodds.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sportsgameodds/security/sportsgameodds-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sports Betting
- Odds
- Sports Data
- Fantasy Sports
- Gambling
---
