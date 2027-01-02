---
api_specs:
- filename: therundown-v1-delta-api-openapi.yml
  format: yaml
  label: The Rundown V1 Delta API
  slug: therundown-v1-delta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v1-delta-api-openapi.yml
- filename: therundown-v1-events-api-openapi.yml
  format: yaml
  label: The Rundown V1 Events API
  slug: therundown-v1-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v1-events-api-openapi.yml
- filename: therundown-v1-lines-api-openapi.yml
  format: yaml
  label: The Rundown V1 Lines API
  slug: therundown-v1-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v1-lines-api-openapi.yml
- filename: therundown-v1-reference-api-openapi.yml
  format: yaml
  label: The Rundown V1 Reference API
  slug: therundown-v1-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v1-reference-api-openapi.yml
- filename: therundown-v1-sports-api-openapi.yml
  format: yaml
  label: The Rundown V1 Sports API
  slug: therundown-v1-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v1-sports-api-openapi.yml
- filename: therundown-v1-websocket-api-openapi.yml
  format: yaml
  label: The Rundown V1 WebSocket API
  slug: therundown-v1-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v1-websocket-api-openapi.yml
- filename: therundown-v2-events-api-openapi.yml
  format: yaml
  label: The Rundown V2 Events API
  slug: therundown-v2-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v2-events-api-openapi.yml
- filename: therundown-v2-markets-api-openapi.yml
  format: yaml
  label: The Rundown V2 Markets API
  slug: therundown-v2-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v2-markets-api-openapi.yml
- filename: therundown-v2-players-api-openapi.yml
  format: yaml
  label: The Rundown V2 Players API
  slug: therundown-v2-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v2-players-api-openapi.yml
- filename: therundown-v2-reference-api-openapi.yml
  format: yaml
  label: The Rundown V2 Reference API
  slug: therundown-v2-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v2-reference-api-openapi.yml
- filename: therundown-v2-sports-api-openapi.yml
  format: yaml
  label: The Rundown V2 Sports API
  slug: therundown-v2-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v2-sports-api-openapi.yml
- filename: therundown-v2-stats-api-openapi.yml
  format: yaml
  label: The Rundown V2 Stats API
  slug: therundown-v2-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v2-stats-api-openapi.yml
- filename: therundown-v2-teams-api-openapi.yml
  format: yaml
  label: The Rundown V2 Teams API
  slug: therundown-v2-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v2-teams-api-openapi.yml
- filename: therundown-v2-websocket-api-openapi.yml
  format: yaml
  label: The Rundown V2 WebSocket API
  slug: therundown-v2-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/therundown/openapi/therundown-v2-websocket-api-openapi.yml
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
  domain: therundown.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Mar  4 10:12:40 2027 GMT
  host: therundown.io
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Rundown Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Rundown, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Rundown
provider_slug: therundown
slug: therundown-domain-security
source_filename: therundown-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: therundown.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:12:40 2027 GMT\n  hsts: false\ndomains:\n- domain: therundown.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/therundown/security/therundown-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sports
- Betting
- Odds
- NFL
- NBA
- MLB
- NHL
- Soccer
- Real-Time
- Sports Data
- Sportsbook
---
