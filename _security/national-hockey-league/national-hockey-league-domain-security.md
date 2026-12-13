---
api_specs:
- filename: national-hockey-league-game-center-api-openapi.yml
  format: yaml
  label: National Hockey League Game Center API
  slug: national-hockey-league-game-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-hockey-league/openapi/national-hockey-league-game-center-api-openapi.yml
- filename: national-hockey-league-players-api-openapi.yml
  format: yaml
  label: National Hockey League Players API
  slug: national-hockey-league-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-hockey-league/openapi/national-hockey-league-players-api-openapi.yml
- filename: national-hockey-league-schedule-api-openapi.yml
  format: yaml
  label: National Hockey League Schedule API
  slug: national-hockey-league-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-hockey-league/openapi/national-hockey-league-schedule-api-openapi.yml
- filename: national-hockey-league-scores-api-openapi.yml
  format: yaml
  label: National Hockey League Scores API
  slug: national-hockey-league-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-hockey-league/openapi/national-hockey-league-scores-api-openapi.yml
- filename: national-hockey-league-standings-api-openapi.yml
  format: yaml
  label: National Hockey League Standings API
  slug: national-hockey-league-standings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-hockey-league/openapi/national-hockey-league-standings-api-openapi.yml
- filename: national-hockey-league-stats-api-openapi.yml
  format: yaml
  label: National Hockey League Stats API
  slug: national-hockey-league-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-hockey-league/openapi/national-hockey-league-stats-api-openapi.yml
- filename: national-hockey-league-teams-api-openapi.yml
  format: yaml
  label: National Hockey League Teams API
  slug: national-hockey-league-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-hockey-league/openapi/national-hockey-league-teams-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: nhl.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: nhle.com
  spf: true
hosts:
- cert_expires: Mar  7 19:59:14 2027 GMT
  host: www.nhl.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 22 06:02:17 2027 GMT
  host: api-web.nhle.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 22 06:02:17 2027 GMT
  host: api.nhle.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: National Hockey League Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Hockey League, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: National Hockey League
provider_slug: national-hockey-league
slug: national-hockey-league-domain-security
source_filename: national-hockey-league-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nhl.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 19:59:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-web.nhle.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 06:02:17 2027 GMT\n  hsts: null\n- host: api.nhle.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 06:02:17 2027 GMT\n  hsts: null\ndomains:\n- domain: nhl.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: nhle.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-hockey-league/security/national-hockey-league-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sports
- Hockey
- Entertainment
- Professional League
- Tickets
- Fantasy - Sports - Hockey - Entertainment - Professional League
---
