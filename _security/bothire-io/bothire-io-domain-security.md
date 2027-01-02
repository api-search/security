---
api_specs:
- filename: bothire-io-free-api-openapi.yml
  format: yaml
  label: BotHire Free API
  slug: bothire-io-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bothire-io/openapi/bothire-io-free-api-openapi.yml
- filename: bothire-io-paid-api-openapi.yml
  format: yaml
  label: BotHire Paid API
  slug: bothire-io-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bothire-io/openapi/bothire-io-paid-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bothire.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 23:12:40 2027 GMT
  host: bothire.io
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BotHire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BotHire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: BotHire
provider_slug: bothire-io
slug: bothire-io-domain-security
source_filename: bothire-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bothire.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:12:40 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: bothire.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bothire-io/security/bothire-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- Marketplace
- Payments
- Stablecoins
- x402
- MCP
- Escrow
- Blockchain
---
