---
api_specs:
- filename: parksby-io-occupancy-api-openapi.yml
  format: yaml
  label: Parksby Occupancy API
  slug: parksby-io-occupancy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parksby-io/openapi/parksby-io-occupancy-api-openapi.yml
- filename: parksby-io-reservations-api-openapi.yml
  format: yaml
  label: Parksby Reservations API
  slug: parksby-io-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parksby-io/openapi/parksby-io-reservations-api-openapi.yml
- filename: parksby-io-search-api-openapi.yml
  format: yaml
  label: Parksby Search API
  slug: parksby-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parksby-io/openapi/parksby-io-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: parksby.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 03:12:30 2027 GMT
  host: parksby.io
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
name: Parksby Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parksby, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Parksby
provider_slug: parksby-io
slug: parksby-io-domain-security
source_filename: parksby-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parksby.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:12:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: parksby.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parksby-io/security/parksby-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Parking
- Mobility
- Transportation
- Smart Cities
- EV Charging
- Reservations
- Webhook
- MCP
- Kenya
---
