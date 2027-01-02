---
api_specs:
- filename: football-charts-openapi.yml
  format: yaml
  label: Football Charts REST API
  slug: football-charts-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/football-charts/openapi/football-charts-openapi.yml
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
  domain: football-charts.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 27 10:28:21 2027 GMT
  host: www.football-charts.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 12:12:56 2027 GMT
  host: api.football-charts.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 12:00:15 2027 GMT
  host: mcp.football-charts.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Football Charts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Football Charts, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Football Charts
provider_slug: football-charts
slug: football-charts-domain-security
source_filename: football-charts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.football-charts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 10:28:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.football-charts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 12:12:56 2027 GMT\n  hsts: false\n- host: mcp.football-charts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:00:15 2027 GMT\n  hsts: false\ndomains:\n- domain: football-charts.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/football-charts/security/football-charts-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Football
- Soccer
- Sports
- Sports Data
- Statistics
- Results
- Standings
- Fixtures
- Predictions
- Probability Models
- MonteCarlo
- MCP
- Agent-Native
---
