---
api_specs:
- filename: pinnfeed-io-account-api-openapi.yml
  format: yaml
  label: PinnFeed Account API
  slug: pinnfeed-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-account-api-openapi.yml
- filename: pinnfeed-io-closing-lines-api-openapi.yml
  format: yaml
  label: PinnFeed Closing lines API
  slug: pinnfeed-io-closing-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-closing-lines-api-openapi.yml
- filename: pinnfeed-io-mcp-api-openapi.yml
  format: yaml
  label: PinnFeed MCP API
  slug: pinnfeed-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-mcp-api-openapi.yml
- filename: pinnfeed-io-odds-api-openapi.yml
  format: yaml
  label: PinnFeed Odds API
  slug: pinnfeed-io-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-odds-api-openapi.yml
- filename: pinnfeed-io-opening-lines-api-openapi.yml
  format: yaml
  label: PinnFeed Opening lines API
  slug: pinnfeed-io-opening-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-opening-lines-api-openapi.yml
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
  domain: pinnfeed.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 10:02:24 2027 GMT
  host: pinnfeed.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PinnFeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PinnFeed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PinnFeed
provider_slug: pinnfeed-io
slug: pinnfeed-io-domain-security
source_filename: pinnfeed-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinnfeed.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 10:02:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pinnfeed.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinnfeed-io/security/pinnfeed-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports Betting
- Odds
- Sports Data
- Real-Time
- WebSocket
- MCP
---
