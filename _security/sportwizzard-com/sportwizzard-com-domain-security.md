---
api_specs:
- filename: sportwizzard-com-account-api-openapi.yml
  format: yaml
  label: SportWizzard Account API
  slug: sportwizzard-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-account-api-openapi.yml
- filename: sportwizzard-com-edges-arbitrage-api-openapi.yml
  format: yaml
  label: SportWizzard Edges & Arbitrage API
  slug: sportwizzard-com-edges-arbitrage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-edges-arbitrage-api-openapi.yml
- filename: sportwizzard-com-events-api-openapi.yml
  format: yaml
  label: SportWizzard Events API
  slug: sportwizzard-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-events-api-openapi.yml
- filename: sportwizzard-com-historical-api-openapi.yml
  format: yaml
  label: SportWizzard Historical API
  slug: sportwizzard-com-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-historical-api-openapi.yml
- filename: sportwizzard-com-odds-api-openapi.yml
  format: yaml
  label: SportWizzard Odds API
  slug: sportwizzard-com-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-odds-api-openapi.yml
- filename: sportwizzard-com-players-competitors-api-openapi.yml
  format: yaml
  label: SportWizzard Players & Competitors API
  slug: sportwizzard-com-players-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-players-competitors-api-openapi.yml
- filename: sportwizzard-com-reference-api-openapi.yml
  format: yaml
  label: SportWizzard Reference API
  slug: sportwizzard-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-reference-api-openapi.yml
- filename: sportwizzard-com-snapshot-api-openapi.yml
  format: yaml
  label: SportWizzard Snapshot API
  slug: sportwizzard-com-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-snapshot-api-openapi.yml
- filename: sportwizzard-com-stats-api-openapi.yml
  format: yaml
  label: SportWizzard Stats API
  slug: sportwizzard-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-stats-api-openapi.yml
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
  domain: sportwizzard.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 17:27:24 2027 GMT
  host: sportwizzard.com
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
- cert_expires: Jan 27 17:27:24 2027 GMT
  host: api.sportwizzard.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SportWizzard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SportWizzard, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SportWizzard
provider_slug: sportwizzard-com
slug: sportwizzard-com-domain-security
source_filename: sportwizzard-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sportwizzard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:27:24 2027 GMT\n  hsts: false\n- host: api.sportwizzard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:27:24 2027 GMT\n  hsts: null\ndomains:\n- domain: sportwizzard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sportwizzard-com/security/sportwizzard-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Sports
- Betting
- Data
- DFS
---
