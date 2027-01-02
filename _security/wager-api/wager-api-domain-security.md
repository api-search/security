---
api_specs:
- filename: wager-api-futures-api-openapi.yml
  format: yaml
  label: Wager API Futures API
  slug: wager-api-futures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wager-api/openapi/wager-api-futures-api-openapi.yml
- filename: wager-api-games-api-openapi.yml
  format: yaml
  label: Wager API Games API
  slug: wager-api-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wager-api/openapi/wager-api-games-api-openapi.yml
- filename: wager-api-odds-api-openapi.yml
  format: yaml
  label: Wager API Odds API
  slug: wager-api-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wager-api/openapi/wager-api-odds-api-openapi.yml
- filename: wager-api-players-api-openapi.yml
  format: yaml
  label: Wager API Players API
  slug: wager-api-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wager-api/openapi/wager-api-players-api-openapi.yml
- filename: wager-api-props-api-openapi.yml
  format: yaml
  label: Wager API Props API
  slug: wager-api-props-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wager-api/openapi/wager-api-props-api-openapi.yml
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
  domain: wagerapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 18:31:08 2027 GMT
  host: wagerapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.wagerapi.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wager API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wager API, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Wager API
provider_slug: wager-api
slug: wager-api-domain-security
source_filename: wager-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wagerapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:31:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wagerapi.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: wagerapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wager-api/security/wager-api-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Sports Betting
- Sports Odds
- Fantasy Sports
- Sports Data
- NFL
- NBA
- MLB
- NHL
- NCAA
---
