---
api_specs:
- filename: oddsgrid-dev-account-api-openapi.yml
  format: yaml
  label: OddsGrid Account API
  slug: oddsgrid-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-account-api-openapi.yml
- filename: oddsgrid-dev-core-api-openapi.yml
  format: yaml
  label: OddsGrid Core API
  slug: oddsgrid-dev-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-core-api-openapi.yml
- filename: oddsgrid-dev-football-database-api-openapi.yml
  format: yaml
  label: OddsGrid Football database API
  slug: oddsgrid-dev-football-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-football-database-api-openapi.yml
- filename: oddsgrid-dev-multi-bookmaker-odds-api-openapi.yml
  format: yaml
  label: OddsGrid Multi-bookmaker odds API
  slug: oddsgrid-dev-multi-bookmaker-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-multi-bookmaker-odds-api-openapi.yml
- filename: oddsgrid-dev-odds-api-openapi.yml
  format: yaml
  label: OddsGrid Odds API
  slug: oddsgrid-dev-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-odds-api-openapi.yml
- filename: oddsgrid-dev-odds-history-api-openapi.yml
  format: yaml
  label: OddsGrid Odds history API
  slug: oddsgrid-dev-odds-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-odds-history-api-openapi.yml
- filename: oddsgrid-dev-public-api-openapi.yml
  format: yaml
  label: OddsGrid Public API
  slug: oddsgrid-dev-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-public-api-openapi.yml
- filename: oddsgrid-dev-statistics-api-openapi.yml
  format: yaml
  label: OddsGrid Statistics API
  slug: oddsgrid-dev-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-statistics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oddsgrid.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 10:54:59 2027 GMT
  host: oddsgrid.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OddsGrid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OddsGrid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: OddsGrid
provider_slug: oddsgrid-dev
slug: oddsgrid-dev-domain-security
source_filename: oddsgrid-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oddsgrid.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 10:54:59 2027 GMT\n  hsts: false\ndomains:\n- domain: oddsgrid.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oddsgrid-dev/security/oddsgrid-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Football
- Odds
- Data
---
