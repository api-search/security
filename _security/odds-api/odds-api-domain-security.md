---
api_specs:
- filename: odds-api-account-api-openapi.yml
  format: yaml
  label: Odds API Account API
  slug: odds-api-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-account-api-openapi.yml
- filename: odds-api-betting-opportunities-api-openapi.yml
  format: yaml
  label: Odds API Betting opportunities API
  slug: odds-api-betting-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-betting-opportunities-api-openapi.yml
- filename: odds-api-catalog-api-openapi.yml
  format: yaml
  label: Odds API Catalog API
  slug: odds-api-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-catalog-api-openapi.yml
- filename: odds-api-prediction-markets-api-openapi.yml
  format: yaml
  label: Odds API Prediction markets API
  slug: odds-api-prediction-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-prediction-markets-api-openapi.yml
- filename: odds-api-racing-events-api-openapi.yml
  format: yaml
  label: Odds API Racing events API
  slug: odds-api-racing-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-racing-events-api-openapi.yml
- filename: odds-api-racing-odds-api-openapi.yml
  format: yaml
  label: Odds API Racing odds API
  slug: odds-api-racing-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-racing-odds-api-openapi.yml
- filename: odds-api-results-api-openapi.yml
  format: yaml
  label: Odds API Results API
  slug: odds-api-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-results-api-openapi.yml
- filename: odds-api-sports-events-api-openapi.yml
  format: yaml
  label: Odds API Sports events API
  slug: odds-api-sports-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-sports-events-api-openapi.yml
- filename: odds-api-sports-exchange-api-openapi.yml
  format: yaml
  label: Odds API Sports exchange API
  slug: odds-api-sports-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-sports-exchange-api-openapi.yml
- filename: odds-api-sports-odds-api-openapi.yml
  format: yaml
  label: Odds API Sports odds API
  slug: odds-api-sports-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-sports-odds-api-openapi.yml
- filename: odds-api-start-here-api-openapi.yml
  format: yaml
  label: Odds API Start here API
  slug: odds-api-start-here-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-start-here-api-openapi.yml
- filename: odds-api-status-api-openapi.yml
  format: yaml
  label: Odds API Status API
  slug: odds-api-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-status-api-openapi.yml
- filename: odds-api-widgets-api-openapi.yml
  format: yaml
  label: Odds API Widgets API
  slug: odds-api-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odds-api/openapi/odds-api-widgets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: odds-api.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 07:19:03 2027 GMT
  host: odds-api.net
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
- cert_expires: Mar 15 11:33:44 2027 GMT
  host: api.odds-api.net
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
name: Odds API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Odds API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Odds API
provider_slug: odds-api
slug: odds-api-domain-security
source_filename: odds-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: odds-api.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:19:03 2027 GMT\n  hsts: false\n- host: api.odds-api.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 11:33:44 2027 GMT\n  hsts: null\ndomains:\n- domain: odds-api.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/odds-api/security/odds-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sports
- Sports Betting
- Betting Odds
- Bookmaker Odds
- Live Odds
- Sportsbook
- Racing
- REST
- Server-Sent Events
- WebSocket
- OpenAPI
- MCP
- Agent-Native
- llms.txt
- SDK
- Postman
---
