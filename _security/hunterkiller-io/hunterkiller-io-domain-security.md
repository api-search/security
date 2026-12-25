---
api_specs:
- filename: hunterkiller-io-public-api-openapi.yml
  format: yaml
  label: Hunter Killer Public API
  slug: public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-public-api-openapi.yml
- filename: hunterkiller-io-levels-api-openapi.yml
  format: yaml
  label: Hunter Killer Liquidation Levels API
  slug: levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-levels-api-openapi.yml
- filename: hunterkiller-io-agents-api-openapi.yml
  format: yaml
  label: Hunter Killer Agents API
  slug: hunterkiller-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-agents-api-openapi.yml
- filename: hunterkiller-io-desk-read-api-openapi.yml
  format: yaml
  label: Hunter Killer Desk Read API
  slug: hunterkiller-io-desk-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-desk-read-api-openapi.yml
- filename: hunterkiller-io-feeds-api-openapi.yml
  format: yaml
  label: Hunter Killer Feeds API
  slug: hunterkiller-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-feeds-api-openapi.yml
- filename: hunterkiller-io-healthz-api-openapi.yml
  format: yaml
  label: Hunter Killer Healthz API
  slug: hunterkiller-io-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-healthz-api-openapi.yml
- filename: hunterkiller-io-proof-api-openapi.yml
  format: yaml
  label: Hunter Killer Proof API
  slug: hunterkiller-io-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-proof-api-openapi.yml
- filename: hunterkiller-io-receipts-json-api-openapi.yml
  format: yaml
  label: Hunter Killer Receipts.json API
  slug: hunterkiller-io-receipts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-receipts-json-api-openapi.yml
- filename: hunterkiller-io-well-known-api-openapi.yml
  format: yaml
  label: Hunter Killer .well Known API
  slug: hunterkiller-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hunterkiller.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 21:39:20 2027 GMT
  host: hunterkiller.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: Hunter Killer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hunter Killer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Hunter Killer
provider_slug: hunterkiller-io
slug: hunterkiller-io-domain-security
source_filename: hunterkiller-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hunterkiller.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:39:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hunterkiller.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hunterkiller-io/security/hunterkiller-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Crypto
- Cryptocurrency
- Derivatives
- Liquidations
- Market Data
- Trading
- Analytics
- MCP
---
