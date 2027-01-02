---
api_specs:
- filename: argosbot-io-a2a-api-openapi.yml
  format: yaml
  label: Argos Bot A2a API
  slug: argosbot-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-a2a-api-openapi.yml
- filename: argosbot-io-authorization-api-openapi.yml
  format: yaml
  label: Argos Bot Authorization API
  slug: argosbot-io-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-authorization-api-openapi.yml
- filename: argosbot-io-blockchain-data-api-openapi.yml
  format: yaml
  label: Argos Bot Blockchain data API
  slug: argosbot-io-blockchain-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-blockchain-data-api-openapi.yml
- filename: argosbot-io-jobs-api-openapi.yml
  format: yaml
  label: Argos Bot Jobs API
  slug: argosbot-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-jobs-api-openapi.yml
- filename: argosbot-io-lookup-api-openapi.yml
  format: yaml
  label: Argos Bot Lookup API
  slug: argosbot-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-lookup-api-openapi.yml
- filename: argosbot-io-well-known-api-openapi.yml
  format: yaml
  label: Argos Bot .well Known API
  slug: argosbot-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: argosbot.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 01:47:25 2027 GMT
  host: argosbot.io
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
name: Argos Bot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Argos Bot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Argos Bot
provider_slug: argosbot-io
slug: argosbot-io-domain-security
source_filename: argosbot-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: argosbot.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 01:47:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: argosbot.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/argosbot-io/security/argosbot-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Blockchain
- Cryptocurrency
- Bridge
- Stablecoins
- x402
- MCP
- A2A
- Agentic Payments
---
