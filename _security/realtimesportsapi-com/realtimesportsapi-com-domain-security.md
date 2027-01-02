---
api_specs:
- filename: realtimesportsapi-com-athletes-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com Athletes API
  slug: realtimesportsapi-com-athletes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-athletes-api-openapi.yml
- filename: realtimesportsapi-com-events-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com Events API
  slug: realtimesportsapi-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-events-api-openapi.yml
- filename: realtimesportsapi-com-injuries-availability-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com Injuries & Availability API
  slug: realtimesportsapi-com-injuries-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-injuries-availability-api-openapi.yml
- filename: realtimesportsapi-com-news-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com News API
  slug: realtimesportsapi-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-news-api-openapi.yml
- filename: realtimesportsapi-com-odds-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com Odds API
  slug: realtimesportsapi-com-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-odds-api-openapi.yml
- filename: realtimesportsapi-com-plays-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com Plays API
  slug: realtimesportsapi-com-plays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-plays-api-openapi.yml
- filename: realtimesportsapi-com-seasons-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com Seasons API
  slug: realtimesportsapi-com-seasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-seasons-api-openapi.yml
- filename: realtimesportsapi-com-sports-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com Sports API
  slug: realtimesportsapi-com-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-sports-api-openapi.yml
- filename: realtimesportsapi-com-teams-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com Teams API
  slug: realtimesportsapi-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-teams-api-openapi.yml
- filename: realtimesportsapi-com-transactions-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com Transactions API
  slug: realtimesportsapi-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-transactions-api-openapi.yml
- filename: realtimesportsapi-com-webhooks-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com Webhooks API
  slug: realtimesportsapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-webhooks-api-openapi.yml
- filename: realtimesportsapi-com-websocket-api-openapi.yml
  format: yaml
  label: realtimesportsapi-com WebSocket API
  slug: realtimesportsapi-com-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtimesportsapi-com/openapi/realtimesportsapi-com-websocket-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: realtimesportsapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 03:40:18 2027 GMT
  host: www.realtimesportsapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: realtimesportsapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for realtimesportsapi-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: realtimesportsapi-com
provider_slug: realtimesportsapi-com
slug: realtimesportsapi-com-domain-security
source_filename: realtimesportsapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.realtimesportsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:40:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: realtimesportsapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realtimesportsapi-com/security/realtimesportsapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Sports
- Real-Time
- Betting
---
